# VenAI Ideal Target State and Implementation Proposal

**Architecture and engineering proposal | Version 1.0 | December 7, 2026**

> **Status: Proposed design, not a depiction of the deployed platform.** This is a standalone decision and implementation reference, extracted and adapted from *VenAI Technical Reference v1.0*. It synthesizes the existing VenAI inventory provided in the conversation with research on Strands SDK/Harness, Google ADK, Agno, Omnara, OpenHands, AWS controls, and the S3-like managed-resource model. Internal code facts are based on the earlier Copilot repository analysis and have **not** been independently inspected here. API signatures and resource YAML below are illustrative.

## Purpose and intended outcomes

**Mission:** Let product and business teams create, validate, publish, invoke, share and operate their own agents and AI workflows through stable VenAI interfaces, without asking VenAI engineers to edit the central application repository for every new use case. VenAI retains the mandatory management and enforcement functions.

**A successful first implementation demonstrates:**

- **Self-service:** A newly authorized team can create and use a governed agent from an approved template, with no central backend code change.
- **Consistency:** UI, REST, Python SDK, CLI and declarative configuration act on the same server-validated resource definitions and run semantics.
- **Enforcement:** Model, tool, tenant, data-scope, guardrail, approval, budget and evaluation policy cannot be bypassed by choosing a different interface or execution path.
- **Reliability:** Runs expose version-pinned configuration, cancellation, progress/events, bounded retries and explicit handling of uncertain external side effects.
- **Operations:** Every run can be correlated to its author, resource version, effective policy, trace, cost and evaluation evidence, with the appropriate retention in each store.
- **Evolution:** Existing IntelliDoc, Veera, FundIntel, Data Refinery, Deep Lens, Data Synthesizer and guest applications keep functioning while VenAI incrementally standardizes contracts behind adapters.

### Recommendation in one paragraph

**Build the managed resource API and mandatory platform contracts first, then the self-service SDK.** Establish a versioned `AgentSpec`, a safe publication lifecycle, a single governed run interface, stable model/tool-policy enforcement, canonical run events and regression evaluation. Put Strands behind an executor port, reuse the existing governance, storage, queue and evaluation infrastructure, and use adapters rather than a complete rewrite. Introduce advanced graphs, remote tools, skills/packs, chat compatibility, additional languages and IaC according to verified demand and controlled proof-of-concept results.

### Sections

1. Executive decision and target vision
2. Complete logical architecture and ownership
3. Domain/resource model, ownership and lifecycle
4. Execution architecture: agents, workflows, batch and guest apps
5. Safety, identity and budget enforcement
6. Tools, MCP, skills, knowledge and collaboration
7. Observability, evaluation and data architecture
8. Developer experience, API and SDK
9. Migration of existing VenAI applications
10. Prioritized implementation program and acceptance criteria
11. Risks, decisions and deliberate non-goals
12. Evidence, primary references and limitations

---

## 1. Executive decision and target vision

**Target position:** VenAI is an *enterprise managed AI execution and agent-resource platform*, not merely a Python SDK and not solely a hosted Strands agent server. Teams own business use cases and agent or workflow definitions. VenAI owns resource lifecycle, secure invocation, tenancy, execution policy, runtime adapters, evaluation gates, audit, costs, observability, and operational reliability. Existing deterministic pipelines remain first-class. The public contract is independent of Strands, Agno, Google ADK, OpenHands, or Omnara.

The S3 analogy is useful for create, describe, authorize, tag, version, monitor and retire. It is incomplete for execution: unlike an object, an agent executes non-deterministically, consumes money, can mutate external systems, and can pause for human input. Consequently **resource management**, **execution**, **policy enforcement**, and **operational evidence** must be deliberately designed as separate but connected concerns.

| Copilot target-state claim | Assessment | Refinement in this proposal |
|---|---|---|
| One resource schema powers all UI, CLI, SDK and IaC | Adopt with qualification | One versioned *domain schema*, one documented API contract, generated typed clients. UI and IaC require separate reconciliation and workflow behavior; not every client is automatically equivalent merely because OpenAPI exists. |
| Strands is replaceable through runtime ports | Adopt as a boundary, not a promise | Define a small VenAI `AgentExecutor` contract and test a Strands adapter. Avoid asserting effortless interchangeability: different frameworks have different events, context, stop, tool and graph semantics. |
| The run is an append-only event log and everything derives from it | Partially adopt | Events are authoritative evidence of transitions, but operational run state is a conditionally updated projection/snapshot. Keep audit evidence, OTel traces and cost ledger in appropriate stores with shared IDs. Replay is controlled, not automatic re-execution of tools. |
| One `ModelClient` is the only way to call any model | Directionally right | Provide one logically governed inference service and a shared model-client abstraction. Enforce at network/IAM boundaries, not just SDK imports, and support exceptions approved for existing workloads. |
| One guardrail policy covers models and tools | Needs separation | Content guardrails, Cedar authorization, PII/data classification, tool risk, human approval and output contracts have different failure modes. Combine verdicts in one policy decision trail without conflating them. |
| Compile all large workflows into Step Functions | Optional, workload-dependent | Short in-process steps, durable document/batch jobs, and conversational sessions use distinct executors. Map/Parallel in Step Functions has quotas and payload limits; don't make every flow a state machine. |
| Every resource type should exist in v1 | Defer | Start with Workspace, Agent, Prompt/Profile references, Run, Eval/Release and read-only Tool catalog. Add independently editable Flow, Tool, Skill, Approval, Schedule and Pack types as use cases justify them. |
| OpenAI-compatible endpoint and MCP/A2A for every agent | Optional interoperability, not foundational | Add protocol adapters after a reliable run contract. A chat-completions facade cannot fully express approvals, structured batch jobs, progress, or durable resume. |
| New resource tables for everything | Reject as a default | Choose DynamoDB tables and indexes from query/access patterns, tenant isolation, retention, DR and volume. Reuse existing DynTastic models behind anti-corruption adapters where practical. |

