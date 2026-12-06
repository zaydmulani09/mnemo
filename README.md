# mnemo

mnemo is a local memory server for LLM apps: send it text, it pulls out people, tools, places and how they relate using your own LLM, stores them in SQLite as a knowledge graph, and hands back a ranked context block for your next prompt.

[![ci](https://github.com/zaydmulani09/mnemo/actions/workflows/ci.yml/badge.svg)](https://github.com/zaydmulani09/mnemo/actions/workflows/ci.yml)
![License](https://img.shields.io/badge/license-MIT-blue)

Website: https://zaydmulani09.github.io/mnemo/

![mnemo-cli storing two notes and answering a question from them](docs/demo.png)

The run above is real output from the [demo workflow](.github/workflows/demo.yml): mnemo-api on a GitHub Actions runner with Ollama serving `qwen2.5:3b`.

## Quickstart

Docker, with Ollama in a second container:

```bash
git clone https://github.com/zaydmulani09/mnemo
cd mnemo
docker compose up -d
docker exec mnemo-ollama ollama pull llama3
curl http://localhost:8080/health
```

Or build the binaries (Rust stable) and point them at any OpenAI-compatible endpoint:

```bash
cargo install --path crates/mnemo-api
cargo install --path crates/mnemo-cli

export MNEMO_LLM_BASE_URL=http://localhost:11434/v1
export MNEMO_LLM_MODEL=qwen2.5:3b
mnemo-api &

mnemo-cli ingest "Priya maintains the billing service. It is written in Go and uses Postgres."
mnemo-cli search "who owns billing?"
```

From Python:

```bash
pip install "git+https://github.com/zaydmulani09/mnemo#subdirectory=sdk/python"
```

```python
from mnemo import MnemoClient

client = MnemoClient()
client.ingest("I'm building a Rust vector database called vecdb")
print(client.get_context("what am I working on?"))
```

The package named `mnemo-sdk` on PyPI is a different project. Install from this repository as shown.

## How it works

```
POST /ingest   -> your LLM extracts entities and relations -> SQLite + in-memory graph (petgraph)
POST /retrieve -> keyword match on chunks and entity names -> graph expansion -> score and rank -> context_prompt
```

1. `POST /ingest` stores the raw text as a chunk and asks the configured LLM for entities (Person, Organization, Place, Concept, Tool, Event, Document, Other), relations and a one-line summary, as JSON.
2. Entities are deduplicated by name and type, aliases are merged, and everything is written to SQLite. The petgraph copy in memory is updated under a write lock.
3. `POST /retrieve` splits the question into keywords (stopwords dropped), finds chunks and entity names that contain them, adds the entities linked to the top chunks, then walks the graph up to `graph_depth` hops (default 2). Entities found only through the graph score at half weight, so direct matches rank first.
4. The response carries the ranked chunks, entities, relations and a `context_prompt` string to paste into your system prompt.

Retrieval is keyword and graph based. There are no embeddings, so a question has to share at least one word with what was stored.

Providers: Ollama, OpenAI, Anthropic, or any OpenAI-compatible URL (`MNEMO_LLM_PROVIDER` = `ollama`, `openai`, `anthropic` or `custom`). If the LLM is unreachable, the text is still stored and searchable; it just gets no entities.

## API Reference

All endpoints accept and return `application/json`. Base URL: `http://localhost:8080`.

| Method | Path | Description | Request body | Response |
|--------|------|-------------|--------------|----------|
| `GET` | `/health` | Server + DB + LLM status |, | `HealthResponse` |
| `POST` | `/ingest` | Store text, extract entities | `IngestRequest` | `IngestResponse` |
| `POST` | `/retrieve` | Retrieve ranked memory context | `RetrievalQuery` | `RetrievalResult` |
| `GET` | `/entities` | List entities (paginated) | `?limit&offset` | `Entity[]` |
| `GET` | `/entities/:id` | Get entity by UUID |, | `Entity` |
| `DELETE` | `/entities/:id` | Delete entity (cascades) |, | `{"deleted":true}` |
| `GET` | `/entities/:id/neighbors` | Knowledge graph neighbors | `?depth` (max 5) | `GraphNode[]` |
| `GET` | `/chunks` | List memory chunks (paginated) | `?limit&offset&session_id` | `MemoryChunk[]` |
| `GET` | `/chunks/:id` | Get chunk by UUID |, | `MemoryChunk` |
| `DELETE` | `/chunks/:id` | Delete chunk |, | `{"deleted":true}` |
| `POST` | `/search` | Substring search on entity names and chunk text | `{"query","limit"}` | `{"entities","chunks"}` |
| `DELETE` | `/wipe` | Delete all memory (irreversible) | header: `X-Confirm-Wipe: true` | `{"wiped":true}` |
| `GET` | `/stats` | Entity/chunk/graph counts + uptime |, | `StatsResponse` |

**Key request/response types:**

```jsonc
// IngestRequest
{
  "content": "string",         // required, text to store
  "source":  "string",         // required, e.g. "chat", "email", "cli"
  "session_id": "string|null", // optional, group related chunks
  "metadata": {}               // optional, arbitrary JSON
}

// RetrievalQuery
{
  "text": "string",            // required, query text
  "session_id": "string|null", // optional, filter by session
  "max_chunks": 10,            // default 10
  "max_entities": 20,          // default 20
  "min_confidence": 0.5,       // default 0.5
  "include_graph": true,       // default true, expand via knowledge graph
  "graph_depth": 2             // default 2, BFS depth for graph expansion
}
```

Full endpoint documentation with curl examples: [`docs/api.md`](docs/api.md)

## Configuration

### Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MNEMO_DB_PATH` | `mnemo.db` | SQLite database file path |
| `MNEMO_PORT` | `8080` | API server port |
| `MNEMO_LLM_BASE_URL` | `http://localhost:11434/v1` | OpenAI-compatible LLM base URL |
| `MNEMO_LLM_MODEL` | `llama3` | Model name for entity extraction |
| `MNEMO_LLM_API_KEY` | `ollama` | API key (any value works for Ollama) |
| `MNEMO_LLM_PROVIDER` | `ollama` | Provider type: `ollama`, `openai`, `anthropic`, `custom` |

### TOML config file

Pass `--config path/to/config.toml` to `mnemo-api`. See `mnemo.example.toml`:

```toml
db_path = "mnemo.db"
port = 8080

[llm]
provider = "ollama"
base_url = "http://localhost:11434/v1"
model = "llama3"
api_key = "ollama"
timeout_secs = 30
max_retries = 3
max_tokens = 2048
temperature = 0.1
```

Environment variables take precedence over TOML values. The active config source is reported in `GET /health` -> `config_source`.

## CLI

```bash
cargo install --path crates/mnemo-cli
```

```bash
mnemo-cli ingest "I use Neovim and prefer dark mode"
mnemo-cli search "what editor do I use?"
mnemo-cli entities
mnemo-cli entity <uuid> --neighbors
mnemo-cli chunks
mnemo-cli health
mnemo-cli stats
mnemo-cli wipe
mnemo-cli --server http://192.168.1.10:8080 stats
```

## Python SDK

```bash
pip install "git+https://github.com/zaydmulani09/mnemo#subdirectory=sdk/python"
```

Sync (`MnemoClient`) and async (`AsyncMnemoClient`) clients. Reference: [sdk/python/README.md](sdk/python/README.md). A full example: [examples/basic_usage.py](examples/basic_usage.py).

## Architecture

Four Rust crates wired together:

| Crate | Type | Role |
|-------|------|------|
| `mnemo-core` | lib | Entity extraction, graph ops, retrieval engine, DB layer |
| `mnemo-api` | bin | Axum REST API, thin handler layer over mnemo-core |
| `mnemo-cli` | bin | CLI tool using blocking reqwest against the API |
| `mnemo-bench` | bin | Performance benchmarks (12 suites) |

Full architecture documentation: [`docs/architecture.md`](docs/architecture.md)

## Performance

`cargo run --release -p mnemo-bench` on a GitHub Actions `ubuntu-latest` runner, SQLite in WAL mode, a 500-node graph fixture. Numbers from the [ci workflow](.github/workflows/ci.yml), which uploads `bench.json` on every push. They do not include the LLM call made during ingest.

| Operation | Avg | p95 |
|---|---:|---:|
| Insert entity (SQLite) | 0.43 ms | 0.53 ms |
| Get entity by id | 44.9 µs | 52.9 µs |
| Insert chunk | 0.24 ms | 0.30 ms |
| Search chunks | 0.11 ms | 0.13 ms |
| Upsert relation | 0.20 ms | 0.27 ms |
| Graph neighbors, depth 2 | 0.3 µs | 0.3 µs |
| Graph shortest path | 9.7 µs | 10.5 µs |
| Full retrieval pipeline | 4.21 ms | 4.61 ms |

## Testing

```bash
cargo test --workspace
cd sdk/python && pytest tests/ -v
cargo run --release -p mnemo-bench
```

125 Rust tests and 21 Python tests. CI runs the Rust tests, the benchmarks and a Docker build on every push.

## Contributing

Run `make fmt && make lint` before a PR, and open an issue first for large changes. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT, see [LICENSE](LICENSE).
