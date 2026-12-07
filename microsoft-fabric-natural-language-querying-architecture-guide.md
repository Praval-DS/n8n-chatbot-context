# Natural Language Querying over Microsoft Fabric — Complete Options Guide

**Version:** 1.0 · **Last verified:** July 2026
**Scope:** Every viable way to let a human (or an agent) ask a question in natural language and get an answer grounded in data held in Microsoft Fabric — Lakehouse, Warehouse, Power BI semantic models, KQL/Eventhouse, Fabric SQL DB, mirrored databases, and Fabric IQ ontologies.
**Audience:** Data/AI architects and engineers choosing an implementation pattern.

> **Preview warning:** Fabric moves fast. Items marked `[PREVIEW]` had preview status as of July 2026 and their tool names, endpoints, and response schemas can change without notice. Always re-verify against Microsoft Learn before committing to a design.

---

## 1. How to think about the problem (read this first)

Almost every "chat with my Fabric data" architecture is the same four responsibilities, assigned to different owners. The only real design decision is **who owns each box.**

| Responsibility | What it means | Who can own it |
|---|---|---|
| **1. Conversation host** | Where the user types. Chat UI, auth, session state, history. | Fabric portal, Copilot Studio, Teams, M365 Copilot, Foundry agent, your own web app, n8n, VS Code, CLI |
| **2. Reasoning / orchestration** | Decides intent, picks a data source, plans multi-step work, handles follow-ups, writes the final prose answer. | Fabric Data Agent, Copilot Studio orchestrator, Foundry agent, your own LLM loop (Semantic Kernel / LangGraph / n8n) |
| **3. Query generation** | NL → SQL / DAX / KQL / GraphQL / ontology query. This is where accuracy is won or lost. | Fabric Data Agent (NL2SQL/NL2DAX/NL2KQL), Power BI Copilot engine (via Remote PBI MCP), Fabric IQ NL2Ontology, or your own prompt + schema index |
| **4. Query execution** | Runs the generated query and returns a rowset. Enforces identity and RLS. | SQL analytics endpoint, Warehouse, Analysis Services engine (XMLA / Execute Queries API), Eventhouse, GraphQL API |

**Key insight:** boxes 3 and 4 are the parts Microsoft is racing to commoditise. Box 1 and 2 are where you still add value. Any architecture where *you* own box 3 (hand-rolled NL2SQL/NL2DAX) now needs an explicit justification, because the platform's version is improving monthly and is billed as capacity rather than as your own engineering time.

### The two-axis mental model

```
                    OWN LESS  ◄──────────────────────►  OWN MORE
                  (fast, governed, opaque)      (slow, flexible, yours)

  Business-user      Copilot in     Fabric Data     Remote PBI MCP    Custom NL2DAX /
  surface            Fabric/PBI  →  Agent        →  + your agent   →  NL2SQL stack
                                       │                 │
  Developer /        Agent Skills   Fabric IQ        GraphQL API    Execute Queries
  agent surface      + Copilot CLI   Ontology MCP    + MCP          REST / XMLA / TDS
```

---

## 2. TL;DR decision matrix

| # | Option | Best for | Query gen owner | Identity model | Status (Jul 2026) | Effort |
|---|---|---|---|---|---|---|
| 1 | **Copilot in Fabric / Power BI** | Zero-build self-service inside Fabric or a report | Microsoft | Signed-in user | GA | None |
| 2 | **Fabric Data Agent** | The default enterprise answer. Multi-source NL Q&A, governed, reusable | Microsoft (NL2SQL/DAX/KQL) | Signed-in user (Entra, OBO) | GA (Preview runtime opt-in) | Low–Medium |
| 3 | **Fabric Data Agent + Copilot Studio (connected agent)** | Business chatbot in Teams/web, mixing data Q&A with docs, tickets, actions | Microsoft (delegated to Data Agent) | Signed-in user | `[PREVIEW]` | Medium |
| 4 | **Fabric Data Agent MCP endpoint** | Your own app/agent calling the Data Agent as a tool | Microsoft | Signed-in user (OBO) | `[PREVIEW]` | Medium |
| 5 | **Remote Power BI MCP server** | Semantic-model-only chat, any MCP client, any LLM | Microsoft Copilot DAX engine *or* your LLM | User identity **or** service principal | `[PREVIEW]` | Low–Medium |
| 6 | **Fabric IQ Ontology + NL2Ontology** | Cross-domain business-vocabulary questions, multi-hop, operational context | Microsoft (NL2Ontology) | Signed-in user (OBO only) | Fabric IQ GA; Ontology GA "coming months" | High |
| 7 | **Foundry agent + `fabric_iq_preview` tool** | Custom pro-code agent needing Fabric grounding + other Azure tools | Microsoft (Fabric IQ) | Signed-in user (OBO) | `[PREVIEW]` | Medium–High |
| 8 | **Fabric GraphQL API (+ GraphQL MCP)** | Typed, predictable, low-token access to Lakehouse/Warehouse/SQL DB | Your LLM writes GraphQL | User or SP, per GraphQL item config | GA API; MCP sample is dev-only | Medium |
| 9 | **Custom NL2SQL / NL2DAX stack** (n8n, Semantic Kernel, LangGraph) | Non-Microsoft channels, bespoke UX, aggressive caching, cost control, deep control of prompts | **You** | Whatever you build (usually SP) | You own it | High |
| 10 | **M365 Copilot / Copilot Chat / Cowork** | Answers where people already work, no new UI | Microsoft | Signed-in user | Rolling out (Frontier) | Low |
| 11 | **GitHub Copilot CLI + Agent Skills for Fabric** | Developers and analysts querying from the terminal | Microsoft | Signed-in user | Recent, open source | Low |
| 12 | **Dev-time MCP servers** (Fabric MCP Server, PBI Modeling MCP) | *Building and documenting* Fabric artifacts, not end-user Q&A | Your coding agent | Developer identity | GA / evolving | Low |