**Architecture north star:** A team can author or clone a governed agent, validate and evaluate it, publish an immutable version, invoke it synchronously or asynchronously, monitor a run, act on approvals, reuse permitted tools and skills, and retire it, *without editing the VenAI backend repo*. That promise does **not** mean teams can bypass model, tool, data or cost policies.

## 2. Complete logical architecture and ownership

The following architecture diagram shows five interacting concerns: experiences, resource control, run orchestration, execution adapters, and platform safety/operations. All user-facing access reaches the same identity and authorization perimeter. **Control-plane actions do not execute arbitrary agent code.** Run initiation resolves an immutable, authorized execution plan; the scheduler chooses a supported execution target; gateways and dispatchers enforce policy for actual model and tool calls.

```mermaid
flowchart TB
  A[UI / CLI / Python + TS SDK / REST / IaC / external apps / triggers] --> B[VenAI edge: Entra + service identity + Cedar + data scope + rate/quota]
  B --> C[Resource control API: catalog, validate, drafts, publish, grants, aliases]
  B --> D[Run API: sync, async, batch, stream, resume, cancel]
  C --> E[(Versioned definitions and dependency registry)]
  C --> P[Evaluation and release gates]
  D --> F[Plan resolver: immutable pins, policy, limits, execution class]
  E --> F
  P --> F
  F --> G[Run orchestrator: state, queues, schedules, approvals, events]
  G --> H[Short executor / Strands adapter]
  G --> I[Long-lived K8s worker / durable Step Functions]
  G --> J[Guest-app and remote-tool integrations]
  H --> K[Model gateway and tool dispatcher]
  I --> K
  J --> K
  K --> L[Inference profiles + Bedrock / approved models]
  K --> M[Approved tools + MCP + external workers]
  K --> N[Cedar, content guardrails, data scope, budgets, audit]
  G --> O[(Run state, checkpoints, events and artifact references)]
  K --> Q[Event/trace pipeline: OTel + EMF + cost + eval + notifications]
  O --> Q
  Q --> R[Inventory, posture, usage, lineage and quality dashboards]
```

| Architectural concern | VenAI-owned responsibility | Team-facing interface | Implementation candidates / reuse |
|---|---|---|---|
| Experience and authoring | Console, templates, guided creation, docs, code generation | UI wizard, CLI, REST, YAML/Markdown, Python/TS | Existing VenAI UI; approved templates; OpenAPI-generated clients |
| Identity, authorization, tenancy | Workspace ownership, users/roles, service identity, resource grants, classification | Workspace selector and permission-scoped catalog | Entra, Cedar/AVP, `access_resolver`, `DataScopedModel` (**Reported**) |
| Resource control plane | Definitions, revisions, schema migrations, validation, immutable publication, current alias, dependencies | CRUD, validate, diff, publish, rollback, grant, list, export | Existing `app_settings/*`, releases, prompts, agent/flow models (**Reported**) |
| Agent and workflow run plane | Plan, dispatch, lifecycle, cancellation, approval, retry, deduplication | Invoke, batch, stream, status, events, resume | AppRunner, `invocations/*`, queue/worker, Step Functions (**Reported**) |
| Executor adapters | Construct and run specific agent or flow implementation | No direct framework dependency in public API | Strands SDK; in-house sequential/graph engine; Step Functions; K8s |
| Inference and tools | Central model and tool policy, budget, route, safe execution, secrets | Named model profile and catalog references | Bedrock, inference profiles, guardrail wrapper, AST manifest, MCP (**Reported**) |
| Trust and governance | PII/content rules, tool authorization, HITL, audit, retention, DR, posture | Safe defaults, inspectable denials and approval queue | Cedar, Bedrock Guardrails, current governance and HITL services |
| Quality and operations | Evaluation suite, promotion gates, regression, metrics, tracing, lineage, incidents | Run trace, cost, scores, eval API/CLI | VenAI evaluation layer, DeepEval, Strands Evals, OTel, CloudWatch |
| Persistence and artifacts | Access-pattern-based tables, encrypted artifacts, snapshots, indexes, TTL and export | APIs and signed access, never raw shared-table access | DynamoDB, S3, existing cost store; Aurora for FundIntel where needed |

**Placement:** the *VenAI managed platform* comprises the resource API, run service, executors, gateways, governance and shared operations. A Strands-based agent runtime is only one managed execution component inside it. A developer who invokes `client.agents.create(...)` creates a VenAI-managed resource, not an independently hosted Strands server.

### 2.1 Deployable boundaries: start modular, not microservices everywhere

Keep a *logical* separation now: (1) control API, (2) run API/orchestration, (3) executor workers, (4) model/tool gateway, (5) event and evaluation processors. These can initially share deployment units and existing routers. Split physical services only when scaling, trust, release cadence, or blast-radius evidence justifies it. **Avoid a premature all-new platform rewrite.** Use an anti-corruption adapter over existing `venai_app_router.py`, `FUNC_MAP`, AppRunner and current DynamoDB models during migration.

## 3. Domain/resource model, ownership and lifecycle

### 3.1 The resource envelope and immutable publication

A resource is a versioned *definition* and a mutable *management record*. Keep the public API resource envelope common, but allow different resource kinds to have distinct schemas. Separate `metadata` (identity and owner), `spec` (user-authored declarative desired state), and `status` (server-owned observation). Do not let authors write `status`, actual costs, approval decisions, event history or security posture.

