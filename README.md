<p align="center">
  <img src="docs/assets/images/aegis-db-logo.png" alt="Aegis-DB" width="260">
</p>

<h1 align="center">Aegis-DB</h1>

<p align="center">
  <strong>One database. Thirteen data models. Written in Rust.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.6.0-5fbfb8.svg" alt="Version 0.6.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-BSL%201.1-1a1a1a.svg" alt="License: BSL 1.1"></a>
  <img src="https://img.shields.io/badge/Rust-1.85%2B-5fbfb8.svg" alt="Rust 1.85+">
  <img src="https://img.shields.io/badge/paradigms-13-1a1a1a.svg" alt="13 data paradigms">
</p>

<p align="center">
  SQL &bull; Documents &bull; Key-Value &bull; Time Series &bull; Graph &bull; Streaming &bull; Vector &bull; Full-Text &bull; Geospatial &bull; Columnar &bull; Objects &bull; Wide-Column &bull; Ledger<br>
  One server binary, one port, one backup, one set of credentials.
</p>

---

## Quickstart

Aegis-DB builds from source with Rust 1.85 or newer. No OpenSSL, `libssl-dev` or `pkg-config` needed; TLS is rustls throughout.

```bash
git clone https://github.com/AutomataNexus/Aegis-DB.git
cd Aegis-DB
cargo build --release -p aegis-server
```

The server fails closed: until an admin account exists, protected endpoints return `503`. Set one at startup:

```bash
export AEGIS_ADMIN_USERNAME=admin
export AEGIS_ADMIN_PASSWORD='choose-a-strong-password'
./target/release/aegis-server --data-dir ./data
# Listening on http://127.0.0.1:9090
```

Log in once and send the token with every request:

```bash
TOKEN=$(curl -s -X POST http://localhost:9090/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"choose-a-strong-password"}' | jq -r .token)

curl -X POST http://localhost:9090/api/v1/query \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"sql": "CREATE TABLE users (id INT, name TEXT, email TEXT)"}'

curl -X POST http://localhost:9090/api/v1/query \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"sql": "INSERT INTO users VALUES ($1, $2, $3)", "params": [1, "Alice", "alice@example.com"]}'

curl -X POST http://localhost:9090/api/v1/query \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"sql": "SELECT * FROM users"}'
```

The examples below leave out those two headers for readability. Every call needs `Authorization: Bearer $TOKEN`, and JSON bodies need `Content-Type: application/json`.

---

## Why Aegis-DB

Most stacks end up running Postgres, Redis, MongoDB, InfluxDB, Kafka and Elasticsearch side by side, each with its own deployment, monitoring, backups and credentials. Aegis-DB serves all of those workloads from one process:

| Need | Usually | Aegis-DB |
|------|---------|----------|
| Relational | PostgreSQL | `POST /api/v1/query` (SQL) |
| Cache / key-value | Redis | `/api/v1/kv` |
| Documents | MongoDB | `/api/v1/documents` |
| Time series | InfluxDB | `/api/v1/timeseries` |
| Graph | Neo4j | `/api/v1/graph` |
| Event streaming | Kafka | `/api/v1/streaming` |
| Vector / KNN | Pinecone, pgvector | `/api/v1/vector` (HNSW) |
| Full-text search | Elasticsearch | `/api/v1/fts` (BM25) |
| Geospatial | PostGIS | `/api/v1/geo` (Haversine) |
| Columnar / OLAP | DuckDB, ClickHouse | `/api/v1/columnar` |
| Object / blob | S3, MinIO | `/api/v1/objects` |
| Wide-column | Cassandra, Bigtable | `/api/v1/widecolumn` |
| Ledger / audit log | QLDB | `/api/v1/ledger` (SHA-256 hash chain) |

Aegis-DB is the database under the AutomataNexus edge-AI building automation stack, running on field controllers and on the central server.

---

## Data Models

