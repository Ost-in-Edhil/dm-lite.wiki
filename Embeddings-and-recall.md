# Embeddings and recall

**What this page is for.** It explains the embedding model dm-lite uses, how to choose another one, how to run offline, what a model change costs, and which numbers we measured. It replaces the old "Embedding models" page.
**Who reads it.** Operators who deploy the server, and engineers who tune recall quality.

## What an embedding does here

An **embedding** is a list of numbers (a vector) that stands for the meaning of a text. dm-lite embeds every record body when it is saved, and every query when it is recalled. The vector channel of recall finds records whose vectors are close to the query vector. This finds a record that shares no words with the query.

Example, run on the test server with the real model: the query `how many days of annual leave` found the record "Leave policy: staff get 14 days of annual leave; apply through the HR portal." The explain output showed keyword rank 1 and vector rank 1 with cosine 0.79.

## The default model

| Item | Value |
|---|---|
| Model | `BAAI/bge-small-en-v1.5` (English-first) |
| Runtime | candle (pure Rust), CPU |
| Vector size | 384 numbers |
| Size on disk | about 130 MB |
| Process memory | about 0.8 to 1.2 GiB for a warm server (order of magnitude) |
| Source | Downloaded from HuggingFace on first use into the standard HuggingFace cache |
| Input limit | 512 tokens per window. A longer body is split into windows of up to 510 tokens, up to a cap of about 130 KB of body. Text beyond the cap is found by keyword search only. |

The server needs the model. If it cannot load, `dmem serve` does not start (a clear error names the model and the cache). Clients need no model: embedding happens on the server.

Check readiness before you deploy:

```bash
dmem doctor
```

```
dmem 0.5.11 - doctor
mode        : embedded
embedder    : candle-bge-small
model       : BAAI/bge-small-en-v1.5
model_cache : <HuggingFace cache dir>
model_cached: yes
offline_ok  : yes
model_state : ok (the model is cached)
```

`dmem doctor --json` prints the same as JSON (`model_cached`, `model_state`, `first_run_needs_network`, ...).

## Footprint and requirements

Process memory is dominated by the model the server keeps resident, not by the SQLite store (live data is usually tens of megabytes). The figures are order of magnitude, once warm, on a small Linux host. Measure with `dmem doctor` and your process monitor.

| Setup | Typical process RSS | Languages and notes |
|---|---|---|
| Prebuilt default: candle + `BAAI/bge-small-en-v1.5` | about 0.8 to 1.2 GiB | English-first. What the release ships. |
| candle + `intfloat/multilingual-e5-small` (env override) | about 1.2 to 1.5 GiB | A pick for English plus Malay and other languages. Needs mean pooling and e5 prefixes (below). |
| candle + another 384-number BERT checkpoint (env override) | similar to the model size | Any HuggingFace BERT checkpoint with `tokenizer.json` and 384 hidden size. Match pooling and prefixes to its model card. A model that does not embed to 384 numbers counts as a model that did not load. |
| Build with `model2vec` | a few hundred MB | Needs a rebuild. Much smaller; weaker recall. |
| No real embedder (hash placeholder) | tens of MB | Keyword search only. Refused unless `DM_REQUIRE_MODEL=0`. Tests and development only. |
| Client against a remote `dmem serve` | negligible | Embedding runs on the server. |

`DM_CANDLE_F16=1` loads weights as half precision and can cut model memory roughly in half. The model cache is separate from the store.

## Offline and air-gapped use

Fill the cache once on a connected machine, carry it over, and forbid downloads:

```bash
# On a connected machine: load the model into a cache directory (no data kept):
HF_HOME=/srv/hf-cache DM_CONFIG=/dev/null DM_DATA_DIR="$(mktemp -d)" dmem recall warmup
# Carry the whole model directory; tar keeps refs/ and the snapshot symlinks:
tar -C /srv/hf-cache/hub -czf bge-small.tgz models--BAAI--bge-small-en-v1.5
# On the sealed host:
mkdir -p /srv/hf-cache/hub && tar -C /srv/hf-cache/hub -xzf bge-small.tgz
HF_HOME=/srv/hf-cache HF_HUB_OFFLINE=1 dmem doctor      # model_cached: yes
HF_HOME=/srv/hf-cache HF_HUB_OFFLINE=1 dmem serve --addr 127.0.0.1:8077
```

