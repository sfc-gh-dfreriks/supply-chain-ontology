# Supply Chain Ontology

A supply-chain disruption and traceability app **built on Snowflake Business
Ontology**. Every page runs on the governed "Supply Chain" domain: 21 concepts,
26 typed relationships and 25 representations linking each concept to the
Snowflake objects that hold its data. Model a supplier failure or a plant
outage, watch it ripple through the network, plan the recovery inside real
capacity, and trace a bad component lot to the customers it reached.

**The agent searches the ontology.** The Cortex agent `SAP_SUPPLY_CHAIN.ONTOLOGY.SUPPLY_CHAIN_AGENT` has Business Ontology search (`business_ontology`, plus read-only ontology reads via `system_execute_sql`) alongside its Analyst and hierarchy tools: it reads governed definitions, cites `domain.concept`, labels numbers Governed / Derived / Bound table and searches before declining unknown terms. Numbers still come from the semantic views; US regions only. Before/after checks: `client/src/data/agent_search.json` ([docs/08](docs/08-ontology-layer.md#the-agent-searches-business-ontology)).

---

## How it is built on the ontology

Nothing in the app names a table. Each input is found by walking the governed
domain, then read from the representation a steward linked to that concept:

| App input | Found by walking | Concept → representation |
|---|---|---|
| Suppliers, plants, customers | endpoints of **supplies** and **ships to** | Supplier, Plant, Customer → `VW_ONT_*` |
| Material flows | the kinds (IS_A) of the concept **Material Category classifies** | Inbound / Outbound / Inter Plant Flow → `VW_ONT_*` |
| Capacity and inventory buffers | Plant properties | Plant → `VW_ONT_PLANT` |
| Substitution (who can make what) | Material Category, **produced by** Plant | Material Category → `ONTOLOGY.V_PRODUCES` |
| Order economics | Sales Order, **fulfilled by** Plant | Sales Order → `ANALYTICS.DT_ORDER_FULFILLMENT` |
| Digital thread | System Serial **has part** Component Lot, **shipped on** Sales Order, **placed by** Customer | Component Lot → `VW_ONT_LOT_BLAST_RADIUS`, plus class views |
| Operations pulse | Plant and Equipment facts | Plant → `DT_OPERATING_RATE`, `DT_COMPONENT_COVER`; Equipment → `DT_EQUIPMENT_HEALTH`, `A_WORK_CENTER` |

Change a relationship or representation in Snowflake and the next refresh reads
from the new place. The rewrite was gated on parity: all nine scenario presets
and the full digital thread produce identical results to the previous,
table-driven version.

What Business Ontology does not model, and so stays in the scenario engine's
code: plant-to-plant transfer as an edge type, cardinality, the substitution
rule (same category plus spare hours) and buffer timing.

---

## Running it

```bash
npm install
npm run dev              # server :3009, client :5179
```

Open <http://localhost:5179>. The pages read exported JSON, so they run with no
connection. Ask Cortex (AI_COMPLETE, `claude-opus-5-5`) needs `server/.env`:

```
SNOWFLAKE_ACCOUNT=…
SNOWFLAKE_USER=…
SNOWFLAKE_PRIVATE_KEY_PATH=…
PORT=3009
```

---

## Pages

In sidebar order; the app opens on Ontology.

| Page | What it shows |
|---|---|
| **Ontology** | The governed Supply Chain domain: graph, each concept's definition, relationships, representations and change history (with a link to Snowsight), and the table of what the app reads through it |
| **Executive Dashboard** | Operations pulse (OTIF, late cost, operating rate, tool risk, component cover per plant), the governed domain, and the network the scenarios run on |
| **Snowflake Ontology Details** | Snowsight screenshots of the same domain (graph, list, Supplier and Plant nodes, history), so viewers see where it is defined and approved |
| **Cortex Sense** | The Cortex Sense context over the supply chain: sources it reads, build state, the drafts it proposed and a coverage heatmap (live only) |
| **Sense → Ontology** | The governed domain before and after what Sense proposed: new concepts and edits, waiting for a steward (live only) |
| **Ask with Sense** | The grounding context Sense retrieves for a question, drawn as its path through concepts, tables and columns (live only) |
| **Ask Cortex** | Questions across the whole supply chain, answered from the governed domain, operations, the digital thread and every preset scenario with its recovery plan; suggested questions are pre-answered on the public site |
| **Guided Demo** | Eight-step walkthrough of the hurricane scenario, ending in the governed S/4HANA writeback |
| **Scenario Studio** | Build a disruption from five event types; results bucketed by the response each needs |
| **Ripple Map** | Geography and topology side by side, the cascade played one lane at a time |
| **Mitigation & Recovery** | The recovery as a movie, one beat per reroute, then the plan: reroutes inside real capacity (old lanes red, new lanes dashed green), what cannot be saved and why, plus an AI you can interrogate |
| **Execute in S/4HANA** | The plan as S/4HANA document changes: the Business Ontology Action contracts, a change request with every criterion checked, a second-person approval acknowledging the transactional change, then the OData calls and change documents S/4 received |
| **Digital Thread** | Orders, built systems, component lots and tools: "which customers did this bad lot reach?" answered by walking the governed relationships |
| **Ask Cortex** (most pages) | A grounded AI_COMPLETE reading of the view on screen, citing the governed definitions |

Old links to `#optimize` open Mitigation & Recovery.

---

## Cortex Sense

The Cortex Sense context `SAP_SUPPLY_CHAIN.PUBLIC.SUPPLY_CHAIN` is bound to the Supply Chain domain. It reads the
`VW_ONT_*` class views (without the hierarchy helpers `VW_ONT_HIERARCHY_STATS` and `VW_ONT_SUBCLASS_OF`), the tables
the concepts are represented by (`V_PRODUCES`, `DT_ORDER_FULFILLMENT`, `DT_OPERATING_RATE`, `DT_COMPONENT_COVER`,
`DT_EQUIPMENT_HEALTH`, `A_WORK_CENTER`) and the semantic views `SUPPLY_CHAIN_BASE` and `SUPPLY_CHAIN_ONTOLOGY_MODEL`
on `COMPUTE_WH`. Its builds draft into the domain; nothing is published until a steward approves it in Snowsight.
The three Sense pages read it through `server/src/services/sense.ts` (`/api/sense/*`), read-only, and match the
Procure to Pay Ontology app. They are **live only**: nothing about the context is baked, so the public site and the
Native App show a "needs a live connection" note there. Scope changes, rebuilds and approvals happen in Cortex Code
(`$context-builder`) or Snowsight, never from the app.

**Sense visuals.** The Cortex Sense page opens with an animated flow (sources the context reads, its build state, the
drafts it proposed) and a coverage heatmap read back from the context, one page per object in scope (the `VW_ONT_*`
rule is expanded to the views it matches now). Sense → Ontology shows the domain before and after the proposals
(`/api/sense/graph`); a proposal is placed next to the concept whose representation it names, or the semantic views it
was drafted from. That placement is inferred, never a relationship Sense drafted. Ask with Sense draws the question's
path through concepts, tables and matching columns (`/api/sense/trace`).

---

## Briefing documents

Two Word deliverables are generated from `tools/facts.py`, which reads the exported
ontology, network and thread plus the baked scenario results, so their figures
cannot drift from what the app reports:

```bash
python3 tools/build_management_summary.py # executive briefing
python3 tools/build_demo_scripts.py       # six per-persona demo scripts
```

| Document | Contents |
|---|---|
`Supply_Chain_Ontology_Management_Summary.docx` | 11 sections: exposure, scenario library, personas, a recommended showcase, and an explicit real-versus-modelled table |
`Supply_Chain_Ontology_Demo_Scripts.docx` | Six standalone scripts — Risk Manager, VP/COO, CFO, Plant Manager, Account Director, Architect — each with an action/say table, the numbers to land, a closing line and expected questions |

Both write to `~/Documents/SAP/`. Layout helpers live in `tools/docx_kit.py`, shared
by both generators so they cannot drift apart in styling.

---

The same module feeds `build_project_guide.py`, `build_demo_deck.py` and
`build_docs_docx.py` (the markdown in `docs/` as Word). Run `npm run refresh` first
if the ontology has changed.

---

## Presales kit

The kit is published in [`presales_kit/`](presales_kit/) (12 files; all data is synthetic). The builders write to
`~/Documents/SAP/Presales_Kits/Supply_Chain_Ontology_Presales_Kit/`; copy the result into `presales_kit/` and commit after a rebuild.

| File | What it is |
|---|---|
| [`00_Presales_Overview.pptx`](presales_kit/00_Presales_Overview.pptx) | Overview deck for the customer conversation |
| [`00_START_HERE.docx`](presales_kit/00_START_HERE.docx) | What is in the kit and the order to use it |
| [`01_Management_Summary.docx`](presales_kit/01_Management_Summary.docx) | One-page business summary |
| [`02_Demo_Scripts_by_Persona.docx`](presales_kit/02_Demo_Scripts_by_Persona.docx) | Click-by-click demo scripts for each persona |
| [`03_SE_Quick_Start.docx`](presales_kit/03_SE_Quick_Start.docx) | Get the demo running fast |
| [`04_Walkthrough_Narrated_7min19.mp4`](presales_kit/04_Walkthrough_Narrated_7min19.mp4) | Narrated walkthrough video |
| [`05_Technical_Handbook.docx`](presales_kit/05_Technical_Handbook.docx) | Technical handbook: how the app is built |
| [`06_Setup_and_Access.docx`](presales_kit/06_Setup_and_Access.docx) | Accounts, the Native App listing and access |
| [`07_Background/AI309_Summit_Deck_ExternalShare.pptx`](presales_kit/07_Background/AI309_Summit_Deck_ExternalShare.pptx) | Background: Summit session deck |
| [`07_Background/Ontology_Layer_Deep_Dive.docx`](presales_kit/07_Background/Ontology_Layer_Deep_Dive.docx) | Background deep dive |
| [`SAP_Supply_Chain_Ontology_Demo.pptx`](presales_kit/SAP_Supply_Chain_Ontology_Demo.pptx) | Demo deck |
| [`SAP_Supply_Chain_Ontology_Project_Guide.docx`](presales_kit/SAP_Supply_Chain_Ontology_Project_Guide.docx) | Project guide: build history and decisions |

A separate set of deliverables aimed at a Snowflake SE rather than a customer,
published to the SAP Partnership Compass page on Seismic. Seismic has no API, so
the generators write a local folder and the upload is manual.

```bash
python3 tools/build_presales_kit.py   # three Word documents
python3 tools/build_presales_deck.py  # ten-slide deck, screenshots from the video
```

Both write to `~/Documents/SAP/Presales_Kits/Supply_Chain_Ontology_Presales_Kit/` and read
figures from `tools/facts.py`. The kit builder also refreshes its copies of the
management summary, demo scripts, handbook, demo deck and project guide, so run
it last.

| File | Contents |
|---|---|
| `00_START_HERE.docx` | What is in the kit, which file to open when, the demo in six numbers, the real-versus-modelled discipline |
| `03_SE_Quick_Start.docx` | Positioning, a ten-minute demo path, the scenario library, persona-to-page map, discovery questions, seven objections with answers |
| `06_Setup_and_Access.docx` | Live URL, local run, the Snowflake object inventory across both schemas, the scope rule |
| `00_Presales_Overview.pptx` | Ten slides — problem, product, cascade, response, result, library, architecture, real-versus-modelled, the ask |

The remaining kit files are copies of existing assets: the management summary, the
demo scripts, the documentation handbook and the narrated walkthrough video.

`build_presales_deck.py` captures five screenshots from the running app with
Playwright (`npm run dev`; the hurricane preset is loaded through
`sessionStorage['sc.preset']`), cached in `tools/.presales_shots/` and reused if
the app is down.

The narrated walkthrough (`04_Walkthrough_Narrated_7min19.mp4`, re-recorded
16 Nov 2026) opens on Snowflake Business Ontology, shows the agent searching it, then runs the hurricane scenario
and the red/green recovery, then posts the plan to S/4HANA through the governed approval. Its script is `tools/video/segments.py`.

Check the deck renders before shipping it — a text box that overflows in
PowerPoint is invisible in the XML:

```bash
soffice --headless --convert-to pdf 00_Presales_Overview.pptx --outdir /tmp/deckchk
pdftoppm -png -r 70 /tmp/deckchk/00_Presales_Overview.pdf /tmp/deckchk/p
```

Wide screenshots do not fit a full-width slide: at 1600×1000 a 12-inch box is
height-bound and the image lands at barely half the available width. The picture
slides put the screenshot in a 7.6-inch column with the KPI cards stacked beside
it instead.

---

---

## Executing the recovery in S/4HANA (Action nodes)

The **Execute in S/4HANA** page carries the Mitigation & Recovery reroutes through to SAP S/4HANA, governed by
**Action nodes** in the Supply Chain domain (the pattern in *Ontology Execution
and Writeback*): the ontology holds each operation's contract, the app checks it,
and only the procedure the contract names writes.

| Action (Supply Chain domain) | Acts on | S/4HANA change | Runs via |
|---|---|---|---|
| **Reassign Delivering Plant** | Sales Order | `PATCH A_SalesOrderItem.ProductionPlant` (VBAP-WERKS) | `S4_WRITEBACK.S4_REASSIGN_DELIVERING_PLANT` |
| **Create Planned Order** | Plant | `POST A_PlannedOrder` (PLAF) | `S4_WRITEBACK.S4_CREATE_PLANNED_ORDER` |
| **Approve Recovery Change Request** | Sales Order | governance gate | `S4_WRITEBACK.SP_DECIDE_CR` |

The app finds these by walking `ACTS_ON` into Sales Order and Plant
(`FIND_ACTIONS_FOR_ENTITY`), never by name, so a steward adding an Action changes
what the page offers.

**Flow:** raise a change request (one row per S/4 document, every contract
criterion checked, nothing written) → a second person approves → post → review
the OData calls and change documents → reverse for a demo reset.

**Governance**, enforced in Snowflake, not just the UI:
- the approver must hold `SC_RECOVERY_APPROVER` and must not be the requester;
- the approver must tick three acknowledgements, including that this changes live
  transactional data, and type `POST TO S4HANA`;
- the server recomputes the plan and refuses approval or posting if it no longer
  matches the request (plan hash);
- each Action procedure re-checks its own criteria and refuses any call that does
  not match an approved, eligible item, so calling it directly does nothing;
- every change is recorded in CDHDR/CDPOS-style change documents under the approver.

**What is simulated:** the S/4HANA system (S4H, client 100) is modelled in
`SAP_SUPPLY_CHAIN.S4_WRITEBACK`: document mirrors seeded with one open sales order
item per customer lane, change documents, and an outbox holding the exact OData
call S/4 would receive, with a simulated response. No real S/4HANA connection is
made. Pointing the Action procedures at an external function or connector for the
real OData services would leave the contracts and governance unchanged.

```bash
snow sql -f sql/ontology/10_s4_writeback.sql      # or run it in a worksheet
python3 tools/create_recovery_actions.py          # Action nodes (idempotent)
python3 tools/test_s4_writeback.py                # 20 governance checks
APP=http://localhost:5179 python3 tools/shoot_writeback.py   # UI walk-through + screenshots
```

The public build shows a baked example read-only
(`python3 tools/bake_static.py --only-writeback`).

---

## Public static build

A credential-free snapshot for sharing. `VITE_STATIC=1` makes the client read
pre-baked JSON from `client/public/data/` instead of calling `/api`.

```bash
npm run dev            # in one shell — the baker reads from the live API
npm run bake           # snapshots, incl. one per concept and ~80 Ask Cortex answers
npm run build:static
npm run preview:static # http://localhost:8899
```

Commit `client/public/data/*.json`. The public build shows the baked default
Ask Cortex answer for each preset view, lot and concept; follow-up questions and
custom sliders need the live app.

---

## Usage attribution

Every Snowflake session the app server opens is tagged, so its use can be tracked in the account's own query history.
The server (`server/src/services/snowflake.ts`) runs `ALTER SESSION SET QUERY_TAG` on connect with:

```json
{"wm":"sf_solutions","uc":"supply_chain_ontology","v":"1.0.0","dep":"internal","cmp":"app_server"}
```

`uc` names the app, `dep` the deployment (`internal` when run in our accounts) and `cmp` the component. The agent `SUPPLY_CHAIN_AGENT` also
carries the object tag `MFG_ADMIN.USAGE.WC_USE_CASE`, which covers work without a session tag (dynamic-table refreshes,
agent calls from Snowflake CoWork). To see usage:

```sql
SELECT DATE_TRUNC(day, START_TIME)::DATE AS day, COUNT(*) AS queries, COUNT(DISTINCT USER_NAME) AS users
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE TRY_PARSE_JSON(QUERY_TAG):uc::STRING = 'supply_chain_ontology'
  AND START_TIME >= DATEADD(day, -30, CURRENT_TIMESTAMP())
GROUP BY 1 ORDER BY 1;
```

The tag is attribution, not enforcement, and `ACCOUNT_USAGE` lags by up to about 45 minutes.

## Refreshing the data

One command, in order, and it fails loudly if anything is out of step:

```bash
npm run refresh        # python3 tools/refresh_all.py
```

| Step | Tool | Output |
|---|---|---|
| 1 | `export_business_ontology.py` | `data/sc_business_ontology.json`: the domain |
| 2 | `export_ontology_network.py` | `data/sc_network.json`: the scenario network, found by walking the domain |
| 3 | `export_ops_thread.py` | `data/sc_ops_thread.json`: thread and pulse, found the same way |
| 4–6 | build, serve, `bake_static.py` | `client/public/data/*.json` |
| 7 | reconcile | re-walks the domain and compares with steps 2–3 |

`python3 tools/refresh_all.py --check` reconciles without changing anything.
Both walking exporters also take `--check` on their own.

All three exporters are read-only: `SYSTEM$GET_GLOSSARY_*` calls and SELECTs on
represented objects.