---

## 3. Option deep dives

### Option 1 — Copilot in Fabric and Copilot in Power BI

**What it is:** The built-in chat panes. Copilot in Power BI answers questions against a semantic model or report; Copilot in Fabric assists in notebooks, Data Factory, and warehouse editors.

**When to use it**
- You want to prove value this week with zero build.
- Users already live in Power BI reports and just need a Q&A pane.
- You're benchmarking: whatever Copilot achieves out of the box is the floor your custom solution must beat.

**When not to use it**
- You need to reach users outside Fabric/Power BI (Teams-only users, external portals, APIs).
- You need multi-source questions ("compare warehouse actuals to the lakehouse forecast").
- You need to control or audit the generated query, or inject business rules.

**Pros:** No build. Governed. Follows user permissions and RLS. Improves automatically.
**Cons:** No orchestration, no tools, no actions. Answer quality is entirely a function of your model's AI-readiness. No programmatic access.

**Accuracy levers:** semantic model AI instructions, verified answers, Copilot tooling metadata, descriptions, synonyms, hiding unused columns.

---

### Option 2 — Fabric Data Agent `[the default choice]`

**What it is:** A first-class Fabric item that wraps NL→query generation across multiple sources. You point it at data, give it instructions and example queries, publish it, and consume it from many surfaces.

**Architecture (per Microsoft Learn):**
1. Reads the **schema using the signed-in user's credentials** — so it can only see what the user can see.
2. Combines: user question + schema/metadata + your **agent instructions**, **data source instructions**, and **example queries**.
3. Rephrases the question, selects a data source, and invokes the matching tool:
   - **NL2SQL** — Lakehouse, Warehouse, mirrored databases, Fabric SQL DB
   - **NL2DAX** — Power BI semantic models
   - **NL2KQL** — Eventhouse / KQL databases (supports KQL UDFs, time-series patterns, live + historical)
   - **Microsoft Graph** — organisational data
4. Validates the query (formatting, security, Responsible AI policy), executes it, formats a conversational answer.

**Key facts**
- Up to **5 data sources** per agent, any combination.
- **Read-only.** It will not mutate your data.
- **Preview runtime toggle:** an opt-in setting that gives you the next-generation NL2SQL engine early — better use of example queries, clarifying questions on ambiguity, data exploration when a question falls outside your examples, smarter filter mapping, and structured run-step diagnostics. Enable it in a dev workspace first; it changes core behaviour.
- Requires tenant settings: Fabric data agent enabled; cross-geo AI processing/storage enabled; "Power BI semantic models via XMLA endpoints" enabled.
- Permissions: Read on a semantic model is enough to add it as a source (Write not required).

**Consumption surfaces (the reason this is the hub)**
- Fabric portal chat (built-in test/use experience)
- Copilot Studio as a **connected agent** → Option 3
- Microsoft Foundry via Fabric IQ tool → Option 7
- **MCP endpoint** for your own client → Option 4
- Microsoft 365 Copilot / Teams → Option 10
- Fabric IQ ontology grounding (data agent answers over ontology definitions rather than raw tables)

**Pros**
- Multi-source routing you'd otherwise build yourself.
- Entra identity flows through; Fabric permissions, RLS/OLS, and Purview DLP on Warehouse are enforced.
- Instructions + example queries are the single highest-leverage accuracy tool available — few-shot examples steer query *patterns*, not just vocabulary. Practitioners consistently call this the differentiator vs. a generic RAG agent.
- Reusable across every channel — build once, consume everywhere.
- Diagnostics: you can inspect run steps, applied examples, and generated queries.

**Cons and gotchas**
- **Semantic model sources are the weakest link.** Historically, data source instructions and example queries were **not supported for semantic model sources** (only for SQL-based sources) — verify current state in your tenant before designing around it. NL2DAX is also intrinsically harder than NL2SQL because measure semantics and filter context are invisible in the schema.
- Reported inconsistency where the DAX shown in the diagnostics pane isn't the DAX that produced the answer. Don't treat the displayed query as a reliable audit record without validating.
- 5-source cap forces you into a fleet of agents for a broad estate, which then needs its own routing layer (Copilot Studio or your own orchestrator).
- Latency: multi-step reasoning + query execution. Not sub-second.
- Non-English performance varies; test in your users' actual language.
- No dedicated capacity isolation — it shares workspace CUs. See §5.3.

**Accuracy playbook (in order of impact)**
1. Curate a **gold-layer** source. Do not point an agent at bronze/silver.
2. Write **example queries** covering your top 20–30 real questions, in the patterns you want reused.
3. Write **data source instructions** stating grain, filter conventions, date semantics, and which measures are authoritative.
4. Write **agent instructions** for scope, refusal behaviour, and disambiguation.
5. Fix the model: descriptions, synonyms, hidden technical columns, no ambiguous duplicate names.
6. Build an **evaluation set** and re-run it after every change. This is not optional at enterprise scale.

---

### Option 3 — Fabric Data Agent inside Copilot Studio `[PREVIEW]`

**What it is:** Add a published Fabric Data Agent to a Copilot Studio agent as a **connected agent**. The Copilot Studio agent handles conversation, other knowledge sources, tools, and actions; it delegates data questions to the Fabric agent (agent-to-agent, over MCP under the hood).

**When to use it**
- Your users are in **Teams** and you want a single assistant that mixes data answers with SharePoint docs, ticket lookups, approvals, and Power Automate actions.
- You need **multiple** Fabric Data Agents behind one front door (routing by description).
- You want low-code governance and the Power Platform ALM story (solutions, environments, DLP).