- The first command needs only the dmem binary: with no config and no `DM_ENDPOINT` it runs the embedded engine on a throwaway data directory, which loads the model and so downloads it into the cache. We ran it on a host where the model was already cached (it printed `(no matches for 'warmup')` and exited 0); the download path itself was not run.
- You can also fill the cache with the Python `huggingface_hub` tools (`huggingface-cli download BAAI/bge-small-en-v1.5 config.json tokenizer.json model.safetensors`). Not run here.
- The cache is `HUGGINGFACE_HUB_CACHE` if set, else `$HF_HOME/hub`, else `~/.cache/huggingface/hub`. dmem reads the standard layout: `refs/main` names a revision and `snapshots/<revision>/` holds `config.json`, `tokenizer.json` and `model.safetensors`. `dmem doctor` counts the model as cached only when that layout is complete.
- `dmem serve` logs the cache directory and model at start. When the model cannot load, `dmem serve` does not start and the one error names the model, the cache it looked in and how to install it.

## Other models

You can load another 384-number BERT-type checkpoint without a rebuild:

| Variable | Use |
|---|---|
| `DM_CANDLE_MODEL` | HuggingFace model id. Must produce 384-number vectors and have a `tokenizer.json`. |
| `DM_CANDLE_POOLING=mean` | For models trained with mean pooling (the e5 family). Default is CLS pooling. |
| `DM_CANDLE_PREFIX_QUERY`, `DM_CANDLE_PREFIX_DOC` | Role prefixes some models expect, for example `query: ` and `passage: `. |
| `DM_CANDLE_F16=1` | Load weights as half precision (half the model memory). |
| `DM_M2V_MODEL` | Model id for a build with the `model2vec` feature (smaller, weaker recall). |

`intfloat/multilingual-e5-small` is the usual choice for English plus Malay. We did not run it (to confirm).

A custom model reports its name as `candle-custom`. The recall floor (cosine 0.62) was calibrated on bge-small. Cosine scores differ by model, so after a model change check the floor with `dmem recall --explain` on real queries, and set `DM_RECALL_FLOOR=0` to switch it off while you tune (to confirm: the best floor for a custom model; the code ships one fixed value).

### Example: `multilingual-e5-small`

```bash
export DM_CANDLE_MODEL="intfloat/multilingual-e5-small"
export DM_CANDLE_POOLING=mean            # e5 models are mean-pooled (default: CLS, the bge way)
export DM_CANDLE_PREFIX_QUERY="query: "  # e5-style role prefixes
export DM_CANDLE_PREFIX_DOC="passage: "
```

Set pooling and prefixes to whatever your model's card says. The document prefix goes into every window of a long record, not only the first. With an override the embedder reports itself as `candle-custom` in `dmem doctor` and the logs. These variables act where the embedding happens: the server process in client/server mode, so put them in the service unit, not only in your shell. We did not run this model (see [Open points](Open-points)).

## What a model change costs

Vectors from two models cannot be compared. After you change the model (or after running on the placeholder embedder), every record must be embedded again:

1. Stop the server (the index must not be open elsewhere).
2. For each tenant: `DM_TENANT=<tenant> dmem reindex_embeddings` (the command name has an underscore; `reindex-embeddings` is not a command).
3. Start the server.

The command re-embeds every live record. It is idempotent. The cost is one embedding per live record. We measured it on a copy of a tenant (a 64-CPU shared host, 2 embedding permits not applicable because the command runs embedded):

| Records | Wall time |
|---|---|
| 18 (including model load) | 5.4 s |
| 300 | 2 min 3 s |

That is about 0.4 s per record on that host. Extrapolating to 60,000 records gives about 7 hours. This is an estimate, not a measurement. Measure on your own hardware before you plan a window. A closed (forgotten) record has no vector.