```yaml
apiVersion: venai.io/v1alpha1
kind: Agent
metadata:
  name: contract-summarizer
  workspace: legal-ops
  labels: {business_unit: legal, data_class: confidential}
spec:
  profileRef: approved-doc-agent@3
  instructionsRef: prompts/contract-core@8
  modelProfileRef: balanced-doc@2
  toolRefs: [kb-search@4, document-read@3]
  skillRefs: [renewal-terms@2]
  outputSchemaRef: schemas/contract-summary@1
  execution: {mode: managed, maxSteps: 8, timeoutSeconds: 180}
  approvalPolicyRef: sensitive-write-default@2
  evaluationGateRef: legal-golden@4
# Platform-managed fields are returned by GET, not submitted by authors:
# metadata: {id, revision, etag, createdBy, createdAt}
# status: {state, currentRevision, posture, lastPublishedAt, ...}
```

Suggested state model: `DRAFT -> VALIDATED -> PUBLISHED -> DEPRECATED -> RETIRED`. `current` is a *separate alias/pointer*, not another state. `validate` checks schema, references, grant scope, compatible model capabilities, immutable dependencies, limits, security posture and optionally eval readiness. `publish` makes a **new immutable revision**. `promote/set-current` updates the live alias after eval and approval gates. An existing run pins the resolved revision and dependency digests at run start, so moving `current` cannot alter an in-flight execution. Use ETags/conditional writes, idempotency keys and explicit errors for conflicting drafts.

**Dependency lock:** resolve agent -> prompt -> skill -> model profile -> approved tool revision -> guardrail/policy -> output schema when publishing; at run start pin the target alias to a published version and record *effective policy version* and *effective model identity*. If external model providers change a model behind a stable alias, record the actual model/provider identifier and response metadata, and do not promise exact stochastic reproducibility.

### 3.2 Resource catalog and release sequence

| Logical resource | Value | v1 treatment | Later extension |
|---|---|---|---|
| Workspace / Project / Application | Tenant boundary, owner, billing/data scope | Workspace convention mapped to existing app identity; permissioned registry | Formal hierarchy, self-service provisioning, service accounts |
| Agent | Runnable LLM agent, tools, instructions, output contract | **First-class managed resource** with draft/publish/run | Subagents, collaboration modes, sessions, dynamic team builders |
| Prompt / Model profile | Reusable instructions and approved inference settings | Reuse existing models, add immutable references and checks | Standalone prompt lifecycle, model fallback, routing policy |
| Tool | Registered callable service with input/output schema and risk | Read-only catalog + approved invocation, no arbitrary code upload | Team-published remote tools, MCP providers, review workflow |
| Flow / Workflow | Ordered deterministic or AI-assisted stages | Wrap existing flow models; publish compatible sequential flows | Typed graph, retries, fan-out/join, condition, loop, durable review |
| Run | One execution with state, references, cost and trace | **First-class** create/get/cancel/events with run ID | Resume, partial retry, fork debug, cross-flow scheduling |
| Evaluation suite / release | Golden datasets, judges, thresholds, promotion | Reuse existing eval service through API and CI gate | Prompt/skill-specific optimization and production sampling |
| Approval / Tool call | Human/policy authorization over a stateful action | Reuse HITL in compatibility adapter | Generic pause/resolve; first-response-wins and role-scoped view |
| Skill / Pack | Reusable instructions; approved bundle of components | Pilot SKILL.md with no execution; optional template pack | Versioned/granted assets, trigger rules, bundle release |
| Schedule / Trigger | Cron or event-driven execution | Existing EventBridge/K8s event paths via platform templates | Managed schedule resource, event routing and retries |
| Session / Memory | Multi-turn conversation state | Optional. Only for conversational products | Isolation, retention, context manager, long-term memory policies |
| Grant / Budget / Policy / Secrets | Sharing, cost, risk and capabilities | Enforcement must exist for v1 even if models remain internal | Fully managed public resource APIs and posture dashboards |

**Important simplification:** Do not require all Agent, Flow, Prompt, Skill and Tool entities to live in one DynamoDB physical table. A stable API can hide a mixed legacy store while migration occurs. `Pack` is a useful *distribution bundle* once multiple teams routinely share assets, not an initial dependency for `create_agent`.

### 3.3 Configuration inheritance and override boundaries

Effective configuration should be explicit: `platform mandatory baseline` + `workspace defaults` + `published profile` + `agent/flow overrides` + `per-run limited overrides`. Merging is **field-specific**. Strictness, data classification, denied tools and required approvals can only become *more restrictive* at lower levels. Budgets use the minimum applicable remaining allowance. A request cannot silently change a published agent's model, tool list or prompt in production. Approved run-time overrides must be typed, logged, policy-checked and reflected in the pinned plan. Different values across CLI/UI/SDK must not produce different effective policy.

## 4. Execution architecture: agent vs workflow vs batch vs guest app

### 4.1 Four supported execution shapes

| Shape | Primary runtime | Contract and semantics | Existing workloads that inform it |
|---|---|---|---|
| Single managed agent | Strands SDK behind `AgentExecutor`, hosted short-lived or worker | Tool-use loop, bounded steps/tokens/time, optional session, structured output | `strands_agent_builder` and IntelliDoc agent (**Reported**) |
| Deterministic flow and small graph | VenAI `FlowExecutor` with versioned node definitions | Sequential, conditional, parallel/map, joins, retries, partial failure, human-review node | IntelliDoc, Resume Insight, Deep Lens (**Reported**) |
| Durable/large job or fan-out | K8s workers, SQS, AWS Step Functions Standard when suitable | Checkpoints, queue leases, deadlines, retries, redrive, large artifacts on S3 | FundIntel, Veera, Data Refinery, batch pipeline (**Reported**) |
| External / guest integration | Existing VenAI gateway, run/telemetry/HITL APIs, remote tool workers | Team-hosted service uses VenAI model/access/governance; VenAI may not own its internal execution | Existing guest-app layer (**Reported**) |

