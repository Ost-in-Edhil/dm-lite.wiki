# Open points

**What this page is for.** It lists what these pages could not confirm from the code or by running it, and the code behaviour the pages warn about. The same items are marked "(to confirm)" where they appear.
**Who reads it.** Reviewers, and anyone planning a deployment who needs to know where the evidence stops.

Things we could not confirm from the code or by running them. They are also marked "(to confirm)" in the text.

1. **Real-embedder recall at scale.** The capacity run used the placeholder embedder. Recall quality, the relevance floor and latency with the real model at 100,000 records are not measured.
2. **Concurrent clients.** All measurements are one request at a time. Lock contention with many active users is not measured.
3. **Other embedding models.** The multilingual model named in the README (`intfloat/multilingual-e5-small`) was not run. The best relevance floor for a custom model is not known; the code ships one fixed value (0.62).
4. **Timing and count side channels.** Whether other scopes' records change the timing or counts a scoped reader sees (including `/recall_explain` vector counts) is not verified. The earlier token review lists it as not verified, and we did not measure it.
5. **Adapter cap size.** We ran a cap of two scopes. How long a cap list can be, and the cost of 300 scopes, is not tested.
6. **Backup.** The online copy with SQLite's `.backup` and the restore without a vector directory were run. Copying a running data directory with plain `cp`, compatibility of a backup with an older binary, and point-in-time recovery were not.
7. **Upgrade.** `dmem upgrade` was run only to the "already up to date" answer. The download, verify and replace path was not run. There is no rollback command.
8. **Many tenants.** The cost of hundreds of open tenants is not measured.
9. **Token inventory.** No command lists a tenant's token labels or last-used time (`last_used_ms` is stamped, per the CHANGELOG, but nothing displays it in 0.5.11). Keep your own register.
10. **Governance in a non-global scope.** We ran persona and protocol import in the global scope only. Writing them into another scope with the operator token was not run.
11. **Per-harness hook limits.** Only Claude Code's limit is in the code. The limits of the other harnesses are not.
12. **Moving records.** There is no export route or copy-between-tenants command. The `dmem migrate` JSONL field names are read loosely; check your export on a sample.
13. **mTLS enforcement.** `dmem serve` does not request client certificates. A reverse proxy that does was not tested here.
14. **Multi-host revocation.** A revoke takes effect on the next request on the server that reads `iam.db`. Several hosts sharing copies of it were not tested.
15. **Sizing numbers are from one shared 64-CPU host.** Extrapolations in these pages (re-embed time for 60,000 records, recalls per second) are marked as estimates.
16. **Code behaviour these pages warn about, not changed here.** Minting `--scope-write ''` (a global writer) is accepted; an agent-labelled full-tenant token can retract governance records; the bootstrap admin token is printed to stderr; `DM_HOOK_DEBUG` writes to a shared temp path with the default mode; `dmem admin revoke ""` revokes the tenant `default`; error-path log lines can quote record uris. Each is described where it matters, with its safe practice.
17. **Agent wiring and the wizard.** `dmem bootstrap` was run only against an empty home directory (every agent was skipped as not installed), so the per-harness descriptions (Claude Code, Codex, Hermes, OpenCode, Devin, Grok, WorkBuddy, Cowork) come from the code and the project README, not from a run. `dmem setup` is interactive and was not run.
18. **Service mode.** `dmem service install` writes a service unit; it was not run. Its sub-commands are from `--help`.
19. **Cache download.** The model download path of the offline recipe, and the Python `huggingface_hub` alternative, were not run (the model was already cached on the test host).
20. **Remote skills.** `dmem skills sync` and `list` read the local store; how they behave on a pure client machine, beyond `list` printing `no skills imported yet`, was not checked.

Next: [Sizing and limits](Sizing-and-limits), [Identity and access](Identity-and-access), [Home](Home).