```bash
# SQL
curl -X POST localhost:9090/api/v1/query \
  -d '{"sql": "SELECT name FROM users WHERE id = $1", "params": [1]}'

# Key-value
curl -X POST localhost:9090/api/v1/kv/keys \
  -d '{"key": "session:abc", "value": {"user_id": 1}}'

# Documents
curl -X POST localhost:9090/api/v1/documents/collections/products/documents \
  -d '{"document": {"name": "Widget", "price": 9.99, "tags": ["sale"]}}'

# Time series (one point, or many with /write/batch)
curl -X POST localhost:9090/api/v1/timeseries/write \
  -d '{"metric": "cpu_usage", "value": 72.5, "tags": {"host": "web-1"}}'

# Graph
curl -X POST localhost:9090/api/v1/graph/nodes \
  -d '{"label": "Person", "properties": {"name": "Alice"}}'

# Streaming (create the channel once, then publish)
curl -X POST localhost:9090/api/v1/streaming/channels -d '{"id": "orders"}'
curl -X POST localhost:9090/api/v1/streaming/publish \
  -d '{"channel": "orders", "event_type": "order_created", "source": "shop", "data": {"order_id": 123}}'

# Vector / KNN (HNSW; cosine, L2 or dot product)
curl -X POST localhost:9090/api/v1/vector/collections/docs/search \
  -d '{"vector": [0.12, -0.04, 0.33], "k": 10, "filter": {"source": "wiki"}}'

# Full-text (BM25)
curl -X POST localhost:9090/api/v1/fts/indexes/articles/search \
  -d '{"query": "rust database", "k": 10}'

# Geospatial (nearest-k)
curl -X POST localhost:9090/api/v1/geo/collections/cities/nearest \
  -d '{"lat": 40.7128, "lon": -74.0060, "k": 5}'

# Columnar (group-by aggregation)
curl -X POST localhost:9090/api/v1/columnar/tables/sales/aggregate \
  -d '{"group_by": ["region"], "aggregates": [{"func": "sum", "column": "amount"}]}'

# Object store (raw body is the object)
curl -X PUT localhost:9090/api/v1/objects/buckets/media/object/img/logo.png \
  -H "Content-Type: image/png" --data-binary @logo.png

# Wide-column (sparse columns, per-cell timestamps, last write wins)
curl -X PUT localhost:9090/api/v1/widecolumn/tables/users/rows/user:1 \
  -d '{"columns": {"name": "Alice", "age": 30}}'

# Ledger (append-only, hash-chained, verifiable)
curl -X POST localhost:9090/api/v1/ledger/ledgers/audit/entries \
  -d '{"payload": {"event": "login", "user": "alice"}}'
```

**Created on first write.** Document, vector and geo collections, full-text indexes, columnar and wide-column tables, buckets and ledgers are created the first time you write to them, with schemas inferred where needed. Reads on something that does not exist still return an error, so typos are not hidden.

**One server, many databases.** Add `"database": "app_one"` to a query and each application gets its own isolated schema. Databases are provisioned on first use.

### SQL

- `SELECT`, `INSERT`, `UPDATE`, `DELETE` and DDL
- `INNER`, `LEFT`, `RIGHT`, `FULL` and `CROSS` joins (hash join and nested loop)
- `UNION`, `UNION ALL`, `INTERSECT`, `EXCEPT`
- `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`/`OFFSET`, `DISTINCT`, subqueries (`IN`, `EXISTS`, scalar)
- String, math and date functions (`UPPER`, `SUBSTRING`, `TRIM`, `ROUND`, `COALESCE`, `NULLIF`, `NOW`, `EXTRACT`, `CONCAT`, `REPLACE` and more)
- Multi-statement transactions (`BEGIN` / `COMMIT` / `ROLLBACK`) with snapshot isolation and automatic rollback on error
- `NOT NULL`, `PRIMARY KEY` and `UNIQUE` enforced on insert
- Positional parameters (`$1`, `$2`) and prepared statements, parsed and planned once:

