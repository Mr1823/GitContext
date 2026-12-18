# GitContext — Codebase Intelligence & Developer Copilot

> Ask questions about any unfamiliar repository and get answers with cited
> evidence from the code itself — local-first, no code leaves your machine.

- 🔍 Indexes source code, docs, Git history, PR discussions and incident reports
- 📎 Cited answers — every claim links back to repository evidence
- 🧠 BM25 + optional semantic retrieval (Qdrant), optional LLM synthesis
- 🌐 CLI and local web UI; paste a public GitHub URL or point it at a local folder

GitContext is a local-first RAG developer copilot for exploring unfamiliar
repositories. It indexes source code, project documentation, Git commit history,
and (for GitHub remotes) pull request discussions and labeled incident reports.
Questions return cited repository evidence, with optional LLM synthesis.

## Architecture

![GitContext architecture](docs/architecture.png)

See [backend architecture details](docs/backend-architecture.md) for the
verified package responsibilities, import dependencies, and runtime workflows.

## Install

Python 3.12 or 3.13 is required.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
python -m pip install -e '.[dev,semantic]'
```

Sentence Transformers is in the optional `semantic` extra because it downloads a
local model and its runtime. Without it, GitContext still works with BM25
retrieval. Qdrant stores dense vectors locally under the repository's
`.gitcontext/` directory when semantic embeddings are enabled. SQLite stores
source text, provenance, file hashes, and settings.

## Use

```bash
gitcontext --help
gitcontext scan /path/to/repository
gitcontext index /path/to/repository
gitcontext diagram /path/to/repository --out ./architecture
gitcontext ask "Where is authentication handled?" --path /path/to/repository
gitcontext web
```

GitHub repositories can be entered directly; you do not need to clone them
yourself. GitContext fetches the default-branch snapshot into its managed cache
and keeps the searchable index on this machine. Local folders and clones remain
supported too.

```bash
gitcontext scan https://github.com/owner/repository
gitcontext index https://github.com/owner/repository
gitcontext diagram https://github.com/owner/repository --out ./architecture
gitcontext ask "Where is authentication handled?" \
  --path https://github.com/owner/repository
```

`gitcontext diagram` requires an existing index that matches the repository.
It writes `diagram.json` and `diagram.mmd` to the output directory. The
`GET /api/diagram?repo=https://github.com/owner/repository` endpoint uses an
existing remote index and returns `409` when one is missing. It does not fetch,
scan, or rebuild the repository. The generated diagram is cached in the index
settings table.

The diagram represents source files as nodes. It collapses same-folder files
when needed to stay under the 25-node cap, then uses any spare slots to show
the largest top-level folder's busiest subfolders. With an LLM key, it can
merge and name groups and label import edges. Without a key, groups start from
top-level folders and visible file or folder nodes use their names.
Frontend HTTP calls are matched to statically declared Express and FastAPI
routes when the method and normalized path agree. Dynamic calls and local imports
that cannot be resolved appear in the CLI summary and diagram.json. Import and
HTTP arrows are merged by group pair while the per-file edges remain in JSON.
The Mermaid output uses a top-to-bottom flow with left-to-right contents inside
each group. Its validator checks the generated template; it does not confirm that
a Mermaid renderer can draw the text.

An optional diagram.extra.json in the repository root can describe external
systems and their connections. Endpoints can refer to an extra node id or a
source node path:

```json
{
  "nodes": [
    {"id": "browser", "label": "Browser", "kind": "actor"},
    {"id": "stripe", "label": "Stripe", "kind": "service"},
    {"id": "mongodb", "label": "MongoDB", "kind": "database"}
  ],
  "edges": [
    {"from": "src/app.js", "to": "browser", "label": "renders interface"},
    {"from": "stripe", "to": "server/routes/payment.js", "label": "processes payments"}
  ]
}
```

Replace the example source paths with files in the repository being indexed.

gitcontext diagram reports the generated node, group, and edge counts, plus
unmatched HTTP calls, unresolved imports, backend detection, and the layout's
row and column counts. It writes the Mermaid source to diagram.mmd.

The web UI accepts public GitHub repository URLs only. Local folder paths remain
available through the CLI. The `GITCONTEXT_REMOTE_CACHE` environment variable
can change where fetched repository snapshots are cached.