**Prerequisites**
- Fabric Data Agent **published** with a rich, detailed description — the orchestrator routes on description text.
- Same tenant for both; same signed-in account with at least Read on the Data Agent.
- Microsoft 365 Copilot licence, plus a user licence for each maker.

**Pros:** Fastest path to a governed Teams chatbot. Multi-agent orchestration. Actions and side-effects, which pure data agents can't do. Descriptions are your routing config — no code.

**Cons and gotchas**
- **Compliance boundary:** responses returned by Fabric Data Agents *may be sent outside Fabric's compliance boundary or geographic region* and processed/stored under Copilot Studio's terms. This is the single most important item to clear with your security and data-residency reviewers before you build. Many regulated engagements stop here and go to Option 4 instead.
- Routing is fragile when tool/agent descriptions overlap. Write descriptions defensively and disambiguate explicitly.
- **Stale answers from cached tool results** is a real failure mode in multi-turn sessions. Design prompts to force a fresh call for time-sensitive questions.
- Export/rendering is limited — no native Excel export; tab-separated text in a code block is the usual workaround. Tables render as markdown, so wide result sets look bad.
- Licensing cost stacks: Fabric capacity + Copilot Studio/M365 Copilot.
- Debuggability is thinner than a code-first agent. The test pane helps but you can't step through.

**Alternative wiring inside Copilot Studio:** instead of the connected-agent route you can add the Fabric Data Agent MCP endpoint, or the Remote Power BI MCP server, as an **MCP tool**; or build a **custom connector** over Fabric/Power BI REST APIs. MCP tool gives you finer control over when it fires; custom connector over `Execute Queries` gives you full control but puts query generation back on you.

---

### Option 4 — Fabric Data Agent MCP endpoint `[PREVIEW]`

**What it is:** The Data Agent exposed as an MCP server you call from any MCP-capable client — your own Node/Python app, Foundry, VS Code, Claude, LangGraph, whatever.

```
https://{host}/v1/mcp/workspaces/{workspaceId}/dataagents/{dataAgentId}/agent
```
`{host}` is normally `api.fabric.microsoft.com` (workspace-specific host if the workspace uses private link).

**Auth:** BYO Entra app with `DataAgent.Execute.All` delegated permission (admin consent required), or managed OAuth. **Delegated / on-behalf-of only — app-only auth is not supported.** All requests run as the signed-in user, so Fabric permissions and RLS are enforced automatically.

**Notable:** among Fabric IQ item types, the data agent endpoint is the **only one that supports long-running operations via background mode** — set `background: true` and poll. Ontology and semantic-model endpoints are synchronous and bound by the standard tool-call timeout.

**When to use it**
- You want to keep your own front end (Node/React, your existing session store) but stop maintaining query generation.
- You need to stay inside the Fabric compliance boundary and can't accept Option 3's cross-boundary caveat.
- You're composing the Data Agent with other tools in a code-first agent.

**Pros:** Reuses all your Data Agent tuning. Standard protocol — one integration, many clients. Identity and governance handled. Background mode for slow analytical questions.

**Cons:** Preview — tool names and schemas may change. You own the chat UX, streaming, and error handling. Requires an Entra app registration with admin consent, which in most enterprises is a multi-week ticket. Items must be **published** or the endpoint 404s.

---

### Option 5 — Remote Power BI MCP server `[PREVIEW]`

**What it is:** A Microsoft-hosted MCP endpoint that lets any AI agent chat with **Power BI semantic models**. It generates and executes DAX, using the same Copilot query-generation engine as Copilot for Power BI.

**Tools exposed (approximate — verify current names)**
- Execute a DAX query against a semantic model and return results.
- Retrieve semantic model metadata — tables, columns, measures, relationships, plus any AI-optimised metadata (AI instructions, verified answers, Copilot tooling metadata) the model author configured.
- Retrieve a **report** schema — workspace, semantic model, pages, visuals, filters.
- Copilot-powered DAX generation.

**Design choice that matters:** you can **disable the Copilot DAX-generation tool** and let your own client LLM write the DAX, using only the metadata + execute tools. That means:
- Copilot tool **on** → Microsoft's DAX engine, consumes Copilot/Fabric capacity, less control.
- Copilot tool **off** → your LLM writes DAX, you pay your own model costs, you control the prompt entirely, and you can inject your own golden-rule DAX patterns and metadata index.

This second mode is often the sweet spot for teams who already have a curated metadata index and DAX prompt library: keep your prompt engineering, drop your execution plumbing.

**Prerequisites**
- Tenant setting: *"Users can use the Power BI Model Context Protocol server endpoint (preview)"*.
- **Every tool call needs a semantic model ID.** Ship a friendly-name → GUID catalogue (JSON file, env var, or a lookup tool) or your users will be pasting GUIDs. If you need to resolve models by name across workspaces, the Fabric MCP Server's OneLake catalog search (Option 12) is a useful companion.

**Pros**
- **Any LLM, any MCP client** — not restricted to Microsoft models. This is the most model-agnostic option.
- Directly benefits from semantic model AI prep (AI instructions, verified answers) without a Data Agent in between.
- Respects Power BI permissions and security when using user identity.
- Lower-ceremony than a Data Agent if semantic models are your only source.
- Report-schema tool is genuinely useful for "explain this dashboard" scenarios.

**Cons and gotchas**
- **RLS is NOT enforced under service principal auth.** An SP sees everything it's authorised for. If you use SP auth, you must enforce row filtering yourself, or use delegated auth. This is the most dangerous footgun in the whole landscape — a per-user chatbot on SP auth will leak data across users.
- **Large schemas** (hundreds of tables, thousands of columns) produce huge metadata payloads that blow context windows and cost. Curate narrow models per agent.
- Semantic-model-only. No lakehouse tables, no KQL, no cross-source joins.
- Not a REST API — you must speak MCP. No plain HTTP calls.
- Data leaves for your MCP client and onward to your LLM provider. Microsoft explicitly recommends a security review; check your provider's retention terms before pointing it at sensitive models.
- Query performance is a function of your model design. A badly-modelled 50M-row import model will be slow regardless of how good the DAX is.
- Preview — schemas may change.