If the vector index is missing or damaged, the server rebuilds it from the database in the background. We restored a tenant from a database backup with no vector directory: the server logged `rebuilding their vectors in the background`, then `re-embedded 18 record(s)`, then `vector backfill complete`, and recall worked. Until then the tenant answers by keyword only. See [Administration](Administration).

## Placeholder embedder

`DM_REQUIRE_MODEL=0` lets the server run without the model on a hash-based placeholder (256 numbers, keyword overlap, not meaning). It is for tests only. `/readyz` reports `degraded: placeholder embedder`. Records saved meanwhile keep placeholder vectors, so run `reindex_embeddings` before you use that data with the model. If the model is cached, `DM_REQUIRE_MODEL=0` still loads it, which is what happened on the test host: all examples in these pages ran with the real model.

## Measured numbers

**Capacity run** (measured by the maintainers and recorded in a design note kept with them; placeholder embedder, one tenant, 5 records per user, one query at a time on a shared 64-CPU host). Recall latency of a scoped reader:

| Users | Records | p50 | p95 | Vector reach |
|---|---|---|---|---|
| 100 | 500 | 25 ms | 41 ms | 100% |
| 1,000 | 5,000 | 162 ms | 201 ms | 100% |
| 10,000 | 50,000 | 369 ms | 441 ms | 100% |
| 20,000 | 100,000 | 519 ms | 629 ms | 77.5% |
| 50,000 | 250,000 | 889 ms | 1,001 ms | 32% |

**Our own run for these pages** (real `bge-small-en-v1.5`, one tenant, 300 records over 30 scopes, one sequential client, same shared host): save p50 209 ms (p95 235 ms), full-tenant recall p50 163 ms (p95 182 ms). Embedding dominates both. The server logged 41 embeddings at a mean of about 0.16 s each (from `dmem_embed_seconds`).

What is not measured: real-embedder recall at scale (the capacity run used the placeholder), concurrent clients, and recall quality for paraphrases at scale. See [Sizing and limits](Sizing-and-limits).

## Vector index failures

If a tenant's vector index cannot open, recall falls back to keyword only for that tenant, and `/readyz` reports it. The open is retried in the background (after 5 s, doubling up to 5 min), and when it succeeds the records written meanwhile are embedded again. `DM_REQUIRE_VECTORS=1` makes such a tenant fail its requests (500) instead of answering by keyword only. The embedding model itself loads once at start: a server without it exits instead of staying up without it, so an orchestrator restarts it.

## Build-time embedder choices

Cargo features: `dist` (what releases ship: candle, server, client, wizard, self-update, ui), `candle` (pure-Rust transformer, the production default), `fastembed` (ONNX bge-small, heavier runtime), `model2vec` (static embeddings, small memory), none (the hash placeholder). A different feature set needs a rebuild; a different candle model id does not. See [Migrate, upgrade, and build from source](Migrate,-upgrade,-and-build-from-source).

## Tuning knobs

| Variable | Default | Effect |
|---|---|---|
| `DM_RECALL_FLOOR` | on | `0`, `off`, `false` or `no` switches the relevance floor off. |
| `DM_RECALL_FLOOR_SCOPE=area` | off | A folder-scoped recall judges the relative gate against the best hit in the folders. |
| `DM_RECALL_EXPAND` | 1 | Graph hops for the per-prompt hook (0 off, at most 5). |
| `DM_RECALL_DECAY` | 0.5 | Per-hop score decay of linked records. |
| `DM_RECALL_BODY_CHARS` | built in | Body clip in the per-prompt block. |
| `DM_EMBED_CONCURRENCY` | half the CPUs, 1 to 2 | Record bodies embedded at once across tenants (1 to 64). |
| `DM_EMBED_QUERY_CONCURRENCY` | 2 | Recall queries embedded at once (1 to 64). |

Next: [Links, supersession and lint](Links-supersession-and-lint), then [Governance](Governance) and [API reference](API-reference).