`gitcontext web` starts the FastAPI service and opens the browser UI at
`http://127.0.0.1:8765`. API documentation is available at `/docs`. Paste a
public GitHub repository URL in the UI, review its files, build the index, then
ask questions. The server binds to localhost by default. Use `--host` and
`--port` to choose another address; only bind beyond localhost on a network you
trust.

The scanner supports Python, JavaScript, JSX, TypeScript, TSX, Java, CSS,
Markdown, MDX, reStructuredText, text, YAML, TOML, JSON, HTML, XML, SQL, and
shell files.
Python declarations are parsed with Python's AST. JavaScript, TypeScript, and
Java declarations use Tree-sitter. Documentation is chunked by Markdown
headings or overlapping line windows. Oversized declarations are split with
overlap.

## Semantic retrieval and reranking

Set a local embedding model before indexing. The model is downloaded on first
use; reranking is an optional second pass using a cross-encoder model.

```bash
export GITCONTEXT_EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
export GITCONTEXT_RERANKER_MODEL=cross-encoder/ms-marco-MiniLM-L-6-v2
gitcontext index /path/to/repository
gitcontext ask "How does authentication work?" --path /path/to/repository
```

Hybrid search combines BM25 for names and exact text with Qdrant dense-vector
search when embeddings exist. The cross-encoder reranks the leading candidates.
If no model is configured, retrieval stays offline and lexical.

## Answer synthesis

To synthesize answers from retrieved evidence, configure an OpenAI-compatible
chat endpoint. The default endpoint is OpenAI; set `OPENAI_BASE_URL` and
`GITCONTEXT_LLM_MODEL` for a compatible provider.

```bash
export OPENAI_API_KEY=...
export GITCONTEXT_LLM_MODEL=gpt-4o-mini
gitcontext ask "How does the CLI register commands?" --path /path/to/repository
```

The prompt instructs the model to cite exact source paths and line ranges and to
say when the retrieved context does not answer the question.

## Git history and GitHub context

Indexing a local clone includes recent Git commits, file-level last-change
commit, author, and timestamp. For direct GitHub URLs, GitContext indexes recent
commit messages plus pull requests, conversation comments, review comments,
and issues labeled `incident`, `postmortem`, `outage`, or `incident-report`.
Public repositories can be read without authentication; set `GITHUB_TOKEN` for
private repositories and higher API limits. Set `GITCONTEXT_INGEST_GITHUB=false`
to skip GitHub history and discussions, and `GITCONTEXT_HISTORY_LIMIT=0` to skip
commit history.

The GitHub sync is bounded to recent commits, pull requests, and incidents to
limit API traffic. Direct GitHub indexes check the latest default-branch commit
before answering and refresh the managed snapshot when it changes. Rate-limit or
access failures appear as warnings and do not prevent source indexing. Run
`gitcontext index <github-url>` to refresh the repository and discussions.

## Freshness and metadata

The index stores file hashes and automatically skips unchanged files on a new
index run. Changed files are reparsed and re-embedded; removed files are dropped.
`ask` checks the current files and Git HEAD and refreshes stale local code and
history before retrieval. File records include path, source type, last commit,
author, and modified date. PR and incident records include author, update date,
PR/issue number, and GitHub URL.

The default index is `<repository>/.gitcontext/index.sqlite`; set
`GITCONTEXT_DATABASE` to store it elsewhere. Do not commit secrets. `.gitcontext/`
is ignored by Git.

## Environment variables