**Distinguish from the Power BI *Modeling* MCP server** (`microsoft/powerbi-modeling-mcp`), which is a *local* server for **building and modifying** semantic models with natural language — bulk measure creation, DAX validation, model documentation, working against Desktop / Fabric workspaces / PBIP. That's a developer productivity tool, not an end-user Q&A path. See Option 12.

---

### Option 6 — Fabric IQ Ontology and NL2Ontology

**What it is:** Fabric IQ is Fabric's semantic intelligence layer. Its **ontology** defines enterprise vocabulary — entity types (Customer, Order, Shipment, Breach), their properties, relationships, rules, and actions — bound to OneLake sources (lakehouses, eventhouses, Power BI semantic models). **NL2Ontology** turns a natural-language question into a structured ontology query, so agents ask in business terms rather than table names.

Fabric IQ is **GA**; **ontologies were expected GA "in the coming months"** as of Build 2026. Graph in Fabric is GA. Operations agents are GA.

**Three layers of Fabric IQ context:**
1. **Unified data** — OneLake
2. **Business intelligence** — Power BI semantic models (measures, hierarchies, governed metrics)
3. **Operational intelligence** — ontologies (entities, relationships, rules, actions, plus live Real-Time Intelligence signals)

**Crucial:** ontologies can be **generated from existing Power BI semantic models**, so you bootstrap from logic already in production instead of starting from scratch.

**MCP endpoints**
```
Ontology:              https://{host}/v1/mcp/dataPlane/workspaces/{wsId}/items/{itemId}/ontologyEndpoint
Power BI sem. model:   https://{host}/v1/mcp/fabricaihub/integrations/m365
Data agent:            https://{host}/v1/mcp/workspaces/{wsId}/dataagents/{agentId}/agent
```
Ontology is **BYO Entra app only** (Power BI delegated `Item.Execute.All` + `Item.Read.All`, admin consent). Data agent and semantic model endpoints also support managed OAuth.

**When to use it**
- Questions span domains and need **multi-hop traversal** — "which customers are affected by the delayed shipments from supplier X, and what's their contract exposure?"
- You need one shared vocabulary across BI, agents, and operational workflows so "Revenue" means the same thing everywhere.
- You want to combine analytics with **live operational signals** and governed **actions** (operations agents monitoring and acting).
- You're standardising a whole agent estate and want a single grounding layer (it plugs into Foundry as a knowledge source, Agent 365 as a first-party MCP tool, and M365 Copilot).

**Pros**
- Highest semantic fidelity available. Agents reason over entities and relationships, not tables — answers reference business concepts.
- Genuine reuse: define Customer once, use everywhere.
- Graph engine enables reasoning patterns SQL/DAX handle badly.
- Stays within the Fabric trust boundary; region-resident processing.
- Broadening ecosystem access via public MCP endpoints.

**Cons and gotchas**
- **Ontology quality determines agent quality, ruthlessly.** If your semantic models have undocumented measures, ambiguous column names, and three teams disagreeing on definitions, the ontology inherits every bit of that. This is a data-governance project wearing an AI hat. Budget accordingly.
- Highest effort of any option here. Modelling, bindings, publishing, rules.
- Preview surface area; ontology GA still pending.
- **No VNet support** for the Foundry integration — your Foundry project must not use a VNet-restricted endpoint.
- **No app-only auth**, anywhere in Fabric IQ. Every call is on behalf of a signed-in user. Unattended/batch scenarios need rethinking.
- Ontology and semantic-model endpoints are **synchronous** — no background mode, so they're bound by tool-call timeouts.
- Items must be **published** by a Fabric admin or requests fail.
- Cross-region: if your Foundry project is in a different region from your Fabric workspace, results are returned cross-region. Check residency requirements.

---

### Option 7 — Microsoft Foundry agent with the Fabric IQ tool `[PREVIEW]`

**What it is:** Register Fabric IQ as a server-side tool (`fabric_iq_preview`) on a Foundry agent. The agent delegates natural-language data tasks to Fabric IQ, which routes to ontology / data agent / semantic model and returns a synthesised answer.

```python
tools=[{
  "type": "fabric_iq_preview",
  "project_connection_id": fabriciq_conn.name,
  "server_label": "fabriciq-ontology",
  "server_url": FABRICIQ_SERVER_URL,
}]
```

**Setup summary**
- Azure RBAC: **Foundry User** on the project for developer identity, agent runtime identity, and any user identity in OAuth flows; **Foundry Project Manager** to create the connection.
- Entra app with the delegated scopes above; add Foundry's OAuth redirect URI to the app registration after creating the connection.
- Fabric licence required for the agent's callers too.

**Model choice matters.** Microsoft explicitly recommends latest-generation models (`gpt-5.4`, `opus 4.7` class) for **Power BI semantic model** queries, because measure and hierarchy reasoning benefits disproportionately from stronger reasoning. If semantic-model answers are poor, upgrade the model before you rewrite prompts.

**When to use it**
- You need a pro-code agent combining Fabric data with other Foundry tools (search, code interpreter, custom functions, other MCP servers).
- You have Foundry governance (content filters, evaluations, tracing, Control Plane observability) as a standard.
- You want agents callable from multiple apps via the Responses API.

