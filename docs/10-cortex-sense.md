# 10. Cortex Sense: the context layer

Business Ontology owns meaning; Cortex Sense owns sources and retrieval. The two work together: the
Supply Chain domain says what a concept is and where its data lives, and the Sense context indexes that data
so agents (Cortex Code, Cortex Agents, CoWork) get grounded context before they write SQL.

---

## The context

| | |
|---|---|
| Context | `SAP_SUPPLY_CHAIN.PUBLIC.SUPPLY_CHAIN` |
| Managing domain | Supply Chain (`479851272`), bound permanently |
| Reads | the `VW_ONT_*` class views (without the hierarchy helpers `VW_ONT_HIERARCHY_STATS` and `VW_ONT_SUBCLASS_OF`), the tables the concepts are represented by (`V_PRODUCES`, `DT_ORDER_FULFILLMENT`, `DT_OPERATING_RATE`, `DT_COMPONENT_COVER`, `DT_EQUIPMENT_HEALTH`, `A_WORK_CENTER`) and the semantic views `SUPPLY_CHAIN_BASE` and `SUPPLY_CHAIN_ONTOLOGY_MODEL` |
| Build | runs on `COMPUTE_WH` as the owning role; weekly target lag |
| Drafts | new concepts and edits go to the domain as drafts; nothing is published until a steward approves it in Snowsight |

Scope changes, rebuilds and approvals happen in Cortex Code (`$context-builder`) or Snowsight, never from the app.

## The three pages

| Page | What it shows | API |
|---|---|---|
| Cortex Sense (`#sense`) | an animated flow (sources, build state, drafts proposed), the workspace, build progress and a coverage heatmap: one page per object read back from the context (purpose, grain, keys, example questions, described columns, synonyms) | `/api/sense/status`, `/api/sense/coverage` |
| Sense → Ontology (`#sense-drafts`) | the domain before and after the proposals; each proposal is placed next to the concept built on the object it names, or the semantic view it was drafted from. That placement is inferred, never a relationship Sense drafted | `/api/sense/drafts`, `/api/sense/graph` |
| Ask with Sense (`#sense-ask`) | the grounding context an agent receives for a question, drawn as its path through concepts, tables and matching columns; try “Which customers received a component lot, and through which system serials?” | `/api/sense/lookup`, `/api/sense/trace` |

All three are read-only and call `SYSTEM$CORTEX_AGENT_CORTEX_CONTEXT_BUILDER` and
`SYSTEM$CORTEX_AGENT_CORTEX_CONTEXT` through `server/src/services/sense.ts`. Placement on Sense → Ontology
matches draft text against the representation objects (`VW_ONT_*`, `DT_*`, `A_WORK_CENTER`) a concept is bound to.

## Live only

Nothing about the context is baked: its id, scope and draft link are account-specific. The public site and the
Native App show a "needs a live Snowflake connection" note on these pages; run the app locally to demo them.
Before the first build finishes the pages show the scope and "not started", and coverage shows every object as
not yet indexed.