These are *invocation shapes*, not four incompatible product stacks. Common run IDs, model gateway, tool policy, budget, evaluation and telemetry apply regardless. A flow node may call a managed agent. An agent can use another approved managed agent as a tool. A guest app can invoke a managed agent without being forced to move its own code into VenAI.

**Do not collapse all these shapes into Strands Graph.** Official Strands documentation shows Graph for in-process dependency routing, while application logic remains responsible for persistence and failure policy. Existing Step Functions workloads already have durable AWS-native semantics and quotas. A managed flow compiler may target different backends if the semantics match, but avoid claiming identical recoverability across them without tests. See primary references S2, S6 and S7 in Section 12.

### 4.2 Proposed run state machine and durable execution

`QUEUED -> RUNNING -> (WAITING_APPROVAL | WAITING_TOOL | PAUSED | RETRYING) -> RUNNING -> (SUCCEEDED | FAILED | CANCELLED | TIMED_OUT)` with terminal states immutable except a new retry/fork run. Record transition reason, actor, timestamp, previous revision and correlation ID. `cancel_requested` is distinct from `cancelled` while a tool or worker is still active. Human approval expiration follows a declared policy, not a hanging Lambda invocation.

On request, VenAI authenticates, authorizes and applies data scope, resolves the published revision and explicit overrides, estimates quotas/budget, creates the run and a pinned execution plan, then publishes a dispatch command. Executors acquire fenced leases and checkpoint meaningful progress. Durable state is conditionally updated; an append-only event is emitted using an idempotent/outbox-compatible design. Avoid holding a Lambda waiting for human approval. On resume, verify caller permissions again and resume from persisted cursor/state.

**Exactly-once execution is not universally achievable.** For side-effecting external tools, provide deterministic `tool_call_id`, downstream idempotency key, execution receipts and reconciliation. If a worker disappears after a remote write but before acknowledgment, mark `OUTCOME_UNKNOWN`; never blindly replay. Read-only and genuinely idempotent operations can be retried under explicit bounded policy. Distinguish *delivery*, *effect*, and *acknowledgment* semantics in API docs.

### 4.3 Execution plan compiled by the control plane

A `CompiledRunPlan` is immutable for one run and contains resolved resource revisions, approved tool manifests, inference profile, effective access/grants, data classification, retention and region, cost/loop caps, required guardrails, release/eval policy, executor strategy and feature flags. It should be buildable in a dry-run without invoking a model. Plan compilation is the best place to catch missing resources, forbidden tools, incompatible structured outputs, and disabled execution modes. Runtime checks still reauthorize high-risk tool actions and credential use, because grants and policies can be revoked after plan creation.

## 5. Safety, identity, and budget enforcement: a multi-layer trust model

| Boundary | Mandatory enforcement | Failure behavior and evidence |
|---|---|---|
| Request / control API | Entra human identity or bounded service identity; workspace membership; Cedar actions, resource grants, optimistic concurrency; input-size limits | Deny by default; log principal, action, resource and policy decision |
| Publish / alias changes | Schema and dependency validation, risk posture, evaluation gate, approver where required, no mutable published revision | Block promotion with structured diagnostics; audit every state transition |
| Run start | Invoke permission, workspace and data scope, allowed agent revision, concurrency/rate/budget, token and time caps | Return stable policy/error codes without leaking privileged resource metadata |
| Model call | Only approved model profile/region/provider; content/PII guardrail; spend and rate check; full cost attribution | Block or redact before inference; record model/guardrail revision and metering |
| Tool lookup / call | Tool registry ownership/grant; parameter schema; classification (read-only, write, destructive); Cedar; human confirmation if needed | Deny or pause. Persist approval and tool-call receipt; use short-lived credentials |
| Tool result / generated output | Mark tool output as untrusted; context wrapping; content/data policy; response schema validation | Redact, repair with limits, or fail, with evidence of the decision |
| After run | Usage reconciliation, audit completeness, trace integrity, retention, async quality assessment, alerts | Run summary includes completeness/status flags; quality signals feed release process |

**Guardrails are not the same as authorization.** Bedrock Guardrails can screen input/output. Cedar evaluates who may access a resource or invoke a tool. A risk classifier may recommend escalation but cannot override a deny. SDK/Strands hooks and interventions are useful enforcement integration points, but server-side model/tool gateways and IAM must prevent bypass. AWS documents IAM guardrail-enforcement conditions and organization-level guardrail controls; applicability must be tested for the specific inference APIs and account topology (S5).

**Credential discipline:** VenAI runtime assumes scoped machine roles; client SDKs do not receive raw DynamoDB credentials or model-provider secrets. Remote tools use per-workspace credentials resolved server-side or short-lived capability tokens, outbound-only pull/webhook integrations where possible, request signing, egress allowlists and replay protection. Tool definitions are data; Python dotted paths are an *internal* deployment detail, not arbitrary user-submitted code. Teams can publish remote capabilities through a review process without obtaining the right to execute arbitrary Python in shared VenAI workers.

**Budgets are a gate, not merely a dashboard.** Support per-run, agent, workspace and billing-period limits. Validate/reserve an estimated allowance before each model call and reconcile actual usage afterwards. Concurrency races require conditional reservations and expiration/reconciliation. If an ongoing call exceeds estimate, policy defines whether to stop subsequent calls, return a partial result, or seek approval. Report approximate usage distinctly from finalized cost. Use spend roll-up for subagents and flow child runs.

## 6. Tools, MCP, skills, knowledge and collaboration

**Tool registry:** typed JSON-schema inputs and outputs; `source = platform | approved_mcp | remote_worker`; stable tool ID/version, owner, workspace grants, risk annotations, secret references, runtime timeout, retry/side-effect classification, and telemetry tags. Separate `catalog` (discovery) from `executor` (dispatch). Policy-filter catalog results so an agent cannot discover a tool it is forbidden to invoke. For remote teams, a `RemoteToolWorker` can poll for approved calls and submit a signed result using call IDs. Plan for leases, timeout, cancellation, result size, duplicate detection and `OUTCOME_UNKNOWN`. Existing MCP *consumption* is not automatically MCP *serving*.