**Pros:** Full pro-code control with managed grounding. Multi-tool composition. Foundry evaluation and observability tooling. Streaming.
**Cons:** Most moving parts of any managed option (RBAC + Entra app + connection + redirect URI + publishing). Preview. No VNet with Fabric IQ. Two capacity/billing systems to watch. If the agent never calls the tool, you need explicit system-prompt guidance ("Use the Fabric IQ tool for any question about business data, entities, metrics, or organisational knowledge").

**Common failure modes:** 404 → wrong GUIDs or unpublished item. 401 → admin consent missing or app misconfigured. `CONSENT_REQUIRED` at runtime → user hasn't completed the OAuth flow; open the consent URL from the error. Empty ontology results → incomplete entity/property/binding configuration.

---

### Option 8 — Fabric API for GraphQL (+ GraphQL MCP server)

**What it is:** Fabric's API for GraphQL exposes Lakehouses, Warehouses, and Fabric databases as a typed, self-documenting GraphQL endpoint. Microsoft publishes a **local MCP server sample** that introspects that schema, so an agent discovers all types and operations automatically — no per-field tool definitions needed.

**When to use it**
- You want **predictable, typed, low-token** access. GraphQL returns exactly the requested fields in one round trip — far cheaper in context than dumping a wide SQL schema.
- You're serving an **application**, not an analyst: a defined set of entities and query shapes, high call volume, tight latency budget.
- You want a hard contract between agent and data. The schema *is* the guardrail — the agent literally cannot ask for a field you didn't expose.
- Non-Microsoft agents need clean access without learning Fabric APIs or auth.

**Architecture pattern seen in the field:**
`OneLake (unified data) → GraphQL (typed API) → MCP + API Management (controlled agent access) → Purview (audit & governance)`
APIM in the middle gives you rate limiting, per-consumer keys, and a place to log every agent call.

**Pros**
- Schema introspection means one MCP server covers your whole exposed surface.
- Strong governance by construction: you choose exactly what's exposed.
- Predictable performance and cost. Excellent for embedded/app scenarios.
- Works well with modest models — the schema is small and self-describing.

**Cons**
- **Not analytics-shaped.** GraphQL is poor at ad-hoc aggregation, window functions, and time intelligence. Don't use it to replace DAX measures.
- You must **design and maintain** the GraphQL layer — it's a build, not a toggle.
- Microsoft's MCP sample is explicitly **development-purpose**; production means hosting and hardening your own (auth, secrets, logging, rate limits, network).
- The agent's LLM writes the GraphQL, so query quality is your prompt's problem again.
- Community/third-party Fabric MCP servers exist but several include destructive tools (delete item, delete lakehouse file, arbitrary Spark execution via Livy) and are explicitly dev-only. Never point one at production.

---

### Option 9 — Custom NL2SQL / NL2DAX stack (n8n, Semantic Kernel, LangGraph, your own service)

**What it is:** You own query generation. Typical shape: metadata/schema index (vector or curated JSON) → retrieval of relevant tables/measures + few-shot examples → LLM generates SQL/DAX → validation → execute via `Execute Queries` REST API / SQL analytics endpoint / XMLA → format → answer. Plus semantic caching, session store, follow-up suggestions.

**Execution substrates**
| Substrate | Target | Notes |
|---|---|---|
| **Execute Queries REST API** | Semantic model, DAX | JSON results. 120 queries/min/user global; Pro & PPU 40/min/user. DAX and INFO functions only — no MDX, no DMV. `impersonatedUserName` available to workspace admins; `roles` only for role members. **Service principals can't be role members** and aren't supported for models with RLS or SSO-enabled sources. |
| **Execute DAX Queries REST API** `[PREVIEW]` | Semantic model, DAX | Apache Arrow IPC — columnar binary, native type fidelity, much better for large rowsets. Premium/Fabric capacity only. Caller must handle Arrow streams. Easiest to trial from a Fabric notebook (no app registration needed). |
| **XMLA endpoint** | Semantic model | Full TOM/AS surface. Premium/Fabric capacity. Good for metadata extraction and modelling automation. |
| **SQL analytics endpoint / Warehouse (TDS)** | Lakehouse, Warehouse | Plain T-SQL, ODBC/JDBC. RLS/OLS/DLP enforced at the engine. The most familiar and most controllable path. |
| **Eventhouse / KQL** | Real-time, time-series | KQL, UDFs, time-series operators. |
| **Fabric GraphQL** | Lakehouse, Warehouse, SQL DB | See Option 8. |

**n8n specifically**
- No first-party Microsoft Fabric node. You use the **HTTP Request** node against Fabric/Power BI REST APIs, or community nodes (`n8n-nodes-powerbi`, `n8n-nodes-microsoftpowerbi`) which wrap the Power BI REST surface and can be exposed **as tools to n8n AI Agent nodes**.
- Community nodes are third-party. Pin versions, review the code, and be aware that DAX-query and programmatic-refresh operations need Premium/Fabric capacity.
- Auth: register an Entra app; OAuth2 (delegated, recommended for per-user contexts) or client credentials (SP). Redirect URI `https://{your-n8n}/rest/oauth2-credential/callback`.
- **Where n8n genuinely wins:** event-driven and scheduled data conversations (a Graph mail listener that ingests context, a nightly digest, an alert that enriches itself), fan-out to non-Microsoft channels (WhatsApp, Slack, SMS, webhooks), and gluing Fabric answers to systems with no Microsoft connector.
- **Where it loses:** it is not a conversational front end. Session state, streaming, retries mid-conversation, and multi-turn context are awkward. Debugging a long agent chain in the canvas is painful at scale. It's an *orchestrator*, so treat it as box 2, and let Fabric own box 3 via an MCP or Data Agent call rather than hand-rolling NL2DAX inside it.

