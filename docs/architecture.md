# Architecture

## Overview

Supplier Memory Risk Radar is a Cognee-backed supplier onboarding memory demo. It shows how supplier risk changes when a late correction contradicts an earlier clean packet.

## Components

| Layer | Component | Role |
| --- | --- | --- |
| Input | Markdown supplier documents | Supplier packet, policy, history, and correction |
| CLI | Typer | Runs local commands and writes proof JSON |
| Memory | Cognee | Remembers documents, recalls decisions, and improves memory after correction |
| LLM provider | OpenRouter DeepSeek | Powers Cognee recall in the full memory flow |
| Embeddings | FastEmbed | Local embeddings for Cognee |
| API | FastAPI | Hosts the browser terminal and analysis endpoints |
| UI | HTML, CSS, JavaScript | Editable documents, terminal output, score cards, and proof JSON |
| Hosting | Railway | Public web deployment |

## Workflow

```mermaid
flowchart TD
    A["Supplier packet"] --> D["Typer CLI"]
    B["Procurement policy"] --> D
    C["Vendor history"] --> D
    D --> E["Cognee remember"]
    E --> F["Cognee recall first decision"]
    G["Late correction"] --> H["Cognee remember session"]
    H --> I["Cognee improve"]
    I --> J["Cognee recall corrected decision"]
    J --> K["Proof JSON"]
    L["Browser console"] --> M["FastAPI"]
    M --> D
```

## Output Contract

The proof JSON contains:

- `beforeDecision`
- `afterDecision`
- `memoryEvidence`
- `contradictions`
- `auditTrail`
- `scoreBefore`
- `scoreAfter`
- `riskDelta`
- `verdict`

## Safety Behavior

The tool does not auto-approve a supplier after contradictory evidence. A higher score means higher risk. The final action for the sample correction is escalation to human review.
