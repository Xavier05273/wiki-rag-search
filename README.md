# wiki-rag-search

Two-stage retrieval toolkit for **offline English Wikipedia** - a tantivy BM25
index for candidate generation, plus a doc-id addressed full-article reader, wired
up as agent tools.

[![License: MIT](https://img.shields.io/badge/Code_License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Corpus License: CC BY-SA 4.0](https://img.shields.io/badge/Corpus_License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

## Source & license

- **Code & tooling license**: [MIT License](./LICENSE)
- **Corpus & data license**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) (Creative Commons Attribution-ShareAlike 4.0 International).
  - Source: English Wikipedia via Kiwix (`wikipedia_en_all_nopic_2026-06.zim` - <https://browse.library.kiwix.org/#lang=eng>)
- Hosted on Hugging Face Datasets: [Ada0220/wikipedia-en-nopic-2026-06-clean](https://huggingface.co/datasets/Ada0220/wikipedia-en-nopic-2026-06-clean)
  - Cleaned Parquet shards: ~9.2 GB (286 shards)
  - Pre-built Tantivy BM25 index: `tantivy_index_v1.tar` (~5.5 GB)

## Why

When an LLM agent must *verify* a fact instead of hallucinating one, the cheap move is:

1. **Search** the corpus with BM25 (title / aliases / body, with field boosts and
   snippet generation).
2. **Read** the top hit(s) by `doc_id` and answer from the fetched full text.

That is the whole product. Everything else (cleaning, lead-sentence summaries,
redirect handling) exists to make step 2 trustworthy.

## Architecture

```
ZIM (libzim) ──extract──> Parquet shards (pyarrow) ──clean──> tantivy BM25 index
                                                                        │
agent loop ──search_wikipedia──> hits w/ doc_id/snippet ──read_articles──> full text
```

- **Query tool** (`wiki_rag.tools`): `search_wikipedia`, `read_articles`
- **Engine** (`wiki_rag.engine`): BM25 + reciprocal rank fusion (RRF)
- **Reader** (`wiki_rag.reader`): doc-id -> full article text over parquet shards

## Quick start (Docker)

```bash
# 1) Build Docker image
docker compose build

# 2) Run smoke test / verification (auto-unpacks pre-built index if present)
docker compose run --rm wiki-rag

# 3) Run a query against the index
docker compose run --rm wiki-rag python -c "from wiki_rag.tools import run_tool; print(run_tool('search_wikipedia', {'queries': ['speculative decoding'], 'top_k': 5}))"
```

- Mount/bind `./data` to `/data` in `docker-compose.yml`.
- If `./data/tantivy_index_v1.tar` is present, the container auto-unpacks it upon launch.

## Quick start (local, no Docker)

### Option A: One-click setup (Recommended)

Automatically downloads dependencies, grabs the Hugging Face dataset + pre-built index, auto-unpacks it, and runs verification tests in under 1 minute:

```bash
# Linux / macOS / WSL:
bash scripts/setup.sh

# Windows (PowerShell):
powershell -ExecutionPolicy Bypass -File scripts\setup.ps1
```

### Option B: Manual step-by-step

```bash
pip install -r requirements.txt
pip install huggingface_hub

# 1) Download the cleaned Parquet shards + pre-built Tantivy index (~14.5 GB total)
python -c "from huggingface_hub import snapshot_download; snapshot_download(repo_id='Ada0220/wikipedia-en-nopic-2026-06-clean', repo_type='dataset', revision='main', local_dir='./data')"

export WIKI_RAG_PARQUET_DIR=./data
export WIKI_RAG_INDEX_DIR=./data/tantivy_index

# 2) Unpack the pre-built Tantivy BM25 index (~5.5 GB, ready to search immediately)
tar -xf ./data/tantivy_index_v1.tar -C ./data

# (Optional) Or rebuild the index from scratch if modifying schema (~12 mins)
# python scripts/build_index.py

# 3) Run the query tool
python -c "from wiki_rag.tools import run_tool; print(run_tool('search_wikipedia', {'queries': ['speculative decoding'], 'top_k': 5}))"
```

No need to download a ~50 GB ZIM and transcode: the cleaned ~9 GB Parquet is the
input to the index builder; the extract/clean/strip scripts remain in `scripts/`
for reference.

## Windows note

- **Query side** (index build / search / read): expected to work natively on Windows
  (tantivy + pyarrow; tantivy may require a source build with Rust if no Windows wheel is published).
- **Extract side** (ZIM -> Parquet): **requires a Linux environment** (libzim /
  selectolax / multiprocessing handling). Do this stage in WSL or a Linux VM.

## Tool reference

### `search_wikipedia`

| param | type | required | notes |
|---|---|---|---|
| `queries` | string[ ] | yes | 1-3 English keyword queries (synonyms / technical terms ok) |
| `top_k` | int | no | deduplicated result count, default 15 (10-20) |

Returns hits with `doc_id`, `title`, `summary`, `matched_snippets`. Multi-query mode
returns `hit_queries` for RRF attribution.

### `read_articles`

| param | type | required | notes |
|---|---|---|---|
| `doc_ids` | int[ ] | yes | 1-3 doc_ids picked from `search_wikipedia` results |

Returns `{doc_id, title, text, truncated}`.

## Skill

`skill/SKILL.md` is the agent-facing prompt: when to use the tools, the
two-stage "search then read" workflow, and the anti-hallucination guardrails
(fetched content is authoritative; never invent details).

## Tests

```bash
pip install -r requirements.txt
pytest tests/
```

## License

- **Code & tooling**: [MIT License](./LICENSE)
- **Wikipedia corpus & data**: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
