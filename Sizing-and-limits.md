# Sizing and limits

**What this page is for.** It says what dm-lite was measured to do, what it was not measured to do, and what it does not do at all, so you can decide whether it fits about 300 staff.
**Who reads it.** Architects, and whoever signs off the capacity plan.

## What dm-lite is

dm-lite is the small, single-binary edition. This is its shape:

- **One process** serves every tenant.
- **Per tenant:** one SQLite database file and one vector index.
- **One lock per tenant.** Database work for a tenant is serialised. Embedding runs outside the lock.
- **No replication and no automatic failover.** If the process or the host stops, the service is down until it is started again. A warm standby is a restored backup on another host ([Administration](Administration)). Data written after the last backup is lost if the disk is lost.
- **No horizontal scale.** One tenant lives on one host. You cannot add a second server to a tenant.
- **No encryption at rest.** The files are plain SQLite. Use disk or volume encryption.
- **No per-user quota.** The only limit is the per-token request rate.
- **No per-tenant metrics.** Metrics carry no tenant name.

An enterprise edition (Postgres for records and Milvus for vectors) is being designed for 100,000 and more users. It is not part of dm-lite 0.5.11.

## Measured

### Scope capacity run

Source: a design note kept with the maintainers (issue #33). One tenant, one scope per user, 5 records per user, scoped reader, one query at a time, 200 sampled users per step. The host was shared (load average up to about 36). The embedder was the placeholder, so recall here is keyword recall.

| Users | Records | Insert/s | Data dir | RSS | Open | Recall p50 | p95 | p99 | Vector reach |
|---|---|---|---|---|---|---|---|---|---|
| 100 | 500 | 1,238 | 5.8 MB | 71 MB | 0.011 s | 25 ms | 41 ms | 46 ms | 100% |
| 1,000 | 5,000 | 1,381 | 18.6 MB | 91 MB | 0.019 s | 162 ms | 201 ms | 224 ms | 100% |
| 10,000 | 50,000 | 1,294 | 124.9 MB | 177 MB | 0.020 s | 369 ms | 441 ms | 570 ms | 100% |
| 20,000 | 100,000 | 1,154 | 244.2 MB | 270 MB | 0.027 s | 519 ms | 629 ms | 749 ms | 77.5% |
| 50,000 | 250,000 | 1,129 | 593.3 MB | 536 MB | 0.052 s | 889 ms | 1,001 ms | 1,060 ms | 32% |

What it says:

- **Isolation held.** 0 foreign-scope records in about 600 queries per step.
- **Latency grows with the records in the tenant**, from 25 ms at 500 records to 889 ms at 250,000. The cost comes from a scoped reader widening its vector search to 1,024 slots and checking each hit (from the code path, not profiled).
- **Vector reach falls** past about 16,000 users in this data: a reader's own record is no longer among the 1,024 nearest slots when many near-identical records exist. The keyword channel still found them in this run. The test data had near-duplicate targets by design, so the point where this appears depends on your data.
- Memory and disk were not the limit: 536 MB RSS and 593 MB on disk at 250,000 records (the real embedder adds its own memory, about 0.8 to 1.2 GiB for the model process per the README).

### Our run with the real model

One tenant, 300 records over 30 scopes, one sequential client, the real `bge-small-en-v1.5`, the same shared host: save p50 209 ms (p95 235 ms), recall p50 163 ms (p95 182 ms). Re-embedding 300 records took 2 min 3 s. Restore of a tenant without its vector index rebuilt 12 records in a few seconds.

### Rate limit arithmetic

- 600 requests a minute per token (10 a second), burst 120. A proxy that uses **one adapter token for all users shares that one budget**. For 300 staff set `DM_RATE_PER_MIN` higher, or spread load over several tokens. Child tokens charge their parent's budget, so they do not help.
- Embedding permits: 2 record bodies and 2 queries at once by default. At about 0.16 s per embedding (our mean), two query permits allow roughly 12 recalls a second. This is an estimate from our mean, not a measured limit. Raise `DM_EMBED_QUERY_CONCURRENCY` and `DM_EMBED_CONCURRENCY` on a host with more CPUs, and watch `dmem_embed_permit_wait_seconds`.

## What it means for about 300 staff

Take records per person as the unknown. Read the latency off the nearest measured total:

| Records per person | Records in the tenant | Nearest measured point | Recall p50 there |
|---|---|---|---|
| 5 | 1,500 | between 500 and 5,000 | 25 to 162 ms |
| 50 | 15,000 | between 5,000 and 50,000 | 162 to 369 ms |
| 500 | 150,000 | between 100,000 and 250,000 | 519 to 889 ms |

300 staff is far inside the tested range of 50,000 users. The per-user shape was 5 records, so treat the table as an indication. If the product accumulates hundreds of records per person, split by department into several tenants to keep each one small, or plan a retention rule (lint, forget, purge).

## Not tested

State these to the people who accept the risk:

- **The real embedder at scale.** The capacity run used the placeholder. Semantic recall and the relevance floor at 100,000 records are not measured. Paraphrase recall with no shared words depends on the vector channel only, and that is the part whose reach dropped.
- **Concurrent clients.** All runs were one query at a time. Contention on the tenant lock with 300 users active at once is not measured. `dmem_tenant_lock_wait_seconds` shows it in production.
- **Long runs.** No soak test of days. No measurement of vector index growth over months.
- **Many tenants.** One tenant per run. The cost of hundreds of open tenants is not measured.
- **Failure behaviour.** Crash recovery was exercised in tests of the vector index and the shutdown flush, but we did not kill the server under load for these pages.
- **Network and TLS overhead**, and a reverse proxy in front.
- **Other embedding models** (for example a multilingual one) at any scale.

## Practical limits in the code

| Limit | Value |
|---|---|
| Request body | 512 KiB |
| `limit` on recall and lists | 1,000 (edges list 50,000) |
| Tenant locks | 1 per tenant |
| Rate limit | 600 per token per minute, burst 120; 60 per unauthenticated IP; the bucket table holds 100,000 tokens |
| Child tokens per adapter | 256 live |
| Scopes in a child token | 64 |
| Request timeout | 60 s (long routes 3600 s) |
| Lint window | 50,000 records, 200,000 edges |
| Record body for vectors | about 130 KB; the rest is keyword only |

## A plan for 300 staff

1. One tenant, scope per user, global scope for shared knowledge ([Multi-user patterns](Multi-user-patterns)). A second tenant for any group that needs hard isolation.
2. One host with enough memory for the model (the README gives 0.8 to 1.2 GiB for a warm process; keep headroom above that, our estimate) and fast local disk. Size CPUs for the embedding permits you set.
3. Raise `DM_RATE_PER_MIN` to match the proxy.
4. Back up `iam.db` and the tenant databases on a schedule, and test the restore ([Administration](Administration)).
5. Monitor `/readyz`, `dmem_tenants_without_vector_index`, `dmem_tenant_lock_wait_seconds`, `dmem_embed_permit_wait_seconds`, and the 429 count.
6. Before go-live, run your own load test with the real model, 300 simulated users and your real record sizes. This is the one test these pages could not do.

Next: [Reference architecture](Reference-architecture).