**When a custom stack is still the right answer**
- Non-Microsoft channel with strict UX requirements the platform can't render (rich tables, charts, Excel export, embedded visuals).
- Cost control at high volume: semantic caching, parameterised query templates, and small models on classification steps can cut per-question cost by an order of magnitude vs. token-metered platform features.
- You need deterministic query paths for the top N questions (parameterised templates, not generated SQL) with LLM generation only as fallback.
- You need to blend Fabric with sources Fabric can't reach.
- You need query logs, prompt versions, and eval harnesses under your own control for audit.

**When to retire it**
- Platform accuracy has caught up on your evaluation set. Re-test quarterly; the June 2026 NL2SQL engine changed this calculus materially.
- Your maintenance burden is dominated by schema drift and prompt regressions — exactly what Data Agent instructions + example queries exist to absorb.
- A common landing spot: **keep** your session/state layer and front end, **delegate** query generation to Fabric (Data Agent MCP or Remote PBI MCP). You lose almost no control and shed most of the maintenance.

**Pros:** Total control over prompts, caching, cost, UX, model choice, logging. No preview-churn dependency.
**Cons:** You own accuracy forever. You own RLS enforcement — if you're on SP auth you *must* implement row filtering yourself, and getting this wrong is a data breach. Schema drift breaks you silently. Every platform improvement is one you have to re-implement.

---

### Option 10 — Microsoft 365 Copilot, Copilot Chat, and Cowork

**What it is:** Fabric IQ extending into M365 Copilot surfaces, starting with **Power BI reports and semantic models**, so agents can access governed Fabric data where work already happens — detect metric changes, generate updates, trigger follow-ups, schedule next steps. Available to Frontier customers with an M365 Copilot licence at time of writing.

**Pros:** Zero new UI. Highest possible adoption — it's where users already are. Insight-to-action, not just insight.
**Cons:** M365 Copilot licensing. Limited control over presentation and orchestration. Availability gated by programme/rollout. Least suitable when you need bespoke UX or external users.

---

### Option 11 — GitHub Copilot CLI + Agent Skills for Fabric

**What it is:** `microsoft/skills-for-fabric` (open source) makes Fabric IQ tools and data-insight skills available in GitHub Copilot CLI, so you can query Power BI reports and semantic models from the terminal, grounded in Fabric IQ semantic context. Agent Skills also extend to Power BI report creation from natural language or even a screenshot of a desired layout.

**Pros:** Excellent for developers, analysts, and engineers already in a terminal. Zero UI build. Open source, so you can read exactly what it does and extend it.
**Cons:** Developer audience only. Not a business-user surface. Recent and fast-moving.

---

### Option 12 — Dev-time MCP servers (build Fabric, not query it)

These are frequently confused with end-user Q&A options. They are not. They accelerate the *work of building* the artifacts that the Q&A options then query.

**Fabric MCP Server (local)** — `npx -y @microsoft/fabric-mcp@latest server start --mode all`, or the VS Code extension (auto-registers). Also a first-party repo under `microsoft/mcp`. Tool categories:
- **API knowledge:** list Fabric workload types with public API specs, fetch OpenAPI specs per workload and for core platform APIs, item JSON schemas, best-practice docs, example request/response payloads.
- **Platform operations:** list workspaces, list workspace items with metadata, list items via the DFS endpoint, create items (Lakehouses, Notebooks…), pipelines (list/create/get/run), Dataflow Gen2 (list/create, execute M queries).
- **OneLake catalog:** **`search_catalog`** — search items across workspaces by name, description, or workspace name, optionally filtered by item type.

`search_catalog` deserves a callout: it resolves items **across workspaces without needing a workspace ID as input**. That solves the "user says the model name, tool needs a GUID" problem in Option 5. Pattern: `search_catalog` → resolve friendly name to semantic model GUID → pass GUID to the Remote Power BI MCP server.

**Power BI Modeling MCP Server (local)** — `microsoft/powerbi-modeling-mcp`. Build, modify, and manage semantic models in natural language across Power BI Desktop, Fabric workspaces, and PBIP files. Bulk measure operations, DAX validation, model documentation generation (including Mermaid relationship diagrams and measure business-logic docs), RLS filter documentation, Power Query source analysis. Supports the MCP **elicitation** protocol — asks for approval before the first modification and the first query (`--skipconfirmation` to bypass, which you should not do casually). June 2026+ Desktop Bridge can hot-reload the open report and take page screenshots.

**Why these matter to an NL-query project:** the fastest way to raise Data Agent or Copilot accuracy is to make the semantic model AI-ready — descriptions everywhere, synonyms, hidden technical columns, no ambiguous names, documented measures. The Modeling MCP turns that from weeks of clicking into an afternoon of prompting. Use it as **step zero** of any NL project.

**Warning on third-party Fabric MCP servers:** several popular community servers (PyPI/GitHub) are explicitly labelled dev-only and expose destructive tools — `delete_item`, `delete_lakehouse_file`, `delete_activity_from_pipeline` — and arbitrary code execution via Livy Spark sessions. Do not connect these to production workspaces, and review every AI-generated tool call.

---

## 4. Coverage matrix — which option reaches which data

| Data source | Copilot in Fabric | Data Agent | Remote PBI MCP | Fabric IQ Ontology | GraphQL | Custom stack |
|---|---|---|---|---|---|---|
| Lakehouse (SQL endpoint) | ✅ | ✅ NL2SQL | ❌ | ✅ (via binding) | ✅ | ✅ |
| Warehouse | ✅ | ✅ NL2SQL | ❌ | ✅ (via binding) | ✅ | ✅ |
| Power BI semantic model | ✅ | ✅ NL2DAX | ✅ | ✅ | ❌ | ✅ |
| KQL DB / Eventhouse | ✅ | ✅ NL2KQL (+UDFs) | ❌ | ✅ (live signals) | ❌ | ✅ |
| Mirrored databases | ✅ | ✅ NL2SQL | ❌ | ➖ | ✅ | ✅ |
| Fabric SQL DB | ✅ | ✅ NL2SQL | ❌ | ➖ | ✅ | ✅ |
| Microsoft Graph (org data) | ➖ | ✅ | ❌ | ➖ | ❌ | ✅ |
| Ontology entities / graph | ❌ | ✅ (ontology-grounded) | ❌ | ✅ NL2Ontology | ❌ | ❌ |
| Power BI report structure | ➖ | ❌ | ✅ | ➖ | ❌ | ✅ (XMLA/REST) |
| Cross-source in one question | ❌ | ✅ (up to 5 sources) | ❌ | ✅ | ➖ | ✅ |

