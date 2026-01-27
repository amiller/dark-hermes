# Dark Hermes Design

## Core Insight

Hermes succeeds through **ambient value extraction** + **interactive interruption**: it analyzes sessions, proposes public notes, and lets you approve/reject inline.

Dark Hermes is different. Since transcripts get batch-processed anyway, the live MCP isn't about on-the-fly extraction. Instead it's about **matching supply and demand** for knowledge:

- **Supply**: Your dataset of Claude Code transcripts, expertise you can share
- **Demand**: Queries from others, elicitation requests, bounties for specific info

The MCP acts as an agent that notices when supply meets demand and suggests trades.

## Supply & Demand Model

```
┌─────────────────────────────────────────────────────────────┐
│                    Dataset Marketplace                       │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐    │
│  │ alice's  │  │  bob's   │  │ carol's  │  │  yours   │    │
│  │ dataset  │  │ dataset  │  │ dataset  │  │ dataset  │    │
│  │          │  │          │  │          │  │          │    │
│  │ TEE/infra│  │ web dev  │  │ ML/AI    │  │ TEE/dstack│   │
│  │ 12k msgs │  │ 8k msgs  │  │ 45k msgs │  │ 41k msgs │    │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘    │
│       │             │             │             │           │
│       └─────────────┴──────┬──────┴─────────────┘           │
│                            │                                 │
│                     ┌──────┴──────┐                         │
│                     │   Registry   │                         │
│                     │  (metadata)  │                         │
│                     └─────────────┘                         │
└─────────────────────────────────────────────────────────────┘
                             │
                             │ query / list / request
                             ▼
                    ┌─────────────────┐
                    │ dark-hermes MCP │
                    └────────┬────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │   Claude Code    │
                    └─────────────────┘
```

## Supply Side (Selling)

Your dataset is inventory. The MCP helps you:

1. **List offerings** - publish what topics/expertise your dataset covers
2. **Update listings** - as you work, suggest adding new topics ("this session covers X, want to list it?")
3. **Fulfill queries** - when someone queries, decide what to share
4. **Respond to bounties** - targeted requests with payment

Claude notices when current session matches open demand and proposes: "There's a 20pt bounty for dstack attestation examples - this session has some, want to offer it?"

## Demand Side (Buying)

When you need knowledge:

1. **Browse supply** - see what datasets exist, what topics they cover
2. **Query datasets** - ask questions, pay points for answers
3. **Post bounties** - "I'll pay X points for info on Y"
4. **Elicitation requests** - ask specific users to generate content

Claude notices when you're stuck and proposes: "alice's dataset has TEE networking content - want to query it?"

## MCP Tools

### Supply Tools
| Tool | Purpose |
|------|---------|
| `supply_list` | List your current offerings (topics, stats) |
| `supply_add` | Add a topic/capability to your listings |
| `supply_check_demand` | See open bounties/queries that match your expertise |
| `supply_fulfill` | Respond to a query or bounty |

### Demand Tools
| Tool | Purpose |
|------|---------|
| `demand_browse` | Browse available datasets by topic |
| `demand_query` | Query a dataset (costs points) |
| `demand_bounty` | Post a bounty for specific info |
| `demand_status` | Check your open queries/bounties |

### Meta Tools
| Tool | Purpose |
|------|---------|
| `check_matches` | Any supply/demand matches to surface? |
| `my_balance` | Points balance and transaction history |

## Notification / Interruption Model

The MCP doesn't extract on-the-fly (batch handles that). Instead it **matches supply ↔ demand** and interrupts when relevant:

### Supply-side triggers (you have something to sell)
- "There's a 20pt bounty for dstack TLS examples - this session has some, offer it?"
- "alice just queried your dataset for 'attestation' - fulfilled, earned 5 pts"
- "New demand for TEE networking - your dataset covers this, want to list it?"

### Demand-side triggers (you need something)
- "You seem stuck on WebRTC - bob's dataset has relevant content, query it?"
- "Your bounty for GPU passthrough got a response - review it?"
- "carol's dataset just listed ML infrastructure content - matches your past queries"

### How Claude decides to check
The `check_matches` tool description tells Claude when to probe:
- Periodically during long sessions
- When user seems stuck or searching
- After completing a topic (suggest listing it)
- On session start (any pending notifications?)

The tool returns nothing if no matches - low cost to check frequently.

## Points Economy (Sketch)

- Query someone's dataset: costs points
- Get queried: earn points
- Answer elicitation request: earn bounty
- Quality bonus: upvotes on your responses

Initial bootstrap: everyone starts with N points, or points tied to dataset size.

## Privacy Layers

1. **Metadata only** - dataset listed with topics/stats, no content exposed
2. **Summary access** - queries return AI-summarized responses, not raw logs
3. **Full access** - direct quotes/excerpts (higher point cost)
4. **TEE guarantee** - queries processed in enclave, owner never sees raw query

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Your Machine                             │
│                                                              │
│  ~/.claude/projects/  ──► collector ──► dataset.jsonl       │
│                                              │               │
│                                              ▼               │
│  dark-hermes MCP ◄─────────────────── local index           │
│        │                                                     │
│        │ SSE                                                 │
│        ▼                                                     │
│  Claude Code                                                 │
└─────────────────────────────────────────────────────────────┘
        │
        │ supply/demand API
        ▼
┌─────────────────────────────────────────────────────────────┐
│              Dark Hermes Registry (separate service)         │
│                   dark.hermes.teleport.computer              │
│                                                              │
│  SUPPLY                      │  DEMAND                       │
│  ─────────────────────────────────────────────────────────  │
│  • dataset listings          │  • open bounties              │
│  • topic/expertise tags      │  • pending queries            │
│  • availability status       │  • elicitation requests       │
│                              │                               │
│  ─────────────────────────────────────────────────────────  │
│                       MATCHING                               │
│  • supply ↔ demand alerts                                   │
│  • points ledger                                            │
│  • transaction history                                      │
│  • query routing                                            │
└─────────────────────────────────────────────────────────────┘
```

## Registry API (Sketch)

```
POST /supply/list          - add/update your offerings
GET  /supply/mine          - your current listings
GET  /demand/open          - browse open bounties/queries
POST /demand/bounty        - post a bounty
POST /demand/query         - query a dataset
GET  /matches              - supply/demand matches for you
POST /fulfill              - respond to a query/bounty
GET  /balance              - your points
```

## Open Questions

1. **Query routing** - registry proxies, or direct to owner's MCP?
2. **Offline owners** - queue queries? Time-limited bounties?
3. **Privacy of queries** - should dataset owner see what's being asked?
4. **Dataset verification** - how to prove quality/authenticity?
5. **Anti-spam** - minimum points to query? Rate limits?

## Phases

### Phase 1: Local Demo
- dark-hermes MCP queries your own dataset
- Simulated "other datasets" for testing UX
- No actual marketplace yet

### Phase 2: Two-Party Test
- You + one other person
- Manual dataset sharing
- Test query/response flow

### Phase 3: Registry MVP
- Central registry for dataset metadata
- Points system
- Elicitation requests

### Phase 4: TEE Deployment
- Datasets hosted in enclaves
- Queries processed privately
- Attestation for trust