**Skills:** `SKILL.md` files convey reusable instructions, examples and references. Distinguish (a) developer-time coding-assistant skills under `.github/skills` and (b) production runtime agent skills. For VenAI's first production version, treat skill content as **data, not executable scripts**. Trigger-based mandatory rules belong in deterministic policy/workflow code rather than relying on the model to load a skill. Pilot 3–5 long-prompt decompositions, measure accuracy, latency, cost and actual skill selection. Publish independent skill revisions and pin them in the agent plan only after that test.

**Prompts and evaluation:** move recurring large in-code prompts to named, revisioned templates where valuable, with explicit variables, output schemas, ownership, permissioned sharing and separate experiment branches. Do not automatically migrate every tiny prompt. Changes to a skill or prompt require evaluating all dependent published agents before promotion. Keep tool output citations and reference evidence for high-stakes extraction.

**Knowledge bases and sessions:** expose approved KB/vectorstores as access-scoped resources, with document lineage, refresh status and index version. A `SessionStore` is optional for conversational agents, never mandatory for deterministic document jobs. Context compaction, prompt caching and memory policies must be chosen per agent profile, with retention controls and no cross-workspace retrieval. Model fallbacks cannot change to a forbidden region or lower-grade privacy policy.

**Multi-agent:** support three deliberate patterns over time: `delegate` (manager and specialist agents), `parallel + reduce` (e.g. Veera scoring), and `graph` (explicit dependencies/branching). `swarm/autonomous handoff` remains experimental and gated behind tool, token, depth, stop, and budget limits. Team modes are a user-friendly authoring vocabulary, not a new runtime tier that bypasses the execution plan.

## 7. Canonical observability, evaluation and data architecture

### 7.1 Correlation is universal; physical storage need not be

Define one versioned **run event contract** used by agents, flows, model calls, tools, guardrails, approvals and workers. Event fields include `schema_version`, `event_id`, `occurred_at`, `run_id`, `trace_id`, `span_id`, `parent_run_id`, `workspace_id`, `agent_or_flow_revision`, `step_id`, `event_type`, `attempt`, `actor`, `status`, `duration_ms`, redacted payload reference, and request/response content hashes where safe. `model_call.completed` adds provider/model/profile, input/output tokens, cached tokens, effective cost and guardrail outcome. `tool_call.completed` adds tool revision, risk class, idempotency key, external receipt and decision. Events should be safely typed and stable across frameworks.

**Four related projections:** (1) Run snapshots/operational state for fast API reads and resume, (2) append-only domain execution events for durable investigation, (3) OTel traces/logs/metrics for operational debugging, (4) accounting and immutable audit records for finance/compliance. Correlate them, and do not conflate retention or trust requirements. For very high-volume model-token streaming and span data, keep a compact event index and store dense traces/large payloads in OpenTelemetry storage or S3, not a huge DynamoDB item or a hot run partition. Protect secrets and prompts in traces by default.

### 7.2 Suggested physical persistence and access patterns

| Logical entity/access need | Recommended initial persistence | Required query / reliability design |
|---|---|---|
| Agent/Flow/Prompt definitions and revision metadata | Existing DynamoDB tables extended through adapters; optional common registry index | Get workspace/name, list with owner/state, get revision, compare, get dependents; conditional draft/alias writes |
| Aliases and compiled plan | Small DynamoDB pointer items; plan manifest in S3 if large | Resolve `current` atomically; keep pinned dependency hashes and execution policy version |
| Run status and execution cursor | DynamoDB Run table/materialized projection | Get by run ID; list per workspace/resource/time; lease fencing and conditional transitions |
| Run events | Separate append-oriented DynamoDB event partition for moderate volume, or durable stream + S3 archive | Ordered per run with sequence and event-id dedupe; pagination/retention; avoid hot partitions and unbounded read cost |
| Queue and retries | SQS/EventBridge/K8s work queues; Step Functions Standard for appropriate durable workflows | Visibility timeout/lease, DLQ, retry classification, cancel reconciliation and poison-message handling |
| Human approvals and tool calls | DynamoDB items keyed by run/call and pending-by-assignee index | First valid decision wins, expiration, approver scope, external call receipt and unknown outcome |
| Prompts, skill files, large input/output, traces, evaluation evidence | S3 encrypted/versioned objects with workspace-owned keys/prefixes as appropriate | Data classification, checksums, retention/lifecycle, signed access, size limits, export/DR |
| Cost, audit, evaluation history | Keep existing authoritative stores, add run/resource revision links | Billing reconciliation, append-only provenance, promotion evidence, reporting and retention |
| Knowledge/vector data | Existing managed vectorstores, KB metadata in catalog | ACL-filtered retrieval and index provenance; no broad admin read credentials |
| Sessions/memory | Separate optional conversation store | User/workspace isolation, checkpoints, TTL and deletion requirements |

**Operational design cautions:** DynamoDB TTL deletion is asynchronous and not a deadline mechanism for approvals or security revocation. Check TTL and retention requirements separately. Use conditional writes for current aliases and run state transitions; plan for hot partitions, 400 KB DynamoDB item limits, stream fan-out, per-tenant throttling, transactional boundaries and cost. S3 lifecycle/retention must not contradict legal holds or existing VenAI retention and DR policy. All proposed new entities must integrate with export/import, access scope, audit, retention, deletion and disaster recovery instead of forming an unmanaged second system.

### 7.3 Evaluation as the platform's evolution mechanism