```bash
curl -X POST localhost:9090/api/v1/prepare -d '{"sql": "SELECT * FROM users WHERE id = $1"}'
# {"statement_id": "stmt_1"}
curl -X POST localhost:9090/api/v1/prepared/execute -d '{"statement_id": "stmt_1", "params": [42]}'
```

### Time Series

- Gorilla-style compression, tag filtering and per-bucket downsampling (`step`)
- Batch ingest: `POST /api/v1/timeseries/write/batch` takes many points in one request
- **Hot and cold tiers.** Recent data stays in memory (7 days by default, `AEGIS_TS_HOT_DAYS`). Older blocks move to compressed per-series files on disk and are kept for `AEGIS_TS_COLD_DAYS` (365 by default). Queries that reach past the hot window read the cold tier transparently, and memory stays bounded by the hot window.
- Query size guard: `AEGIS_TS_MAX_QUERY_POINTS` (2,000,000 by default) returns `413` instead of exhausting memory
- Admin-only purge of a whole metric: `DELETE /api/v1/timeseries/metrics/:name`

### Documents

- Full CRUD, bulk insert and delete
- Filters: `Eq`, `Ne`, `Gt`, `Gte`, `Lt`, `Lte`, `In`, `Nin`, `Exists`, `Regex`, `Contains`, `StartsWith`, `EndsWith`, combined with `And`, `Or`, `Not`
- Hash and B-tree indexes used for equality lookups
- Sort, skip, limit, field projection and cursor pagination (`cursor` / `next_cursor`)

### Streaming

- Pub/sub channels with persistent history
- Live subscriptions over Server-Sent Events: `GET /api/v1/streaming/channels/:channel/sse`
- Consumer groups with offset tracking and Auto, AtLeastOnce and ExactlyOnce acknowledgment
- Change data capture: SQL mutations publish to streaming channels

### Ledger

Every entry is chained to the previous one with SHA-256, and `GET /api/v1/ledger/ledgers/:name/verify` reports the first broken link if history was altered. Ledgers created before 0.6.0 keep their original FNV-1a chain and still verify; each ledger's stats report which `hash_version` it uses.

---

## Security

The security shield and the vault start with the server. There are no extra services to run.

### Authentication and access

- Fails closed: with no admin configured, protected endpoints return `503`, never open access (`AEGIS_OPEN_BOOTSTRAP=true` restores open access for local development)
- Argon2id password hashing, sessions revoked on password change
- Role-based access control with granular database, table, data, user, system and cluster permissions
- Dropping a whole collection, index, table, bucket or ledger is admin only
- OAuth2 / OIDC, LDAP / Active Directory, and TOTP multi-factor authentication
- TLS 1.2 and 1.3 via rustls; with `AEGIS_PRODUCTION=true` the server refuses to start without TLS
- Rate limiting, request body limit (10 MB default), connection limit (10,000 default)
- Sanitized error responses and a 100,000-row cap on `SELECT` results
- Audit logging, 100,000 entries retained by default

### Security shield (aegis-shield)

Runs as middleware on every request.

- SQL injection detection with 30+ weighted patterns and a 0 to 100 threat score
- Per-IP reputation (-100 to +100), failed-login tracking, automatic blocking with escalating ban times
- Scanner fingerprinting (sqlmap, nikto and similar)
- Query anomaly detection against a learned baseline
- Strict, Moderate and Permissive presets, IP allowlists and a live threat feed
- Trusted-proxy list (`AEGIS_TRUSTED_PROXIES`) so clients cannot spoof the IP the shield sees
- API at `/api/v1/shield/*`

### Vault (aegis-db-vault)

- AES-256-GCM encrypted secrets on disk, sealed and unsealed with an Argon2id-derived key
- Secret versioning, transit encryption (encrypt and decrypt without storing), access policies and an audit trail
- Provider chain: built-in vault, then HashiCorp Vault, then environment variables
- API at `/api/v1/vault/*`

### Compliance

