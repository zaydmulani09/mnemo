# mnemo — Prompt Engineer Handoff

## Project
Local-first AI memory layer. Rust workspace + Python SDK + Docker.
GitHub: https://github.com/zaydmulani09/mnemo

## Status
ALL 15 PROMPTS COMPLETE. Project is shipped.

## Final counts
- Rust tests: 122
- Python tests: 21
- Benchmarks: 12
- Git commits: 21
- Release tag: v0.1.0

## Tech stack
| Component | Technology | Version |
|-----------|-----------|---------|
| Core engine | Rust | 1.78 |
| Async runtime | Tokio | 1.37 |
| Web framework | Axum | 0.7 |
| Database | SQLite via sqlx | 0.7 |
| Graph engine | petgraph | 0.6 |
| HTTP client | reqwest | 0.12 |
| CLI | clap | 4.5 |
| Serialization | serde + serde_json | 1.0 |

## Known deviations
1. MSVC toolchain (not GNU) — dlltool.exe absent on this machine
2. sqlx::migrate!() no-arg form required — path form not supported in 0.7
3. tower needs features = ["util"] for ServiceExt
4. chrono + uuid needed in mnemo-api Cargo.toml directly
5. setuptools instead of hatchling for Python SDK (Python 3.14 compat)
6. concurrent upsert test uses fresh UUIDs per task with error tolerance
7. Git history is 21 commits (not 22) — mnemo-cli and mnemo-bench were written in final form from the start, so no "rewrite" delta existed to stage separately; Cargo.lock was committed as a standalone commit instead

## What's next (potential v0.2.0 ideas)
- Vector embeddings via local model (e.g. nomic-embed via Ollama)
- Full-text search upgrade from LIKE to SQLite FTS5
- WebSocket endpoint for streaming ingestion
- TypeScript SDK
- GitHub Actions CI workflow
- crates.io publish
- PyPI publish for mnemo-sdk