Retain VenAI's reported higher-level evaluation capabilities: dataset catalog, experiments, evaluators, thresholds, HITL reviews, optimizer, comparisons and release promotion. Make lower-level evaluators pluggable through an `EvaluatorPort` (current evaluators, DeepEval, Strands Evals/trace-based judges) with equivalent result contracts. Test run isolation so evaluation does not accidentally write to production app tables. Support three modes: (1) dev/CI preflight and agent-draft comparison, (2) mandatory promotion gate for high-impact revisions, (3) optional consented production sample quality monitoring.

Required coverage for upgrades includes output quality/schema, citations and groundedness, tool choice and least privilege, prompt injection and sensitive data, approval behavior, interruption/resume, race/cancellation/timeout, model/provider fallback, p50/p95 latency, tokens and cost, event completeness, and tenant separation. Test representative workloads: IntelliDoc linear extraction, Veera parallel multi-agent, FundIntel Step Functions, Data Refinery planner/K8s, and one external integration. **Reproducible** means pinned definitions and recorded model/environment settings, not identical probabilistic outputs. Inspect regressions by resource lineage and block promotion when thresholds fail.

## 8. Developer and consumer experiences: one semantic API, multiple interaction styles

### 8.1 Proposed REST contract (illustrative, not deployed)

| Plane | Endpoint | Semantics and safeguards |
|---|---|---|
| Control | `POST /v1/workspaces/{w}/agents` | Create draft, `Idempotency-Key`, workspace authorization |
| Control | `POST /v1/agents/{id}:validate` | Structured diagnostics, policy/dependency checks, no execution |
| Control | `POST /v1/agents/{id}/revisions` | Create immutable published revision after applicable gate |
| Control | `PUT /v1/agents/{id}/aliases/current` | Promotion under `If-Match` and release approval |
| Control | `GET /v1/catalog/tools?workspace=...` | Return only granted tools and capabilities |
| Control | `GET /v1/agents/{id}/dependencies` | Lineage, impacted consumers, old-version risk |
| Data | `POST /v1/agents/{id}/runs` | Run a permitted published revision; single request or async |
| Data | `POST /v1/flows/{id}/runs` | Same policy, limits and audit; graph/flow execution |
| Data | `GET /v1/runs/{id}`; `GET /v1/runs/{id}/events` | Status, cursor, cost, event pagination or SSE |
| Data | `POST /v1/runs/{id}:cancel` | Idempotent cancellation request and eventual terminal state |
| Data | `POST /v1/approvals/{id}:resolve` | Approver authorization, optimistic first-decision-wins |
| Ops | `POST /v1/evaluations/runs` | Dataset/suite against pinned resource; stage-appropriate write isolation |
| Ops | `GET /v1/usage?workspace=...` | Usage, estimated/final cost, budgets and aggregate dashboards |

HTTP verb names are examples, not a requirement to copy. Generate Python/TypeScript REST clients from one OpenAPI source, but keep friendly handwritten or generated higher-level helpers for pagers, waiters, streaming, retries, typed errors and idempotency. API routes can be layered over current endpoints during the transition. Avoid leaking implementation-specific `FUNC_MAP`, dotted Python paths or internal DynamoDB layout into the stable contract. Standardize error codes (`Forbidden`, `Conflict`, `ValidationFailed`, `BudgetExceeded`, `ApprovalRequired`, `RunCancelled`, `OutcomeUnknown`, `ProviderUnavailable`).

### 8.2 Python SDK illustrating both creation and use

```python
# Proposed API: illustrative only, not current VenAI SDK imports
from venai import Client, AgentSpec

v = Client(workspace="legal-ops")
agent = v.agents.create(
    AgentSpec(name="contract-summarizer",
              profile="approved-doc-agent@3",
              instructions_ref="prompts/contract-core@8",
              model_profile="balanced-doc@2",
              tools=["document-read@3", "kb-search@4"],
              output_schema="schemas/contract-summary@1"),
    idempotency_key="legalops-contract-v1")
report = v.agents.validate(agent.id)
if report.ok:
    version = v.agents.publish(agent.id, expected_etag=agent.etag)
    v.agents.set_current(agent.id, version.revision,
                         expected_etag=version.etag)

run = v.agents.run("contract-summarizer", input={"document_uri": "s3://approved/path.pdf"},
                   idempotency_key="document-123")
for event in run.events():
    handle_event(event)
print(run.wait().output)
```

The SDK is a **client for VenAI-managed resources**, not an instruction to embed Strands on every developer laptop. Low-level `strands.Agent(...)` stays an internal executor concern. Developers who want file-based reviews may submit the same `AgentSpec` as YAML/Markdown through `venai apply`. The server remains the source of truth for validation, policy and publication. Local `venai dev` can use recorded/fake tools and the real governed model gateway if authorized; offline mock runs cannot claim production-equivalent safety guarantees.

### 8.3 Six user journeys to design and test

| Persona / journey | Workflow | Minimum acceptance criterion |
|---|---|---|
| Analyst/team agent author | Browse approved profile/tools -> create draft -> edit instructions -> validate -> evaluate -> publish | No edit to `ven-ai-be`; deny disallowed model/tool and bad workspace grants |
| Application consuming existing agent | Discover agent -> create sync/async run -> wait/stream -> inspect cost/results | One stable documented contract, pinned version and structured errors |
| Multi-stage workflow owner | Link agents + functions -> declare failure/retry/HITL -> run batch | Correct checkpoints, partial results, retries, joins and auditable pause/resume |
| External tool provider | Register schema/owner -> validate grants -> run external worker -> post tool result | Tools stay in team's network, strict idempotency/authn, approved agent access only |
| Evaluator/release reviewer | Run golden suite -> inspect trajectory and regressions -> approve promotion | Promotion gate cannot be bypassed via SDK/CLI/UI/legacy route |
| Platform operator | Inventory by workspace/owner -> monitor cost, posture and errors -> rollback/revoke | Cross-team lineage, kill switch and traceable remediation within agreed SLOs |