✅ supported · ➖ partial/indirect · ❌ not supported

---

## 5. Cross-cutting concerns (these decide the architecture more often than features do)

### 5.1 Identity, RLS, and the single biggest risk

| Path | Identity | RLS/OLS enforced? |
|---|---|---|
| Copilot in Fabric/Power BI | Signed-in user | ✅ |
| Fabric Data Agent (all surfaces) | Signed-in user, Entra OBO | ✅ — schema is read with user credentials |
| Fabric IQ (ontology / data agent / semantic model) | Signed-in user, OBO **only**; app-only unsupported | ✅ |
| Remote PBI MCP — **user identity** | Signed-in user | ✅ |
| Remote PBI MCP — **service principal** | App | ❌ **NOT enforced** |
| Execute Queries REST — SP | App | ❌ SPs can't be role members; unsupported for RLS models |
| Execute Queries REST — delegated / `impersonatedUserName` | User | ✅ (admin-only for impersonation) |
| Custom stack on SP | App | ❌ **your problem** |

**Rule:** if your chatbot serves more than one user and different users must see different rows, use delegated/OBO auth end to end, or implement and test row filtering yourself. A service-principal chatbot over an RLS model is a cross-tenant data leak waiting for a Monday morning. Test it explicitly with two users in different roles as a release gate.

Note also: Direct Lake semantic models fall back to DirectQuery when RLS is applied to the underlying warehouse. Import models ignore warehouse RLS entirely — you must define RLS in the model. Get this straight before you assume "Fabric handles it".

### 5.2 Compliance and data boundary

| Path | Where data goes |
|---|---|
| Fabric Data Agent (in Fabric) | Fabric compliance boundary, workspace region |
| Fabric IQ (incl. Foundry tool) | Fabric trust boundary; region-resident processing. Cross-region *results* if Foundry is in a different region |
| **Copilot Studio connected agent** | ⚠️ Responses **may leave** Fabric's compliance boundary/region, processed under Copilot Studio terms |
| Remote PBI MCP | Metadata, schemas, and results go to your MCP client **and onward to your LLM provider** |
| Custom stack | Wherever you send it — entirely your liability |
| Fabric Data Agent tenant prerequisite | Requires cross-geo AI processing/storage settings enabled |

Purview DLP policies on Fabric Data Warehouse are GA and can detect and restrict access to sensitive data in warehouse assets the agent queries — worth enabling regardless of pattern.

### 5.3 Cost model

**Fabric Data Agent / Copilot in Fabric** — token-metered against Fabric CUs:
- Input: 100 CU-seconds per 1,000 tokens. Output: 400 CU-seconds per 1,000 tokens.
- Worked example: 2,000 in + 500 out = (2,000 × 100 + 500 × 400) / 1,000 = **400 CU-seconds = 6.67 CU-minutes** per request.
- Classified as a **background job**, so it's smoothed over 24 hours — a ~6.67 CU-minute job consumes only about one CU-minute of each hour of capacity. This is why Data Agents are more affordable than the raw number suggests.
- Reported in the Capacity Metrics app as **AI Query**, under item kind **LlmPlugin**.
- **Query execution is billed separately** to the engine that runs it (e.g. Warehouse SQL Query operations).
- Prompt caching reduces input-token cost when requests share a prefix — system instructions, schema context, conversation history. **Design your prompt so the stable parts come first** and you get this for free.
- Your question is often a small fraction of total input tokens. Agent instructions, data source instructions, example queries, and conversation history all bill. Long instruction sets are not free — measure them.

**No capacity isolation.** There's currently no way to reserve capacity for Data Agent only; CUs are shared across the workspace. Mitigations: put agent-related items in a **separate workspace on a separate capacity**; enable **autoscale** (costs more, but avoids hard stops during bursts); configure **surge protection** in the admin portal to reject background jobs past a threshold and protect interactive workloads.

**Other cost lines:** Copilot Studio / M365 Copilot licences (per user), Foundry model inference, your own LLM provider spend if you disable Copilot DAX generation or run a custom stack, plus infra for anything you host.

**Cost-optimisation levers:** semantic caching of question→query and question→answer; parameterised templates for the top-N questions so no LLM call is needed at all; small/cheap models for classification and routing, large models only for generation; trim schema context aggressively; keep prompt prefixes stable for cache hits.

### 5.4 Accuracy engineering — the levers that actually move the needle

Ranked by observed impact:

1. **Curate the data.** A gold-layer star schema with clean names beats any prompt. Never point NL tooling at bronze.
2. **Example queries / few-shot.** The strongest single lever for Data Agents. Cover your real top questions in the query patterns you want reused.
3. **Model metadata.** Descriptions on every table/column/measure, synonyms, hide technical columns, eliminate duplicate ambiguous names. Use the PBI Modeling MCP to do this at scale.
4. **AI instructions and verified answers** on semantic models — these flow through to both Copilot and the Remote PBI MCP.
5. **Narrow scope per agent.** One domain, one agent. Wide schemas degrade accuracy *and* cost more.
6. **Model choice.** For semantic model / measure reasoning, latest-generation reasoning models materially outperform older ones. Try this before rewriting prompts.
7. **Disambiguation behaviour.** The newer NL2SQL engine asks clarifying questions on ambiguous intent — allow it rather than forcing a guess.
8. **Evaluation harness.** A fixed question set with expected answers, re-run on every change. Without this you're guessing, and you cannot detect regressions from platform-side updates.
9. **Follow-up suggestion quality** is a distinct problem from answer quality. It usually breaks on field-name mismatches, truncated column context, missing model binding, and unsubstituted prompt tokens — audit those four before touching the prompt.

