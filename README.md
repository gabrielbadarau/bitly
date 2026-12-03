# Bitly Clone: URL shortener (.NET 10, Redis, PostgreSQL)

A read-optimized URL shortener with separate Read and Write services, a Redis-backed collision-free code generator, cache-aside redirects and an nginx gateway. It runs locally with a single `docker compose up`.

The design follows the [HelloInterview Bitly breakdown](https://www.hellointerview.com/learn/system-design/problem-breakdowns/bitly) as the reference spec. I deviate from it where noted and document why.

## What this demonstrates

| Concern | Solution |
|---|---|
| Unique short codes without collisions | Redis `INCRBY` global counter + base62 encoding. Codes are collision-free by construction, and a unique index in Postgres acts as the safety net |
| Counter contention across instances | Each Write instance reserves a batch of 1,000 values per Redis round-trip and hands them out locally |
| Read-heavy traffic (redirects >> creates) | Read and Write are separate services that scale independently. Read sits behind nginx (round-robin, 2 instances) |
| Fast redirects | Cache-aside in Redis. The key TTL equals the link's expiration date, so a cache hit never serves an expired link |
| Expired links | `410 Gone` on read, plus a background job that bulk-deletes expired rows (`ExecuteDeleteAsync`, one SQL `DELETE`) |
| Abuse | Per-IP fixed-window rate limits: 5 req/10s on create, 20 req/10s on redirect (`429`) |
| Startup ordering | Docker healthchecks plus `depends_on: service_healthy`, so nginx only starts once every service is truly ready |

## Architecture

```mermaid
graph TD
    Client([Client])
    Nginx["nginx Gateway<br/>:8080"]
    Write["Write API<br/>:5299"]
    Read1["Read API #1<br/>:5300"]
    Read2["Read API #2<br/>:5301"]
    Postgres[("PostgreSQL")]
    Redis[("Redis")]

    Client -->|"POST /urls"| Nginx
    Client -->|"GET /code"| Nginx
    Nginx -->|"exact match /urls"| Write
    Nginx -->|"everything else,<br/>round-robin"| Read1
    Nginx -->|"everything else,<br/>round-robin"| Read2

    Write -->|"INCRBY, batches of 1000"| Redis
    Write -->|"INSERT / periodic DELETE of expired rows"| Postgres

    Read1 -->|"cache lookup"| Redis
    Read1 -.->|"on cache miss:<br/>SELECT, then populate cache"| Postgres
    Read2 -->|"cache lookup"| Redis
    Read2 -.->|"on cache miss:<br/>SELECT, then populate cache"| Postgres
```

- **Write path:** create → reserve a code from the batched Redis counter → insert into Postgres.
- **Read path:** redirect → check Redis → on a miss, query Postgres and populate the cache.
- Redis is both a cache and the source of truth for code uniqueness, so it runs with AOF persistence and a named volume.

## Design decisions and trade-offs

| Decision | Why | Trade-off I accepted |
|---|---|---|
| Counter + base62 instead of hash + collision retry | Collision-free by construction, with no retry logic | Codes are sequential and enumerable (`/1`, `/2`, …). Rate limiting slows scraping but doesn't stop it. A reversible scramble such as Feistel/XOR before base62 is the next step |
| Batch reservation (1,000 per `INCRBY`) | One Redis round-trip per 1,000 creates (checked in `INFO commandstats`: 10 creates → 1 `INCRBY`) | A crashed instance skips its unused values, which leaves gaps. Uniqueness is preserved |
| Cache-aside, not write-through | The first reader pays the miss, and creates never touch the cache | No negative caching, so unknown codes always hit Postgres (partly mitigated by rate limiting) |
| TTL aligned to `ExpirationDate` | A hit can be trusted with no extra check | The default TTL for non-expiring links is 24h, only to bound memory |
| Single Write instance | Creates are rare, and this follows the reference premise | No redundancy on the write path. Redirects keep working if it goes down |
| Redis `maxmemory`/LRU not configured | Dataset is far too small locally | Needs setting once the cache size matters |

## Measured results (local, single machine)

- Redirect latency: about 2.6–3.7 ms per request uncached (Postgres) vs about 1.8 ms from the Redis cache.
- This is a local database with a tiny dataset and no network hop, so the gain is modest. I don't claim production-scale numbers. The mechanism is what was verified: deleting the row from Postgres after it was cached still redirects, which proves the hit bypasses the database.
- Load balancing is verified through an `X-Instance-Name` header. Requests alternate between `read-a` and `read-b`.

## Bugs found by testing against the running system

- **Counter sentinel bug:** `_batchEnd` defaulted to `0`, so on the first call after every restart the generator skipped reserving a batch and returned code `"0"`. That would have caused a collision on the second restart. Fixed with a `-1` sentinel, then verified by restarting twice.
- **nginx prefix matching:** `location /urls` also matched `/urlstest`, so a valid alias returned a false `404`. Fixed with an exact match, `location = /urls`.
- **UTC handling:** a valid ISO-8601 timestamp with a `+00:00` offset parsed as `DateTimeKind.Local` and crashed Npgsql. Fixed by normalizing to UTC.
- **Middleware order:** `UseCors()` runs before `UseRateLimiter()`. Otherwise a `429` would reach the browser as an opaque CORS failure.

## Known limitations

- Sequential, guessable codes (see above).
- If Redis data is lost, the counter restarts and creates fail with a clean `409`. There is no retry with a new code yet.
- No auth and no click analytics (out of scope in the reference spec).

## Stack

.NET 10 (ASP.NET Core controllers, EF Core), PostgreSQL 16, Redis, nginx, Docker Compose, React + Vite + TypeScript (minimal UI).

## API

Everything goes through the gateway at `http://localhost:8080`.

- `POST /urls` takes `{ longUrl, customAlias?, expirationDate? }` and returns `{ shortUrl }`. It answers `400` for an invalid URL or reserved alias, `409` for a duplicate code, `429` past the limit.
- `GET /{code}` returns `302` to the original URL, `404` if unknown, `410` if expired, `429` past the limit.
- `GET /health` is available on every service.

## Run it

**Option 1: full stack in Docker (recommended)**

```bash
dotnet tool restore
docker compose up -d postgres redis
dotnet ef database update --project src/Bitly.Domain --startup-project src/Bitly.WriteApi

docker compose up -d --build
```

Create and follow a link:

```bash
curl -X POST http://localhost:8080/urls -H "Content-Type: application/json" \
  -d '{"longUrl": "https://example.com"}'
curl -i http://localhost:8080/<code>
```

**Option 2: .NET services on the host (faster dev loop)**

```bash
docker compose up -d postgres redis
dotnet tool restore
dotnet ef database update --project src/Bitly.Domain --startup-project src/Bitly.WriteApi

dotnet user-secrets set "ConnectionStrings:BitlyDb" "Host=localhost;Port=5432;Database=bitly;Username=bitly;Password=bitly_dev_only" --project src/Bitly.WriteApi
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379" --project src/Bitly.WriteApi
dotnet user-secrets set "ConnectionStrings:BitlyDb" "Host=localhost;Port=5432;Database=bitly;Username=bitly;Password=bitly_dev_only" --project src/Bitly.ReadApi
dotnet user-secrets set "ConnectionStrings:Redis" "localhost:6379" --project src/Bitly.ReadApi

dotnet run --project src/Bitly.WriteApi --urls http://localhost:5299
INSTANCE_NAME=read-a dotnet run --project src/Bitly.ReadApi --urls http://localhost:5300
```

This path hits the services directly (`5299`, `5300`) and bypasses nginx, because the gateway routes by Compose service name.

**Web UI**

```bash
cd web && npm install && npm run dev   # http://localhost:5173
```

The UI calls the gateway cross-origin, so the Write API has a CORS policy scoped to that one endpoint.

## Project structure

```
src/
  Bitly.Domain/      Shared entity (ShortUrl), DbContext, migrations
  Bitly.WriteApi/    POST /urls, RedisCodeGenerator (batched counter), expired-row cleanup job
  Bitly.ReadApi/     GET /{code}, ShortUrlCache (cache-aside)
nginx/nginx.conf     Gateway: exact-match /urls to Write, everything else round-robin to Read
web/                 React + Vite + TypeScript UI
docker-compose.yml   Postgres, Redis, nginx, Write API, 2x Read API
```

Detailed build log with the reasoning behind every step: [`CLAUDE.md`](CLAUDE.md).