Built-in tooling for HIPAA, GDPR, CCPA, SOC 2 and FERPA programs:

- GDPR erasure (Article 17) with deletion certificates, and portability exports (Article 20)
- Consent tracking and CCPA Do Not Sell lists
- Breach detection, incident reports and webhook notification
- Verifiable deletion audit trail

API at `/api/v1/compliance/*`. See [docs/COMPLIANCE.md](docs/COMPLIANCE.md).

---

## Storage and Clustering

- MVCC with snapshot isolation; readers never block writers
- Write-ahead log, replayed on startup
- B-tree and hash indexes, LRU buffer pool, query plan cache invalidated on DDL
- LZ4, Zstd and Snappy block compression; snapshots and time-series blocks use NexusCompress
- With `--data-dir`, every store (SQL, KV, documents, graph, the newer engines, users, roles, settings, consent and breach records) persists to disk and reloads on startup
- Hourly automatic backups with retention, plus on-demand backup and restore

Start a three-node cluster:

```bash
aegis-server --port 9090 --node-name node-a --peers 127.0.0.1:9091,127.0.0.1:9092
aegis-server --port 9091 --node-name node-b --peers 127.0.0.1:9090,127.0.0.1:9092
aegis-server --port 9092 --node-name node-c --peers 127.0.0.1:9090,127.0.0.1:9091
```

- Raft leader election, consistent hashing, two-phase commit
- SQL mutations replicated to peers with retry and backoff
- CRDTs for conflict-free replication: G-Counter, PN-Counter, G-Set, 2P-Set, OR-Set, LWW-Register, MV-Register, LWW-Map
- Cluster TLS and mutual TLS (`--cluster-tls`, `--cluster-ca-cert`, `--cluster-client-cert`, `--cluster-client-key`)
- Rolling over-the-air updates across nodes (`/api/v1/updates`)

---

## Tools and Integrations

- **Web dashboard** (Leptos / WebAssembly): cluster and node monitoring, browsers for every data model, SQL editor and query builder, live activity, user and role management
- **CLI** (`aegis`): `query`, `shell`, `tables`, `kv`, `status`, `metrics`, `cluster`
- **Grafana data source** in [integrations/grafana-datasource](integrations/grafana-datasource)
- **Helm chart** in [deploy/helm/aegis-db](deploy/helm/aegis-db), systemd units in [deploy](deploy)

---

## SDKs

The Rust, Python and JavaScript/TypeScript clients cover SQL with parameters, prepared statements, KV (with batch), documents (CRUD, query, cursor pagination, bulk), time series, graph, schema, health, metrics and live SSE subscriptions. The admin SDKs cover users, roles, nodes, backups, settings, compliance, vault and shield.

| SDK | Location | Package |
|-----|----------|---------|
| Rust | [crates/aegis-client](crates/aegis-client) | `aegis-client` |
| Python | [sdks/python](sdks/python) | `aegis-db` |
| Python admin | [sdks/python-admin](sdks/python-admin) | `aegis-db-admin` |
| JavaScript / TypeScript | [sdks/javascript](sdks/javascript) | `@aegis-db/client` |
| JavaScript admin | [sdks/javascript-admin](sdks/javascript-admin) | `@aegis-db/admin` |

### Python

```python
from aegis_db import AegisClient

async with AegisClient("http://localhost:9090", username="admin", password="...") as client:
    await client.query("INSERT INTO users VALUES ($1, $2)", [1, "Alice"])
    sid = await client.prepare("SELECT * FROM users WHERE id = $1")
    rows = await client.execute_prepared(sid, [1])
    async for event in client.subscribe_channel("orders"):
        ...
```

### JavaScript / TypeScript

```javascript
import { AegisClient } from '@aegis-db/client';

const client = new AegisClient({ url: 'http://localhost:9090', username: 'admin', password: '...' });
await client.connect();
await client.query('INSERT INTO users VALUES ($1, $2)', [1, 'Alice']);
for await (const event of client.subscribeChannel('orders')) { /* live SSE */ }
```