**A critical UI distinction:** tool/agent *builders* and agent *consumers* need different UX. A nontechnical author sees approved templates, safe configuration fields and test runs; a platform owner sees policy and posture; an app developer sees stable typed invocations, streaming and run diagnostics. Do not expose a low-level Strands builder to all users as the only creation mechanism.

## 9. Migration plan mapped to VenAI's reported application archetypes

| Reported current use case | Safe first adapter | Target incremental improvement | Do not break |
|---|---|---|---|
| IntelliDoc and Resume Insight | Wrap sequential flow and native Strands agent in common run ID/model gateway | Versioned agent spec, prompt refs, output schema, retry/approval nodes, eval CI | Existing extraction behavior, S3 evidence and production HITL |
| Veera scoring | Keep application thread pool initially, instrument child agents | Bounded parallel/reduce or team mode, cost roll-up, retry and failure aggregation | Existing scoring rubric and output completeness |
| FundIntel | Keep existing Step Functions and Aurora/RDS path | Common run, graph plan references, cost/tracing and approval integration | Map/Parallel/Choice semantics and financial data boundaries |
| Data Refinery | Keep planner, sandbox and Kubernetes workflow | Durable run events, progress stream, task cancellation and artifact lineage | Sandbox/network restrictions, user review and long-running workers |
| Deep Lens / Data Synthesizer | Keep app-specific batch and pipelines | Standard batch API, snapshots/checkpoints, model/tool tracing and code-first eval | Throughput, image/document payload handling and retry behavior |
| Guest applications | Reuse external gateway/HITL/telemetry | Typed SDK, remote tools, service identity, model/cost policy parity | External ownership, no requirement to migrate code into central repo |
| New self-service team | Approved agent template in private repository | Create/validate/eval/publish/run without platform source edit | Mandatory governance, ownership and cost controls |

Each adapter first adds *observability and policy parity*, then lifecycle semantics, then richer execution. Do not migrate every application to one workflow implementation. Use Strands upgrades and other framework versions in isolated POCs with reproducible test traces.

## 10. Prioritized delivery program, acceptance gates and operating metrics

| Stage | Main deliverable | Concrete proof to finish the stage | Important dependencies |
|---|---|---|---|
| **P0. Verify & baseline** | Code-path inventory and architectural ADR, representative agent/flow and guest runs; trace/guardrail coverage matrix | Identify all real model call and tool call entry points; establish quality, p95 latency, cost and security baselines | Access to VenAI repo/deployment and team-owned golden data |
| **P1. Enforce & observe** | `ModelGateway/ModelClient`, `PolicyService`, `AgentExecutor` port, canonical RunContext/events; OTel export | No unmanaged model call in scope, no unscoped tool invoke, complete run attribution, measured overhead | P0 call-site map, Cedar contracts, IAM design |
| **P2. Stable resource core** | `AgentSpec`/Flow compatibility schema, validation, drafts, publish, immutable revisions, alias, catalog and grants | New draft and safe promotion via API without source change; ETag/idempotency and rollback tests | P1 policy and versioned schema, existing CRUD adapters |
| **P3. Unified run plane** | Agent direct-run endpoint, async status, cancel/events; flow wrapper; pinned execution plan and journal | IntelliDoc and a guest app use the same trace/run semantics; cancellation and failure recovery POC | P1 events + P2 version resolver; K8s/SQS and Lambda integration |
| **P4. Quality and human control** | Eval-in-CI and promotion gates, generic approval/tool-call contract, typed tool catalog | Critical policy and eval gates cannot be skipped by REST/SDK/legacy paths; approval timeout and side-effect replay tests | P3 durable events and snapshots; existing HITL/eval adapters |
| **P5. Self-service SDK beta** | Python REST SDK, CLI (`init`, `validate`, `apply`, `eval`, `run`, `logs`), docs and 2–3 approved templates | External team creates, tests, publishes and uses an agent without VenAI developer intervention | P2–P4 governance, support model, SDK compat tests |
| **P6. Expanded orchestration** | Retry/timeout, condition, parallel/map and durable review primitives; remote-tool worker | Veera/one batch pipeline passes golden quality, idempotency, cost and worker-crash tests | P3 checkpoints and P4 approvals; explicit worker policy |
| **P7. Ecosystem choices** | Skills/pack registry if A/B positive; TS SDK; scheduler; optional MCP serve, A2A and compatible chat facade | Demand demonstrated and security reviews passed; no duplicate governance implementation | Stable API, effective observability and contract versioning |

This ordering is a **dependency roadmap, not a claimed duration**. Parallelize compatible foundations (e.g. eval CI and spec schemas), but do not publish SDK semantics that are not enforceable end to end. User-visible milestones should be capabilities, not framework-version numbers.

**Suggested measurable outcomes:** median time from workspace permission to first approved agent; number of central backend touchpoints per new app (target zero for config-only agents); fraction of production runs with complete trace + cost + policy data; fraction of published agents with owner, eval suite, tool grants and budget; p95 cost/latency regression after framework upgrades; percent of denied actions correctly blocked; incident rollback time; consumer SDK error/compatibility rate; number of independently onboarded teams. Agree numeric thresholds from baselines, not arbitrary promises.

### 10.1 First pilot that proves the platform concept

Choose an *approved document-analysis agent* with a prompt reference, two read-only platform tools, structured output and a golden dataset. Let a non-VenAI team create it through the REST API or Python client, receive a validation failure for one forbidden tool, fix the draft, run evaluation, publish, invoke from a separate application and inspect trace/cost/output. In parallel, exercise an existing IntelliDoc flow unchanged through a compatibility adapter. This tests the desired S3-like creation/usage experience and confirms that governance cannot be bypassed. Follow with a single side-effecting remote tool requiring human approval and crash recovery before declaring the guest-tool tier ready.

