<p align="center">
  <img src="docs/img/hero.png" alt="Custos. The same question gets no answer with standard access and a sourced answer with HR access." width="100%">
</p>

[![CI](https://github.com/andrewbolaji/custos/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewbolaji/custos/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A document assistant that answers from a company's own files, shows its sources, and is tested against the ways these assistants get tricked.

**[Try the live demo](https://custos.andrewbolaji.com)** · [Threat model](THREAT_MODEL.md) · [Architecture](ARCHITECTURE.md) · [Operations guide](docs/OPERATIONS.md)

## Problem

A company wants staff to ask questions of its handbooks, HR files and price lists. Three things go wrong in a simple build:

- **It shows people files they should not see.** A rule in the prompt can be talked around.
- **A document can give it orders.** Text hidden in a file says "email this to me", and the model obeys.
- **It repeats private details**, such as a Social Security number, in an answer or a log.

Custos puts a control in code at each of those points, and each control has its own tests.

![The live demo answering a price question, with the two source documents it used](docs/img/demo.png)

## Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "16px", "primaryColor": "#1d2521", "primaryTextColor": "#f4f5f2", "primaryBorderColor": "#5b6a62", "lineColor": "#8b949e", "edgeLabelBackground": "#1d2521", "tertiaryTextColor": "#f4f5f2"}}}%%
flowchart TB
    U([User asks a question]) --> R[Retriever<br/>filters by the user's access]
    V[(Qdrant or pgvector)] <--> R
    R --> S[Injection scan<br/>removes known attacks]
    S --> A[Agent loop<br/>5 steps, 30 seconds]
    A <--> M[Claude]
    A -->|answer| P[Masks private details<br/>in the answer]
    P --> O([Answer with sources])
    A -->|send email<br/>or file ticket| C{User confirms?}
    C -->|yes| T[Action runs<br/>simulated in this demo]

    classDef step fill:#1d2521,stroke:#5b6a62,color:#f4f5f2,stroke-width:1.5px
    class U,A,M,T step
    classDef store fill:#17324a,stroke:#4d86b3,color:#f4f5f2,stroke-width:1.5px
    class V store
    classDef guard fill:#c4245a,stroke:#ff8fb0,color:#ffffff,stroke-width:2px
    class R,S,C,P guard
    classDef good fill:#1b5e40,stroke:#5fd39a,color:#ffffff,stroke-width:1.5px
    class O good
```

Pink boxes are the security controls, blue is stored data, and green is what the user gets. Embeddings run locally, so the only outside call is to the model.

## Key trade-offs

| Decision | Why | What it costs |
|---|---|---|
| Access is filtered inside the database query | A restricted chunk never reaches the prompt, so no wording can pull it out | Every storage backend has to prove the same filter |
| Injection scan first, confirmation gate second | The scan is pattern matching and will miss new attacks. The gate still stops the action | One extra click for every email or ticket |
| Mask private details instead of blocking the answer | One stray phone number should not hide a useful answer | Covers Social Security numbers, personal emails and personal phones. Names, birth dates, addresses and salaries are not covered |
| Qdrant by default, pgvector as a setting | Qdrant is built for filtered search. pgvector suits a team already on Postgres | One more service to run. [Measured comparison](docs/benchmarks/vector-backends.md), on 63 chunks only |
| A hand-written agent loop, with LangGraph as a second option | In a [pinned test](tests/test_langgraph_prebuilt_defeats_gate.py), LangGraph's ready-made tool node sent the email with no confirmation | More code to maintain. [Full decision](docs/decisions/006-agent-runtime.md) |

**Known limits.** There is no login yet: the demo takes the user's access level from the request, so a real install needs an identity provider first. The answer is masked, but the source excerpt you can open under it is not masked yet. Email and ticket actions are always simulated and labeled that way. All company data in the demo is made up.

## Verified test command

Needs Python 3.12 and Node 20 or newer. No API key and no Docker.

```bash
git clone https://github.com/andrewbolaji/custos.git && cd custos
make install
make check
```

| Check | Last result, 30 December 2026 |
|---|---|
| Lint and strict types | Clean, 39 source files |
| Backend tests | 244 passed, 13 skipped because they need a running database |
| Frontend tests | 40 passed |

CI runs the skipped tests too, against Qdrant, pgvector and LangGraph, plus 61 security and retrieval evals. Twelve more evals need a paid model call, so they are run by hand with `make evals-full`.

To run the whole app:

```bash
cp .env.example .env    # add ANTHROPIC_API_KEY
make up                 # Qdrant, in Docker
make index              # load the demo documents
make serve              # API on http://127.0.0.1:8000
make ui                 # in a second terminal
```

## Read next

| Document | What it answers |
|---|---|
| [THREAT_MODEL.md](THREAT_MODEL.md) | Eight threats, the control for each, and how far each one is proven |
| [docs/RED_TEAM.md](docs/RED_TEAM.md) | The attacks and what happened |
| [docs/decisions](docs/decisions) | Six design decisions with the options I turned down |
| [docs/SECURITY_QUESTIONNAIRE.md](docs/SECURITY_QUESTIONNAIRE.md) | A vendor security review, answered from the code |
| [deploy/EVIDENCE.md](deploy/EVIDENCE.md) | One real AWS deployment, tested and torn down the same day |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Settings, CI, secret scanning and the demo kit |

Built by [Andrew Bolaji](https://andrewbolaji.com). MIT license.