### Rust

```rust
use aegis_client::AegisClient;

let client = AegisClient::connect("aegis://localhost:9090/default").await?;
client.query_with_params("INSERT INTO users VALUES ($1, $2)", vec![1.into(), "Alice".into()]).await?;
let id = client.prepare("SELECT * FROM users WHERE id = $1").await?;
let rows = client.execute_prepared(&id, vec![1.into()]).await?;
```

---

## Benchmarks

Measured on **v0.3.1** (June 13, 2026): Intel Core Ultra 9 275HX, 48 GB RAM, WSL2, Rust 1.95. Not yet re-run on 0.6.0. Method and full tables: [benchmarks/RESULTS.md](benchmarks/RESULTS.md).

### Engine level (in-process, no network)

| Workload | Throughput |
|----------|-----------|
| SQL single-row insert | 203,700 rows/s |
| KV get, 64 B | 10,762,000 ops/s |
| KV set, 64 B | 4,095,000 ops/s |
| KV delete | 27,557,000 ops/s |
| Mixed 80% read / 20% write, 100 tasks | 3,297,000 ops/s |
| Atomic fund transfer (read, verify, debit, credit) | 971,000 TPS |

### Fund transfer vs SpacetimeDB

Both in-process and in-memory. Each Aegis-DB transfer reads both balances, checks funds, then debits and credits under one held write lock. SpacetimeDB figures are from its published keynote benchmark. Aegis-DB does not append to a commit log on this path, so this compares transfer throughput, not durability.

| Workload | Aegis-DB | SpacetimeDB | |
|----------|----------|-------------|---|
| 0% contention, 100k accounts | 971,000 TPS | 107,850 TPS | 9.0x |
| High contention (Zipf), 100k accounts | 2,542,000 TPS | 103,590 TPS | 24.5x |

### HTTP API (50 concurrent connections, 10 s)

| Endpoint | Ops/s | Avg | P99 |
|----------|-------|-----|-----|
| SQL insert | 72,441 | 689 µs | 1,880 µs |
| SQL read | 71,587 | 697 µs | 1,993 µs |
| Fund transfer | 18,008 | 2,776 µs | 5,101 µs |
| Mixed 80/20 | 64,466 | 775 µs | 2,171 µs |

Reproduce with `cargo bench -p aegis-server` (engine) and `cargo run --release -p aegis-benchmarks -- --concurrency 50 --duration 10` against a running server (HTTP).

---

## Architecture

```
aegis-server           REST API (Axum), auth, RBAC, compliance, backups
 ├─ aegis-shield       request security middleware
 ├─ aegis-db-vault     secrets and transit encryption
 ├─ aegis-query        SQL parser, planner, executor
 ├─ engines            aegis-document, aegis-timeseries, aegis-streaming,
 │                     aegis-vector, aegis-fulltext, aegis-geo, aegis-columnar,
 │                     aegis-object, aegis-widecolumn, aegis-ledger
 ├─ aegis-replication  Raft, sharding, 2PC, CRDTs
 ├─ aegis-updates      rolling OTA updates
 ├─ aegis-monitoring   metrics and health
 └─ aegis-storage      backends, WAL, MVCC, buffer pool
     └─ aegis-common   shared types

clients                aegis-client (Rust), aegisdb-cli, Python and JS SDKs
aegis-dashboard        Leptos / WASM web console
```

Per-crate docs: [docs/crates](docs/crates).

---

