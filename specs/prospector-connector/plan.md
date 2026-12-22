# CONN-PROSPECTOR-CONNECTOR — Implementation plan

Governing spec: [spec.md](spec.md). Rows: [requirements.md](requirements.md).

## Summary

One read-only connector turns open sources into candidates with keys and origins and hands the choice over.

## Technical Context

- **Language/Version**: Python 3.14, floor 3.12
- **Primary Dependencies**: scion-sdk with its `mcp` extra; no other runtime dependency
- **Storage**: N/A; the connector keeps no store
- **Testing**: pytest with recorded answers; the SDK conformance plugin
- **Target Platform**: Linux container, not root
- **Project Type**: connector, delivered as source from its repository and as a container image; no package index
- **Performance Goals**: p95 under 2 s for one read page of one upstream, without the upstream time
- **Constraints**: 2 parallel queries, 1,000 per day at a public instance, 500 candidates, 24 hours cache
- **Scale/Scope**: one household or one small business; at most 10 requests per second at the peak

## Constitution Check

- Connector scope: pass. Open sources of organizations: open map data, business registries and an optional place service is one subject.
- No engine mirror: pass. The connector returns records and keeps none.
- Destructive operations: pass. Each write previews first and runs on a plan reference.
- No secret in text: pass. Each credential is a secret reference.
- Specs name no person, place or address: pass.

## Project Structure

```text
prospector_connector/                      new
  __init__.py                 new, the connector entry point
  tools/                      new, sources, prospects
  normalize.py                new, code module
  data/sources.yaml           new, permitted and refused sources
  connector.yml               new, systems, limits, exclusions, roles, capabilities and code list
  descriptions/               new, the pinned interface descriptions
  ontology/                   new, the pack that rolls up to the core
  prompts/                    new, the agents
  skills/                     new
tests/                        new
```

## Phase 0: Research

The grounding, the assumptions and the decisions are in [research.md](research.md).

## Phase 1: Design

A search builds bounded queries, maps each answer through the allow list, adds origins and merges on strong keys. The handoff changes the shape only.

- **Owner:** this repository owns the calls and the mapping. The engine owns joins and judgements, and the host owns confirmation.
- **Cohesion:** One module per subject of the tools; a system changes alone.
- **Dependency direction:** Tools call the declared operations, and the SDK sends the requests. Nothing imports another connector.
- **Interface depth:** Five tools hide three providers and the page mapping. Call sites: the packaged agent and the outreach planner of the host.
- **Special cases:** A refused directory is data in one list and no code path.
- **State:** None beyond the bounded response cache and the request budget of the SDK in one process.
- **Environment:** Offline tests with recorded answers. A live call needs the settings of the system.

### Settings

| Setting | Kind | Meaning |
|---|---|---|
| `PROSPECTOR_OPENMAP_BASE_URL`, `PROSPECTOR_CONTACT` | address, text | query service and contact in the user agent |
| `PROSPECTOR_REGISTRIES` | text | data sets with column map, licence and terms date |
| `PROSPECTOR_REGISTRY_TOKEN` | secret | application token |
| `PROSPECTOR_PLACES_KEY`, `PROSPECTOR_PLACES_DAILY_CAP` | secret, number | place service, off without a key |

## Phase 2: Task approach

The declaration comes first, reads next, writes after them, then content and deployment. Rows on different systems run in parallel.

## Complexity Tracking

None.

## Build contract

- Cyclomatic complexity 10 and cognitive complexity 15 per function.
- Clone similarity under 0.85 at 40 tokens; 300 lines and 10 functions per file.
- `uv run pytest tests`, `scion-connector check` and `pre-commit run --all-files` pass without a suppression.

## Production caller chain

A person asks an agent, the agent calls `fleet.call` of the host, the host previews a write and asks for the confirmation, the served tool runs, the SDK sends the request of the declared operation. Obsolete paths to delete: none.

## Cross-repo seams

- prospector-connector and its neighbours: `CONN-PROSPECTOR-CONNECTOR-R001.1` and the rows named in the contract. Contract: [neighbour-seams.md](contracts/neighbour-seams.md).
