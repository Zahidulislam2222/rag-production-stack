# RAG-Anything document processor

A Python CLI that integrates upstream RAG-Anything with Gemini-specific completion and embedding callbacks. It can submit documents for parsing/indexing and query the resulting knowledge base.

[Architecture](../docs/ARCHITECTURE.md) · [Configuration](../docs/CONFIGURATION.md) · [Known gaps](../docs/VERIFICATION.md)

## Prerequisites

Configure private provider credentials, model names and embedding dimensions in `configs/.env`. Resolve backend egress before making provider requests. The current adapter uses `GEMINI_API_KEY`; changing LightRAG's provider binding alone does not change this adapter.

Provider calls can incur charges. Use synthetic documents and an approved request/spend budget.

## Usage

Run these commands from `configs/`, after completing the deployment preflight:

```bash
docker compose --profile rag build raganything
docker compose --profile rag run --rm raganything /app/data/inputs/document.pdf
docker compose --profile rag run --rm raganything --dir /app/data/inputs/
docker compose --profile rag run --rm raganything --query "What does the test document say?" --mode hybrid
```

These commands describe the intended workflow; this documentation publication did not execute provider requests or prove the image builds on a clean host.

## CLI options

| Option | Behavior |
| --- | --- |
| Positional file | Process one supplied path |
| `--dir` | Process matching files in one directory, non-recursively |
| `--query`, `-q` | Query after any requested ingestion |
| `--mode` | One of `naive`, `local`, `global`, `hybrid`; defaults to hybrid |
| `--output`, `-o` | Parsed-output directory |

Query-mode semantics belong to the installed LightRAG/RAG-Anything version; `naive` must not be described as simple keyword matching.

Directory patterns include PDF, Office formats, text, Markdown, HTML and common images. A matching extension is not proof that every format works in the built parser environment.

## Storage

| Container directory | Host mount | Role |
| --- | --- | --- |
| `/app/data` | `lightrag/data/` | Inputs shared as files with the LightRAG mount |
| `/app/output` | `ragAnything/output/` | Parsed artifacts |
| `/app/storage` | `ragAnything/storage/` | RAG-Anything index/state |

Shared files do not guarantee compatible shared indexes. These directories may contain sensitive material and are excluded from Git. The existing backup script does not include the last two directories.

## Implementation files

- [process.py](process.py): argument handling, sequential directory processing, query invocation.
- [config.py](config.py): parser settings and model callbacks.
- [requirements.txt](requirements.txt): framework and provider dependencies.
- [Dockerfile](Dockerfile): image build instructions.

## Current limitations

- Some settings, model fallbacks and paths remain in Python source.
- Several dependencies are unpinned; builds are not yet fully reproducible.
- Processing errors are printed but swallowed, so a successful exit can conceal failed files.
- Vision-specific arguments are not explicitly forwarded by the vision callback.
- No durable queue, multiworker coordination, per-document authorization or isolated parser sandbox is implemented by this CLI.
- Neither rich-document correctness nor provider compatibility was exercised in this documentation pass.

The [roadmap](../docs/ROADMAP.md) defines remediation and tests before expanding capacity.