## API Reference

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/health` | GET | Health check |
| `/api/v1/auth/login` · `/logout` · `/me` · `/mfa/verify` | POST · POST · GET · POST | Sessions and MFA |
| `/api/v1/query` | POST | SQL with positional `$1` params |
| `/api/v1/prepare` · `/prepared/execute` · `/prepared/:id` | POST · POST · DELETE | Prepared statements |
| `/api/v1/tables` · `/tables/:name` | GET | Tables and schema |
| `/api/v1/kv/keys` · `/keys/:key` | GET/POST · GET/DELETE | Key-value |
| `/api/v1/kv/batch/{get,set,delete}` | POST | Batch key-value |
| `/api/v1/documents/collections` · `/:name` | GET/POST · DELETE | Collections |
| `/api/v1/documents/collections/:name/documents` | GET/POST/PUT/PATCH/DELETE | Document CRUD |
| `/api/v1/documents/collections/:name/query` | POST | Filter, sort, cursor pagination |
| `/api/v1/documents/collections/:name/batch-{insert,delete}` | POST | Bulk documents |
| `/api/v1/timeseries/write` · `/write/batch` · `/query` | POST | Write one or many points, query |
| `/api/v1/timeseries/metrics` · `/metrics/:name` | GET/POST · DELETE | Metrics, admin purge |
| `/api/v1/graph/nodes` · `/edges` (and `/:id`) | POST · PUT/DELETE | Graph nodes and edges |
| `/api/v1/streaming/publish` · `/channels` | POST · GET/POST | Publish, channels |
| `/api/v1/streaming/channels/:channel/sse` | GET | Live event stream |
| `/api/v1/vector/collections/:name/{upsert,search}` | POST | Vectors and KNN search |
| `/api/v1/fts/indexes/:name/{documents,search}` | POST | Index documents, BM25 search |
| `/api/v1/geo/collections/:name/{features,radius,bbox,nearest}` | POST | Geo features and spatial queries |
| `/api/v1/columnar/tables/:name/{rows,scan,aggregate}` | POST | Columnar insert, scan, aggregate |
| `/api/v1/objects/buckets/:bucket/object/*key` | PUT/GET/DELETE | Objects |
| `/api/v1/widecolumn/tables/:name/rows/:row` | PUT/GET/DELETE | Wide-column rows |
| `/api/v1/ledger/ledgers/:name/entries` · `/verify` | POST/GET · GET | Append, read, verify |
| `/api/v1/query-builder/execute` | POST | Structured query builder |
| `/api/v1/admin/*` | GET/POST/PUT/DELETE | Cluster, users, roles, settings, backups |
| `/api/v1/cluster/*` | GET/POST | Node info, peers, join, heartbeat |
| `/api/v1/updates/*` | GET/POST | Rolling updates |
| `/api/v1/compliance/*` | GET/POST/DELETE | GDPR, CCPA, consent, breaches |
| `/api/v1/vault/*` | GET/POST/PUT/DELETE | Secrets and transit encryption |
| `/api/v1/shield/*` | GET/POST/PUT/DELETE | Threat data, blocks, allowlist, policy |

Each of the newer engines also has list, create, stats and drop routes on its collections, indexes, tables, buckets or ledgers. Full reference: [docs/USER_GUIDE.md](docs/USER_GUIDE.md).

---

## Documentation

- [Getting Started](docs/getting-started.md)
- [User Guide](docs/USER_GUIDE.md): configuration and the full API
- [Developer Guide](docs/DEVELOPER_GUIDE.md): architecture and contributing
- [AegisQL Reference](docs/AegisQL.md)
- [Security Guide](docs/SECURITY.md)
- [Compliance](docs/COMPLIANCE.md)
- [Changelog](CHANGELOG.md)
- [Benchmark Results](benchmarks/RESULTS.md)

---

## License

Aegis-DB is source-available under the **Business Source License 1.1**. Development, testing, internal use and self-hosted production are free. Offering Aegis-DB to third parties as a database service requires a commercial license. Each version converts to the Apache License 2.0 on January 26, 2030, or four years after its release, whichever comes first.

See [LICENSE](LICENSE), [LICENSING.md](LICENSING.md) and [COMMERCIAL.md](COMMERCIAL.md). Commercial licensing: Devops@automatanexus.com

Copyright 2024-2026 Andrew Jewell Sr / AutomataNexus LLC