## 11. Architecture decisions, risks, and deliberate non-goals

| Decision or risk | Recommended position | What the design review must verify |
|---|---|---|
| SDK first or platform first? | Thin read/invoke client can start immediately; self-service publishing follows enforceable resource/run contracts | Legacy route parity, auth, eval/promotion and model/tool bypass inventory |
| One standard resource schema? | Shared envelope + kind-specific specs, separate status and explicit schema migrations | Compatibility with DynTastic models and historical records |
| Version resolution? | Publish immutable definition; `current` alias changes transactionally; compile/pin at run start | Stale update conflicts, dependency impact and model-provider revisions |
| Agent runtime? | Keep Strands SDK as the default candidate behind `AgentExecutor`; evaluate current Strands releases, Harness only for fit | Security, execution parity, tracing, interrupts, cost, version migration |
| Workflow runtime? | Retain VenAI orchestrator and Step Functions/K8s. Add typed primitives incrementally | Failure and retry semantics, map scale, join behavior, data transfer and compensation |
| Events vs snapshots? | Canonical event contract + state projection + separate audit/trace/accounting | Delivery order, outbox/dedupe, storage/retention, replay limits |
| Third-party tools? | Only permissioned catalog, signed remote-tool worker/MCP gateway, no arbitrary Python upload | Egress and secrets, invocation rights, unknown-outcome handling, kill switch |
| Skills and packs? | Pilot skills on large branching prompts; pack registry only when reuse warrants | Golden quality/cost/latency, trigger reliability, supply-chain review |
| Cross-workspace sharing? | Explicit grants and lineage with default-deny, no implicit `public` resources | Cedar policy model, change/revocation propagation, ownership transfers |
| API/SDK compatibility? | OpenAPI versioning, semantic SDK releases, deprecation window and compatibility tests | Existing apps and internal consumers, backwards read-time migrations |
| Hosted vs local development? | Shared schema and tests, but local offline runtime is simulated | Mock policy gaps, data protection, secrets and safe test credentials |
| OpenAI/MCP/A2A adapters? | Optional interface adapters over same run/policy plane, no special authorization shortcut | Protocol coverage of approvals, file inputs, streaming, multi-tenant scopes |
| Region, DR and retention? | Preserve existing VenAI data-scoping/DR controls across every new store and worker | Data classification, backup/restore, regional model allowlists, legal holds |

**Explicit non-goals for the first production release:** supporting arbitrary user-supplied executable code in shared workers; full autonomy for agents to create production agents; replacing FundIntel Step Functions, Data Refinery sandboxes or the existing evaluation platform wholesale; assuming a multi-agent swarm is appropriate for every app; promising identical offline and hosted enforcement; or claiming that S3-style CRUD alone makes an agent service safe.

## 12. Evidence, verification, external sources, and limitations

### 12.1 Evidence classes and verification limits

- **Internal analysis reproduced from prior Copilot screenshots, not independently re-inspected:** `venai_app_router.py`, `FUNC_MAP`, AppRunner, `StrandsAgentModel`, `FlowModel`, `PromptTemplateModel`, `GuardRailsModel`, `tool_manifest`, `app/evaluation`, Cedar/AVP, `DataScopedModel`, Step Functions, K8s and other repository paths. All underlying source paths and asserted code behaviors still require independent repository inspection.
- **Externally documented framework features (as cited in the reference):** Strands SDK/Harness/Graph/HITL; Google ADK graph/workflow and local authoring; Agno AgentOS/Studio and workflows; Omnara managed agent APIs; OpenHands SDK/agent-server boundaries; AWS Bedrock guardrail enforcement; DynamoDB concurrency/event sourcing guidance; Step Functions service quotas.
- **Proposed target state, not implemented:** every `venai.io/v1alpha1` schema, `AgentSpec` and `CompiledRunPlan`, all new endpoints/clients, shared event contract, resource lifecycle transitions, tool-worker protocol, and phased roadmap. Code snippets are illustrative interfaces, not importable VenAI packages.
- **Not verified:** actual production dependency versions, exact runtime compatibility of new Strands capabilities, availability of direct-run routes after Copilot's checkout, complete observability code, correctness of all current `FlowModel` metadata, actual data models/throughput, pricing and legal retention constraints. Resolve these in P0/P1.

### 12.2 External sources checked December 7, 2026

- **S1, Strands SDK and Harness overview:** https://strandsagents.com/latest/documentation/docs/
- **S2, Strands Graph and failure semantics:** https://strandsagents.com/docs/user-guide/sdk/multi-agent/graph/
- **S3, Strands interruptions and session persistence:** https://strandsagents.com/latest/documentation/docs/user-guide/concepts/interrupts/ and https://strandsagents.com/latest/documentation/docs/user-guide/concepts/agents/session-management/
- **S4, Strands Evals:** https://strandsagents.com/docs/user-guide/evals-sdk/
- **S5, AWS Bedrock guardrail enforcement:** https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-permissions-id.html and https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-enforcements.html
- **S6, AWS DynamoDB conditional updates and event sourcing:** https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html and https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/event-sourcing-pattern.html
- **S7, AWS Step Functions limits:** https://docs.aws.amazon.com/step-functions/latest/dg/service-quotas.html
- **S8, Agno AgentOS, Studio and orchestration:** https://docs.agno.com/agent-os/introduction and https://docs.agno.com/agent-os/studio/introduction and https://docs.agno.com/workflows/building-workflows
- **S9, Google Agent Development Kit:** https://adk.dev/
- **S10, Omnara managed agents:** https://docs.omnara.com/quickstart
- **S11, OpenHands software agent SDK:** https://docs.openhands.dev/sdk
