# Supplier Memory Risk Radar

Cognee-backed supplier onboarding memory risk radar with a Typer CLI and hosted web console.

## What It Does

Supplier onboarding often starts with a clean-looking packet, then new evidence arrives later. This project shows how a memory layer can catch that change instead of approving from stale facts.

The sample case is Northwind Components. The first packet has company, tax, bank, ISO, sanctions, finance, and vendor-history notes. A late correction then says the bank verification letter belongs to the wrong supplier record and sanctions review is unresolved. The tool detects that contradiction and changes the action to human review.

This is a Cognee hackathon demo. It is not connected to live bank, tax, or sanctions APIs. It works from supplier documents you give it and produces an auditable proof JSON.

## Why It Is Useful

- Catches late supplier-risk corrections before approval.
- Keeps the old facts and new facts visible for audit.
- Shows why the risk decision changed.
- Gives judges a CLI, browser console, and proof JSON.
- Can run on real markdown supplier packets with local files.

## Tech Stack

- Python
- Typer CLI
- Cognee memory
- OpenRouter DeepSeek model
- FastEmbed local embeddings
- FastAPI backend
- HTML, CSS, and JavaScript web console
- Railway deployment
- Pytest

## Architecture

```mermaid
flowchart LR
    A["Supplier documents"] --> B["Typer CLI"]
    B --> C["Cognee remember"]
    C --> D["Cognee recall first decision"]
    D --> E["Late correction"]
    E --> F["Cognee improve"]
    F --> G["Corrected recall"]
    G --> H["Proof JSON"]
    I["Browser console"] --> J["FastAPI"]
    J --> B
```

The web console is a hosted terminal for allowlisted `supplier-memory-radar` commands. It also includes editable document fields so judges can change the supplier packet and rerun analysis.

## Data Used

Sample data lives in `data/`:

- `supplier_packet.md`: supplier profile, contract value, documents, and initial clean checks.
- `procurement_policy.md`: approval and escalation rules.
- `vendor_history.md`: previous low-value orders and review history.
- `late_correction.md`: wrong bank letter and unresolved sanctions review.

Proof output:

- `docs/examples/cognee-memory-output.json`

## Setup

Use Python 3.10 or newer.

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e ".[test]"
```

Set an OpenRouter key:

```bash
export OPENROUTER_API_KEY="your-openrouter-key"
```

Or create `.env`:

```bash
OPENROUTER_API_KEY="your-openrouter-key"
LLM_PROVIDER="custom"
LLM_MODEL="openrouter/deepseek/deepseek-v4-pro"
LLM_ENDPOINT="https://openrouter.ai/api/v1"
EMBEDDING_PROVIDER="fastembed"
EMBEDDING_MODEL="BAAI/bge-small-en-v1.5"
EMBEDDING_DIMENSIONS="384"
```

The CLI maps `OPENROUTER_API_KEY` into Cognee's `LLM_API_KEY` at runtime. No OpenAI key is required.

## CLI Commands

```bash
supplier-memory-radar --help
supplier-memory-radar doctor
supplier-memory-radar analyze --no-correction
supplier-memory-radar analyze
supplier-memory-radar ask "What changed after the correction?"
supplier-memory-radar run --output docs/examples/cognee-memory-output.json --reset
supplier-memory-radar reset
```

Fast demo flow:

```bash
supplier-memory-radar analyze --no-correction
supplier-memory-radar analyze
```

Expected result:

```text
Without correction: 65 -> 65 review
With correction:    65 -> 100 pass
```

`pass` means the proof passed. It does not mean the supplier is approved. The supplier decision is to escalate to human review.

## Cognee Workflow

The full Cognee command is:

```bash
supplier-memory-radar run --output docs/examples/cognee-memory-output.json --reset
```

It runs:

```text
Cognee forget
Cognee remember supplier packet, policy, and vendor history
Cognee recall first decision
Cognee remember late correction in session memory
Cognee improve memory
Cognee recall corrected decision
Write proof JSON
```

This command can take longer than `analyze` because it uses Cognee memory, embeddings, recall, improve, and provider calls.

## Real Supplier Files

Use your own markdown files:

```bash
supplier-memory-radar analyze \
  --supplier /path/to/supplier_packet.md \
  --policy /path/to/procurement_policy.md \
  --history /path/to/vendor_history.md \
  --correction /path/to/late_correction.md
```

Use `--watch` while editing those files:

```bash
supplier-memory-radar analyze \
  --supplier /path/to/supplier_packet.md \
  --policy /path/to/procurement_policy.md \
  --history /path/to/vendor_history.md \
  --correction /path/to/late_correction.md \
  --watch
```

## Web Console

Live Railway app:

```text
https://supplier-memory-risk-radar-production.up.railway.app
```

Blog:

```text
https://raj921.github.io/supplier-memory-risk-radar/blog/
```

Run locally:

```bash
uvicorn web_service:app --host 127.0.0.1 --port 8765
```

API endpoints:

- `GET /`: browser console
- `GET /healthz`: service health
- `GET /api/sample-data`: sample supplier documents
- `POST /api/terminal`: allowlisted hosted CLI commands
- `POST /api/analyze`: dynamic document analysis

## Judge Demo

1. Open the Railway app.
2. Click `No correction`.
3. Show `65 -> 65 review`.
4. Click `Analyze docs`.
5. Show `65 -> 100 pass`.
6. Explain that the higher score means higher risk.
7. Show the late correction document.
8. Show the proof JSON.

One-line pitch:

```text
Supplier Memory Risk Radar stops supplier approvals from relying on stale clean evidence after a late risky correction arrives.
```

## Tests

```bash
python -m pytest
```

## AI Assistance Disclosure

AI assistance was used to help build and package this hackathon project. The implementation, docs, sample data, and deployment should be reviewed before final submission.