| Variable | Default | Purpose |
|---|---|---|
| `OPENAI_API_KEY` | unset | Enables LLM answer synthesis and diagram labels. |
| `OPENAI_BASE_URL` | `https://api.openai.com/v1` | OpenAI-compatible endpoint URL. |
| `GITCONTEXT_LLM_MODEL` | `gpt-4o-mini` | Chat model name. |
| `GITCONTEXT_EMBEDDING_MODEL` | unset | Enables local dense embeddings and Qdrant search. |
| `GITCONTEXT_RERANKER_MODEL` | unset | Enables the optional cross-encoder reranker. |
| `GITHUB_TOKEN` | unset | Authenticates GitHub API requests and raises API quotas. |
| `GITCONTEXT_DATA_DIR` | unset | Persistent root for per-repository SQLite/Qdrant indexes and, unless overridden, remote snapshots. |
| `GITCONTEXT_DATABASE` | `<repo>/.gitcontext/index.sqlite` | Overrides the SQLite file path. Takes precedence over `GITCONTEXT_DATA_DIR`. |
| `GITCONTEXT_REMOTE_CACHE` | platform cache, or `$GITCONTEXT_DATA_DIR/remotes` | Remote GitHub snapshot storage location. |
| `GITCONTEXT_MAX_REPO_MB` | `100` | Rejects GitHub repositories above this GitHub-reported size. |
| `GITCONTEXT_MAX_FILES` | `1500` | Rejects GitHub repositories whose Git tree has more blobs than this. |
| `GITCONTEXT_INGEST_GITHUB` | `true` | Enables GitHub history, pull request, and incident ingestion. |
| `GITCONTEXT_HISTORY_LIMIT` | `200` | Maximum recent commits to ingest; `0` disables commit history. |

The web API limits `/api/index` to 5 requests per 5 minutes per client IP and
`/api/scan`, `/api/ask`, and `/api/diagram` to 15 requests per minute each.
These limits and repository locks are in memory per server process; multiple
replicas need a shared limiter and lock service for global coordination.

## Evaluation

Create a JSON fixture containing questions, relevant file paths, and optional
reference answers, then run:

```bash
gitcontext evaluate eval/example.json --path /path/to/repository --k 5
```

The report includes Recall@K, Precision@K, mean reciprocal rank, retrieval
latency, citation relevance, and (when reference answers are supplied) answer
token F1. `eval/example.json` is a starter fixture; use repository-specific
questions and reviewed relevance labels before reporting resume metrics.
When `OPENAI_API_KEY` is set, evaluation sends each question through the
configured answer endpoint; without it, evaluation scores the local evidence
answer and makes no model requests.

The repository self-evaluation fixture is
`benchmarks/gitcontext_self_eval.json` (15 questions). On the checked local
index using BM25 only, the recorded baseline was Recall@5 `0.633`, Precision@5
`0.133`, mean reciprocal rank `0.374`, average retrieval latency `18.6 ms`, and
citation accuracy `0.967`. These are a local baseline, not a general quality
claim; rerun the fixture after indexing the current revision to compare changes.

## Docker deployment

Build and run the single-container web service with persistent storage:

```bash
docker build -t gitcontext .
docker run --rm -p 8765:8765 -v gitcontext-data:/data \
  -e OPENAI_API_KEY="$OPENAI_API_KEY" \
  -e OPENAI_BASE_URL="${OPENAI_BASE_URL:-https://api.openai.com/v1}" \
  -e GITCONTEXT_LLM_MODEL="${GITCONTEXT_LLM_MODEL:-gpt-4o-mini}" \
  gitcontext
```

Open `http://127.0.0.1:8765`. The Node 20 Alpine build stage creates the React
bundle. The Python runtime uses Python 3.12 Slim because `pyproject.toml`
requires Python 3.12 or 3.13; Python 3.11 would fail package installation.
`GITCONTEXT_DATA_DIR=/data` stores each repository's SQLite index, adjacent
Qdrant collection, and default remote snapshot cache in the mounted volume.
For a public deployment, put the service behind HTTPS and an authentication
layer; the current rate limits and locks are process-local.

## Development

The web UI uses React, Vite, and Sileo. Install the workspace dependencies,
then start FastAPI and Vite in separate terminals:

```bash
npm install
source .venv/bin/activate
uvicorn gitcontext.web:app --host 127.0.0.1 --port 8765
```

```bash
npm run dev
```

Open `http://127.0.0.1:5173/`. Keep the FastAPI terminal running on port 8765;
Vite proxies API calls and `/static/app.css` to it. If FastAPI is stopped, the
page can open but repository actions and the stylesheet will fail. Build the
frontend bundle for the packaged FastAPI web server with:

```bash
npm --prefix frontend run build
```

The build is written to `src/gitcontext/static/build/` and served by `gitcontext
web` and Uvicorn at `http://127.0.0.1:8765`.

Python checks:

```bash
pytest
ruff check src tests
```