### 5.5 Observability

- **Fabric Data Agent:** run steps, applied examples, generated queries, structured diagnostics (much improved in the preview runtime). Caveat: the displayed DAX has been reported as not always the query that produced the answer — validate before treating it as an audit trail.
- **Capacity Metrics app:** AI Query operations, LlmPlugin item kind, throttling and smoothing behaviour.
- **Workspace monitoring / Eventhouse:** `SemanticModelLogs` gives you DAX query errors, executing user, application context (dataset/report/visual IDs), durations. Pair with an **operations agent** to alert on error spikes or slow queries. This is the closest thing to production APM for a semantic-model chatbot.
- **Foundry:** tracing, evaluations, Control Plane observability.
- **Agent 365** (GA May 2026): enterprise control plane for observing, governing, and securing agents, with Defender/Entra/Intune/Purview protections. Fabric IQ integrates as a first-party MCP tool.
- **Custom stack:** whatever you build. Log the question, retrieved context, generated query, execution time, row count, and user feedback — all five, or you can't debug it later.

### 5.6 Known limitations to design around

- Data Agent: max **5 data sources**; read-only; semantic-model sources historically lacked data source instructions and example queries (verify current state).
- Remote PBI MCP: semantic model ID required on **every** call; RLS unenforced under SP; large schemas overflow context.
- Execute Queries API: 120 req/min/user global, 40 for Pro/PPU; DAX and INFO functions only; no MDX/DMV.
- Fabric IQ: no VNet (Foundry integration); no app-only auth; ontology/semantic-model endpoints synchronous only; items must be published.
- Copilot Studio: possible data egress from Fabric's compliance boundary; no native Excel export; markdown table rendering.
- GraphQL MCP sample and most community Fabric MCP servers: **development use only**.

---

## 6. Decision guide

### 6.1 Fast path

```
Do users need answers from more than one Fabric source in one conversation?
├─ YES → Fabric Data Agent (Option 2). Choose the surface next.
└─ NO → Is it a Power BI semantic model only?
    ├─ YES → Do you want to keep control of the DAX prompt?
    │   ├─ YES → Remote PBI MCP with Copilot DAX gen DISABLED (Option 5)
    │   └─ NO  → Remote PBI MCP with Copilot DAX gen ON, or Data Agent (Option 2/5)
    └─ NO → Is it a fixed set of app-shaped entity queries at high volume?
        ├─ YES → Fabric GraphQL + MCP (Option 8)
        └─ NO  → Fabric Data Agent (Option 2)
```

### 6.2 Then choose the surface

```
Where do users live?
├─ In Fabric / Power BI already        → Copilot (Option 1) or Data Agent in-portal
├─ Microsoft Teams                     → Copilot Studio connected agent (Option 3)
│                                        ⚠️ clear the compliance-boundary caveat first
├─ Microsoft 365 Copilot / Cowork      → Option 10
├─ Your own web app                    → Data Agent MCP endpoint (Option 4)
│                                        or Foundry agent (Option 7)
├─ Non-Microsoft channel (WhatsApp,
│  Slack, webhook, scheduled digest)   → n8n / custom orchestrator calling
│                                        an MCP endpoint (Option 9 for box 1–2,
│                                        Fabric for box 3)
└─ Terminal / IDE                      → Agent Skills + Copilot CLI (Option 11)
```

### 6.3 By constraint

| Constraint | Go here |
|---|---|
| "Data must not leave the Fabric compliance boundary" | Data Agent in-Fabric, or Data Agent MCP endpoint (Option 4). **Avoid** Copilot Studio connected agent. |
| "Different users must see different rows" | Delegated/OBO end to end. Data Agent, Fabric IQ, or Remote PBI MCP with **user** identity. Never SP. |
| "We need it in Teams next month" | Copilot Studio connected agent (Option 3). |
| "We can't get an Entra app registration approved" | Copilot Studio connected agent, or managed OAuth where available. Avoid ontology (BYO app only). |
| "We must use a non-Microsoft LLM" | Remote PBI MCP (Option 5) or custom stack (Option 9). |
| "Unattended / batch / scheduled" | ⚠️ Fabric IQ blocks app-only auth. Use SQL endpoint / Execute Queries with SP (no RLS), or run under a service account with delegated flow. |
| "High volume, tight latency, tight budget" | GraphQL (Option 8) or custom stack with caching and templates (Option 9). |
| "One business vocabulary across the whole agent estate" | Fabric IQ ontology (Option 6). |
| "No budget, need it this week" | Copilot in Power BI (Option 1) + semantic model AI prep. |
| "Answers must be auditable and reproducible" | Custom stack with parameterised templates (Option 9), or GraphQL. Generated-query paths are inherently non-deterministic. |

---

## 7. Change log for this document

| Date | Change |
|---|---|
| 2026-07-30 | v1.0 — initial version. Reflects Fabric IQ GA, operations agents GA, graph GA, preview Data Agent runtime with new NL2SQL engine, Agent Skills for Fabric, Build 2026 announcements. |

**Review cadence: quarterly.** Re-verify preview items, endpoint patterns, consumption rates, and the RLS/service-principal behaviour of the Remote Power BI MCP server at each review.
