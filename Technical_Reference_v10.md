# VenAI Technical Reference

**Version:** 1.0 | **Updated:** December 7, 2026 | **Source batches:** 84 user-provided screenshots across 10 batches. See chapters 1–37 for research and diagnosis; chapter 38–49 for the integrated target-state architecture and implementation plan.

> **Evidence note:** This is a structured extraction of Copilot's *reported* code inspection, not an independent inspection or execution of the VenAI repository. Statements below are tagged **Reported** unless explicitly marked as a proposal, hypothesis, or unverified claim. Filename references were read from screenshots and should be verified in the repository. No production executions or integration tests were performed for this document.

## 1. Executive overview

**Reported:** VenAI currently has several distinct execution mechanisms. Its general-purpose flow engine executes a list of steps **sequentially**, despite exposing flow metadata such as `execution_pattern`, `condition` and `max_concurrency`. Parallelism is implemented elsewhere: batch fan-out across documents, AWS Step Functions for the FundIntel app, specific in-app thread pools, and model-directed sub-agent calls through Strands. A preassembled Strands Harness would improve a *single agent's* tool/context/memory experience but would **not** solve the general flow engine's lack of config-driven branching/parallelism. The Strands SDK's multi-agent and Graph primitives may help, but must be tested against the project's pinned version and the workload's durability requirements.

**Design implication (inference):** Separate two product capabilities: (a) managed **agents** with tool choice, subagents, context and skills; and (b) managed **workflows** with deterministic stage dependencies, parallelism, retries, branching, checkpoints and external job orchestration. They need not use the same runtime.

## 2. Reported execution mechanisms

| Model | Reported code location | Reported behavior |
|---|---|---|
| Flow engine | `flow_builder.py`, `execute_flows` in `seq_orch.py` | Strictly sequential list of steps. |
| Batch fan-out | `InvokeBatchFlowRequest` in `invoke_management.py`; K8s workers via `registry.py` | Parallel **across inputs/documents**; a given document executes its own sequential flow. |
| AWS Step Functions | `stepfunctions.yaml`, `invoke_step_flow` | Real `Map`, `Parallel`, `Choice` states; apparently specific to FundIntel. |
| Strands agents | `strands_agent_builder.py` | Model-directed invocation; other agents can be turned into tools. |
| In-app parallelism | Individual Python step functions | Hand-written concurrent execution, not configurable at flow level. |

**Reported flow internals:**
- A flow is a list of steps stored in DynamoDB. Supported step types are `function`, `bedrock_agent`, and `strands_agent`.
- `execute_flows` loops over steps with a Python `for`; the next step receives merged outputs from prior steps.
- Any failed step aborts the whole flow. At the flow layer, no general retry, continue-on-error, skip, join, conditional branch, or loop is described.
- Reported examples are largely function-based pipelines: seven `main.*` steps for `intellidoc_strands` and nine `plan_flow.step` steps for `data_refinery`.
- The analysis says orchestration docs claim sequential/parallel support, but the runtime implementation does not support it for generic flows.

### Metadata that may not drive execution

**Reported:** `FlowModel` includes `stages`, `execution_pattern` (`sequential`, `parallel`, `fan_out`, `conditional`, `per_page`), `max_concurrency`, `condition`, and `execution_unit`. `StrandsAgentModel` includes `execution_mode` and `pipeline`. Copilot says these are read by `pipeline_management.py` to construct a read-only `get_app_pipeline` UI representation; it did **not** find runtime reads. Setting `execution_pattern: parallel` therefore reportedly has no effect.

**Unverified caveat:** Copilot's static inspection may have missed dynamic runtime paths. Verify call sites and execution traces.

## 3. What appears possible now

### Sequential
- Any ordered chain of Python functions, Bedrock agents, or Strands agents through the flow engine.
- **Reported:** A Strands flow step is automatically wrapped with input and output guardrail steps.

### Parallel across inputs
- `invoke_batch_flows` reportedly starts one async Lambda per document, throttled by an app-configured `batch_max_concurrency`.
- K8s queue workers reportedly use the same across-input pattern for applications including `intellidoc_strands`, `resume_insight`, `veera`, `fundintel`, and `deep_lens`.

### Explicit fan-out/join in FundIntel
- Its Step Functions state machine reportedly runs `get_fund_flow`, then `get_portfolio_flow`, then a Map over portfolios with concurrency 10.
- Within each portfolio, a Parallel state runs portfolio extraction and summary before a ticker update.
- Failure-handling Choice states and final status updates are reported.
- `invoke_step_flow` reportedly rejects other application IDs because the state machine accepts FundIntel-specific input.

### Multi-agent
- A Strands agent stores other agent IDs in `tools`; `agent_utils.py` reportedly converts these into `@tool` functions.
- This forms orchestrator/sub-agent hierarchies tracked by `agent_type` (`orchestrator` or `sub-agent`).
- The **orchestrator LLM**, not the flow engine, selects sub-agent calls.
- Whether those sub-agent calls execute concurrently is **unknown**. Copilot did not run Strands locally.

### Inside-step concurrency
- `veera` reportedly runs six framework agents using `ThreadPoolExecutor`.
- `deep_lens` reportedly classifies pages and executes direct vision calls concurrently.
- `fundintel` reportedly runs two stages concurrently; its K8s `fundintel_executor.py` function `_execute_filing` processes portfolios sequentially and runs holdings/summary within one portfolio with two threads.
- Thread context reportedly requires explicit propagation (`submit_with_context` or `copy_context`).

## 4. Reported limitations and risks

**Reported absent at the generic flow layer:** config-driven parallel stages, conditional stages, loops, fan-out, joins, continue-on-error, partial-success flows, per-sub-agent concurrency controls, and graph/swarm/handoff topologies as exposed application workflows.

**Reported documentation mismatch:** `CLAUDE.md` describes sequential/parallel flow behavior and LangGraph state-machine orchestration in `llm_workflow.py`. Copilot says `llm_workflow.py` uses a handwritten `while` loop with a `time.sleep(120)` between steps and no LangGraph. This requires direct verification.

**Possible issue, not confirmed:** `build_strands_agent_chain` reportedly passes only `{"strands-model": ...}` as the flow-step config while the runner accesses `config.get("agent_id")`. Copilot specifically did not execute the path; test native `strands_agent` flow steps before relying on the suspected defect.

**Reported reference-only code:** `run_production_flow` in `fundintel_flow.py` allegedly appears only in a parity test, not a deployed path. Its `max_concurrency=10` should not be treated as proof of production behavior.

## 5. Strands Harness vs Strands SDK: Copilot's analysis

**Reported repository environment:** `ven-ai-be` is pinned to `strands-agents~=1.8.0` according to a screenshot. The captured external documentation discussed a separate `strands-harness` package, version `0.4.0` at that time. These are screenshots of a particular investigation, **not current independently verified package versions**.

### Preassembled Strands Harness
- Copilot characterizes it as a `create_harness()` preassembled single-agent implementation, with configurable shell/file/web tools, context-window management, prompt caching, memory/session resume, built-in subagent, optional todo checklist, and Agent Skills.
- It reportedly returns a standard Strands `Agent`, with defaults that can be overridden.
- Copilot's assessment: helps *inside* a single open-ended agent, but **does not** provide a deterministic general workflow/DAG stage executor.
- Potential incompatibilities with VenAI: default unrestricted tool exposure vs existing `tool_manifest.py` allowlist, shell/file write in shared Lambda/K8s workers, built-in persistence vs tenant/group-scoped VenAI storage, and custom eval/guardrail/metrics instrumentation.
- The version change from the project pin deserves regression testing.

### Strands SDK primitives
- Copilot believes the SDK offers graph orchestration, agents-as-tools, Swarm, hooks, invocation limits/cancellation, retry mechanisms, structured output and tracing, with applicability depending on the installed version.
- **SDK Graph is not automatically a durable workflow engine.** Copilot warns that a Graph may run within one process, lacks dynamic per-item Map fan-out, and doesn't replace K8s queue workers or Step Functions.
- **Reported Graph gotchas:** Python Graph joins may fire with OR semantics (when any incoming edge completes); an AND-style join needs explicit conditions. Node exceptions reportedly fail the graph unless caught. Validate these against the specific library version before designing around them.
- **Unknown/version check:** Copilot did not confirm which Graph APIs/features exist in pinned Strands `1.8.0`; do not treat newer docs as compatibility proof.

### Application fit per Copilot
- Deterministic pipelines (`intellidoc`, `resume_insight`, `deep_lens`, `data_refinery`): keep predictable stage orchestration; add a real stage executor if generic parallel/conditional flows are required.
- FundIntel large fixed fan-out: current Step Functions is a plausible durable foundation; a reusable state-machine generator would require design.
- LLM-routed multi-agent (`accelerator_builder`, `veera`-style assessments): evaluate Strands agent-as-tool and Graph/Swarm primitives after checking compatibility.
- Open-ended assistants: Harness may be worth prototyping in a sandbox with VenAI governance applied.

## 6. Skills: what was learned

**Copilot describes Agent Skills** as folders containing `SKILL.md` (name, description, optional `allowed-tools`, metadata, instructions), with optional `scripts/`, `references/`, and `assets/`.

**Reported behavior from documentation, not confirmed in VenAI runtime:**
- Progressive disclosure: initially expose only skill name/description; the agent invokes a `skills` tool to load full instructions when needed.
- Skills may be configured from paths, HTTPS URLs, or in-code `Skill(...)` objects; activated skills may persist in agent state.
- `allowed-tools` in the skill document is **informational**, not a runtime authorization control. Policies and actual tool registration must enforce access separately.
- The plugin itself doesn't grant file/shell access; such tools must be explicitly supplied.
- Skills address prompt size, context confusion, reuse and versioning; they **do not** solve workflow parallelism, retry or DAG execution.

### VenAI-specific example
- Copilot reports `StrandsAgentModel.prompt` is read by `strands_agent_builder.py`, with evaluation overrides optionally replacing prompts.
- `intellidoc_strands/prompt.py` was reportedly ~27 KB and included role/security rules plus more than forty `<example>` blocks for varied extraction tasks (including termination dates and reset schedules). The entire prompt was reportedly sent every time.
- **Inference:** separate stable, mandatory system instructions from task-specific skills. Make skill selection deterministic for known flow stages, or dynamically loaded only where an open-ended agent genuinely needs it.

### Proposed skills platform extensions from screenshots
1. Versioned `Skill` resource (ID, version, active flag, name, description, instructions and references) in VenAI's existing management APIs and UI.
2. `skills` field on `StrandsAgentModel` alongside `tools`; construct in-code `Skill(...)` instances from approved, versioned DynamoDB metadata rather than fetching arbitrary external URLs.
3. Extend existing evaluation overrides (e.g., `eval_agent_override`) to experiment with skill versions.
4. Prefer a skill over a separate subagent when specialization is **only instructions**; prefer a separate agent when it needs distinct context, model or tool scopes.
5. Collect skill activation metrics, latency and per-skill cost.
6. Share versioned business-rule skills across applications (e.g., date conventions, business-day adjustments).
7. Existing `.github/skills/*/SKILL.md` convention can inform the authoring workflow; runtime publication must still be governed.

## 7. Implications for the proposed VenAI platform

**These are design hypotheses, not descriptions of functionality already implemented.**

### A. Separate runtime abstractions
- **Agent resource:** LLM-driven Strands agent, approved model profile, guarded tools, optional skills, other approved agents-as-tools.
- **Workflow resource:** deterministic graph/step plan, explicit dependencies, concurrency, failure policies, approvals, and durable boundaries.
- **Tool resource:** a versioned callable implementation or remote endpoint, reviewed and centrally authorized.
- **Skill resource:** versioned, non-executable instructions/references with independent tool authorization.

### B. Avoid exposing app-specific orchestration as a universal feature
- Do not claim `execution_pattern: parallel` works merely because the model and UI expose it.
- Do not imply FundIntel Step Functions can immediately be used for any app; Copilot says its state machine and API shape are hardcoded.
- Do not treat LLM-mediated agent-as-tool calls as deterministic fan-out or managed concurrency.

### C. Practical near-term design questions
- Should VenAI fix/extend `execute_flows` into a true dependency-driven stage executor, or create a separate workflow engine for newly registered workflows?
- Should the platform register and reuse existing agents as managed capabilities before offering fully self-service agent construction?
- Can the present `tool_manifest.py` tool discovery and `add_tool` loader be turned into a versioned tool catalog without exposing arbitrary Python imports?
- Can current guardrail wrapping be enforced for **every entry point**, including direct agent invocation, nested agents, remote MCP tools, and direct tool calls?
- What session and workflow state model should survive worker restarts, and which parts already live in DynamoDB/S3?
- Which Strands version is deployed in each environment? What multi-agent primitives, hooks and skills are supported at that pinned version?

## 8. Priority repository verification checklist

These are **questions for a future Copilot inspection**, not verified defects.

1. Show the precise call graph and tests for `flow_builder.py` → `seq_orch.py:execute_flows`; verify all reads of `execution_pattern`, `condition`, `max_concurrency`, `stages`, and `execution_unit`.
2. Show how `StrandsAgentModel`, `strands_agent_builder.py`, `agent_utils.py`, `tool_manifest.py`, and `add_tool` work together. Identify security controls for agent IDs, dotted Python import paths, and nested agent tool calls.
3. Prove or disprove the `build_strands_agent_chain` `agent_id` configuration mismatch with a minimal executable test.
4. Confirm exact deployed `strands-agents` package versions and run SDK Graph/Swarm/Skills compatibility tests, especially AND joins, exception routing and concurrency.
5. Explain how guardrail wrappers apply to all three flow step types and whether direct API agent invocation gets identical protection.
6. Trace FundIntel's actual production Step Functions state machine, and explain its hard-coded app ID and input/output contracts.
7. Inventory per-app queues, Lambda/K8s workers, session persistence, retry policies, deadlines, cancellation, and failure recovery.
8. Identify how agent prompts and evaluation overrides are versioned, published and linked to existing agents.
9. Inventory any `.github/skills/` folders and determine whether they are Copilot development assets or actual runtime capabilities.
10. Trace whether there is an existing generic registry for agents/tools and whether teams can already create, update, deploy, share and invoke them via REST.

## 9. Source index (this batch)

| Image | Material captured |
|---|---|
| 1 `IMG_CB36BB15...jpeg` | Execution models; sequential flow implementation; flow metadata. |
| 2 `IMG_C0440331...jpeg` | Existing sequential, batch, Step Functions, subagent and internal parallelism. |
| 3 `IMG_BB7D9B8D...jpeg` | Missing execution features; documentation drift; possible `agent_id` defect. |
| 4 `IMG_7C373B22...jpeg` | Strands Harness features and initial applicability assessment. |
| 5 `IMG_613AAD06...jpeg` | Harness adoption risks and application-level fit. |
| 6 `IMG_E859FC97...jpeg` | Harness SDK vs Harness; Graph/Swarm and agent-as-tool mapping. |
| 7 `IMG_C9D547F2...jpeg` | SDK options and caveats: joins, dynamic fan-out, durability and versions. |
| 8 `IMG_D343391F...jpeg` | Skills definition, loading semantics and current long prompts. |
| 9 `IMG_D7F3E951...jpeg` | Skills fit, proposed skill registry and reuse opportunities. |

## 10. Change log

- **v0.1, Dec 4, 2026:** Created from screenshots 1–9. Captured reported execution models, Strands Harness/SDK comparisons, skills and open validation questions. No repo code independently checked.


---

# Batch 2: Holistic VenAI platform architecture and reusability (screenshots 10–15)

**Evidence class:** Copilot-reported static repository inspection. This is a newly captured *reported architecture inventory*, not independent verification of deployed systems. The source itself says the frontend is not included in the inspected repository. Counts and implementation descriptions may reflect the checkout Copilot inspected.

## 11. Overall platform structure

**Copilot's top-level assessment (opinion):** The backend already has a substantial control plane and cross-cutting services, whereas the execution layer is fragmented among application-specific implementations. Copilot describes new-app integration as hand-wired across approximately eight places. This is an architectural assessment, not a benchmark.

**Reported layers and components:**

| Layer | Reported details |
|---|---|
| Clients and triggers | VenAI UI, external/guest apps, S3/EventBridge/SQS triggers; frontend not in repository under review. |
| Ingress and routing | Entra authorization plus Cedar/AVP authorizer; `venai_app_router.py` with `FUNC_MAP` (~224 routes); `eval_router.py` and `data_synthesis_router` as merged subrouters. Request chain reportedly parses identity, uses `access_resolver`, establishes data scope, checks DR authority (`is_authoritative`), stamps retention, saves request, executes, finalizes/history. Async mechanisms include Lambda handoff, S3 event transform, K8s poll/drain. |
| Control plane | `app/api_models` (~57 modules). Config resources include flows, Strands agents, agents, prompts, guardrails, LangGraph workflow metadata, apps config, applications, assessment/question sets, UI config and vectorstores. Also invocation/jobs/history/telemetry, human review, access/governance, releases, documentation, DR, inference profiles, guest-app APIs, export/import. |
| Runtime | Seven reported pathways: generic flow engine; Strands agent builder; AppRunner; FundIntel Step Functions; K8s universal worker; batch orchestration; bespoke app pipelines. See next section. |
| Shared services | `gen_ai/` guardrails, agent invoker, parser, splitting, batch and HITL; `helper/` prompt safety, tool manifest, audit, retention and TTL; `inference_profiles/`; AWS integration helpers and notifications; publisher/queue. |
| Persistence | DynamoDB via Pydantic-like `dyntastic` models (~97 model files, according to Copilot); Aurora/RDS for FundIntel through `dbrave`. Specific resources listed below. |
| Evaluations | `app/evaluation` (~157 files): dataset/evaluator/experiment/run/schedule/promotion APIs, run orchestrator and invokers, contextual prompt/tool/model overrides, per-app evaluation adapters, optimizer and K8s worker. |
| Infrastructure | `template.yaml` reported to define SAM resources (6 Lambdas, 2 state machines, SQS, EventBridge, 23 alarms, 6 dashboards); nested stacks, Kubernetes CRD/operator/workers, three Dockerfiles, migrations and support Lambdas. Counts require repository verification. |

### Runtime paths reported in the architecture map

| Execution system | Reported entrypoint / shape | Scope or caveat |
|---|---|---|
| A. Generic flow | `flow_builder.ComponentManager` → `seq_orch.execute_flows` | List of `function`, `bedrock_agent`, `strands_agent` plus guardrail wrapping; sequential per invocation. |
| B. Strands agents | `strands_agent_builder` | Agents, tools resolved by dotted Python path, agents-as-tools, evaluation overrides. |
| C. AppRunner | `orchestration/app_runner.py: run(input, ctx) → RunResult` | Used for production/evaluation by apps implementing a runner contract. |
| D. Step Functions | `fundintel-v2` | Map/Parallel/Choice; app-specific rather than generic. |
| E. K8s universal worker | `universal_worker_registry` (7 actions), `worker_runtime/`, operator | Queue-based app-specific worker actions. |
| F. Batch | `batch_orch`, `invoke_management`, `_dispatch_with_limit`, EventBridge | Parallel across inputs/documents. |
| G. Bespoke app pipelines | `deep_lens`, `data_refinery`, `veera`, `data_synthesizer` | Application-owned planning/scoring/validation rather than uniform flow execution. |

### Reported state/resources

- **Configuration:** `FlowModel`, `StrandsAgentModel`, `AgentModel`, `PromptTemplateModel`, `GuardrailModel`, `LangGraphWorkflowModel`, `McpServerModel`, `VectorstoreModel`, `AppsConfigModel`.
- **Runtime:** `RequestResponse`, `Invocation`, `ExecutionHistory`, `OrchestrationPipe`, batch and job models, `CostLedger`.
- **Human review:** per-app models/handlers for Deep Lens, FundIntel, IntelliDoc Strands, Resume Insight, Veera, Data Refinery, Data Synthesizer.
- **Governance:** Cedar policies, `ResourceAccess`, retention, audit, release, DR and notification resources.
- **Shared model pattern:** `VenAIDynamoModel` → `DataScopedModel` reportedly implements default-deny group scoping and `history_scoped` behavior. Verify enforcement on all endpoints, nested tools and new SDK routes before treating as a security guarantee.

## 12. Reuse maturity: reported platform capabilities

| Capability | Copilot's reported reuse status | Relevant code or contract |
|---|---|---|
| Identity, authorization, data scoping | Generally reusable; individual apps can add `access/scope.py` by convention | `authorizer/`, `access_resolver`, `data_scoped_model` |
| Request/invocation tracking, history, audit, retention | Generally reusable | Router, `InvocationModel`, `audit_decorator` |
| Cost and agent metrics | Generally reusable | `cost_ledger`, `agent_metrics` (EMF), `bedrock_pricing` |
| Guardrails and prompt-injection wrapping | Reusable modules, but **reported opt-in per app** | `gen_ai/guardrails`, `prompt_safety` |
| App-specific inference/model profile selection | Reusable | `AppsConfigModel`, `inference_profiles/` |
| Flow definitions and step building | Partially reusable; runtime remains sequential | `FlowModel`, `flow_builder` |
| Agent definitions and tool selection | Reusable in present configuration, with dotted-path tool loading | `StrandsAgentModel` |
| Prompt versioning | Partial; some prompts are long Python constants outside registry | `PromptTemplateModel`, `prompt_management` |
| Evaluations | Partial; requires an app runner, evaluation adapter and HITL source | `app/evaluation`, `eval_agent_override` |
| HITL | High-friction, app-specific registry/models/handlers/front-end drawer; generic external HITL fallback reported | `gen_ai/hitl.py`, `ExternalHitlModel` |
| Batch/K8s | Partly reusable; new worker actions require source edits and deploy | `invoke_management`, `universal_worker_registry` |
| External/guest apps | Reusable APIs, reported as forward-looking design | model gateway, external invocation/HITL/telemetry, MCP catalog |
| Release, DR, docs, notifications | Broadly platform-level | `release/`, `dr/`, `notifications/` |

**Interpretation:** The platform already has many primitives a managed-agent SDK would need. The missing capability is not necessarily a new agent framework; it is a stable self-service application and agent packaging, lifecycle, registration, execution and enforcement contract.

## 13. Application archetypes and onboarding work

| App archetype | Reported applications | Reported execution pattern |
|---|---|---|
| Linear flow | `intellidoc_strands`, `accelerator_builder`, `resume_insight` (partly) | `FlowModel` with `function` steps that may call Strands agents. |
| Step Functions | `fundintel` | `Map` + `Parallel` + `Choice`; K8s worker loop; own runner override. |
| Multi-agent in code | `veera` | Six framework agents in a hand-written `ThreadPoolExecutor`; bespoke `run_2`. |
| Pipeline/ports/adapters | `deep_lens` | `pipeline/` with ports, sinks, guardrail, verification, grounding. |
| Interactive planner/sandbox | `data_refinery` | Planning agents, sandbox, control-plane service version/HITL loop; own runner for evaluation. |
| Data-generation pipeline | `data_synthesizer` | Prompt + criteria → model → validate → target-app pipelines. |
| Guest apps | Apps outside monorepo | Model gateway, telemetry, invocation and HITL APIs; VenAI backend may not run them. |

**Copilot's reported new-app integration checklist:**
1. Create `app/apps/<id>/` and `setup.py` to seed `AppsConfigModel` and `FlowModel`.
2. Add route entries to `FUNC_MAP` in a reported ~115 KB router and an action mapping.
3. Write `app_runner.py` and `eval_adapter.py` following naming conventions.
4. For HITL, implement model/CRUD handlers, `HitlApplicationRegistry`, evaluation `HitlSource`/`HITL_REGISTRY`, and UI drawer.
5. For K8s, update `universal_worker_registry` and `worker_runtime/registry.py`.
6. For Step Functions, modify shared `stepfunctions.yaml` (noted FundIntel specificity).
7. Wire prompts, guardrails, prompt safety, metrics and costs individually.
8. Release through the repository's common release train.

This is a reported typical checklist, not proof that every app requires all eight steps.

## 14. Gaps, risks and possible refactoring directions

**Copilot-reported architectural pain points:**

- **Router:** ~224 hand-written route entries in one ~115 KB file; new routes require editing the shared router.
- **Registration:** HITL registries, evaluation HITL sources, worker actions, and evaluation adapters are separate and not generated from one app manifest.
- **Execution mismatch:** generic flows are linear; branching, joins, retries and fan-out live in specific applications or Step Functions. UI metadata such as `execution_pattern`, `condition` and `max_concurrency` is reportedly not enforced.
- **Agent composition:** agents-as-tools reportedly use string templates and `exec`; multi-agent scheduling is custom. This warrants security and maintainability review.
- **Prompt management:** mixed DynamoDB templates and hard-coded Python strings; the latter may bypass prompt versioning and evaluation override mechanisms.
- **Evaluation isolation:** per-app adapters and runners; Copilot reports notes that some IntelliDoc evaluation runs still write DynamoDB, requiring actual side-effect testing.
- **Developer workflow:** missing a first-class app manifest and scaffolding, despite existing `.github/skills` contributor automation.
- **Docs drift:** some documentation describes parallel/LangGraph support that is not demonstrated by the inspected flow path.

**Directions Copilot proposed (not implemented features):**

| Proposal | Intended benefit | Existing foundation to investigate |
|---|---|---|
| Unified app manifest declaring routes, agent/flow definitions, HITL schema, workers, eval adapter, permissions | Reduce multi-file wiring; enable scaffolding and validation | `AppRunner` convention, router `merge_sub_routers` |
| Route auto-discovery per app | Reduce shared `FUNC_MAP` maintenance | `data_synthesis_router` as a reported example |
| Generic HITL payload + presentation schema | Avoid bespoke model/handler/UI for most cases | `ExternalHitlModel` |
| Declarative run specification with steps, parallel/map/branch and policies | Close gap between flow metadata and execution; backend could target Lambda, K8s, Step Functions | `FlowModel`, Strands Graph, existing Step Functions |
| Safer Strands agent runtime layer | Replace dynamic generated agent-as-tool code; add limits, structured outputs, cancellation, optional skills | `strands_agent_builder` |
| Unified prompt and skill registry | Version, evaluate and reuse instructions across applications | `PromptTemplateModel`, eval overrides |
| External/guest integration as a first-class path | Allow independent application repositories while retaining VenAI gateway/governance | Existing `external-*` APIs |
| `venai-sdk` + templates/cookiecutter | Enable developer-facing agent and app lifecycle without editing central backend | `.github/skills`, `setup.py`, route and runner conventions |
| Evaluation-as-contract | Require side-effect-free runner and evaluation adapter for every published app | Current `eval_adapter` convention |

**Copilot suggested order:** app manifest, then a run-spec/agent layer, then broader guest-app integration. It judged the run-spec executor the largest engineering change. This is one proposal to compare with a separate managed-agent control plane, not a committed roadmap.

## 15. Updated design interpretation for VenAI

The new evidence suggests **two distinct developer offerings**, which could coexist under one VenAI SDK:

1. **VenAI-hosted managed agents and workflows:** Team publishes a config (with approved models/tools/prompts/skills), VenAI instantiates and executes Strands agents and durable workflows on its own existing infrastructure, and owns governance throughout. Build on the current agent/flow/control-plane models rather than duplicating them.
2. **VenAI-integrated external apps:** Team hosts application-specific orchestration in another repository/runtime, but authenticates with VenAI and consumes its model gateway, reusable agents/tools, invocation tracking, HITL, evaluation and telemetry. Define clearly which VenAI guarantees can apply to externally executed behavior; do not imply mandatory runtime guardrails when execution never crosses a VenAI enforcement point.

A **third, incremental option** is a declarative *app manifest* and scaffolding layer over the current app structure, preserving bespoke runners where needed. That could reduce onboarding cost before VenAI offers completely self-service managed-agent execution.

### Priority next questions for Copilot

1. List the exact create/get/update/delete routes and permission checks for `StrandsAgentModel`, `FlowModel`, `PromptTemplateModel`, and app configuration. Which operations can be used without a central-code deployment?
2. Trace one complete direct agent invocation, flow invocation, external app invocation, and K8s job. Show precisely where guardrails, identity/data scoping, audit, cost, and evaluation hooks execute.
3. Describe `AppRunner` interfaces and their real usage: `run(input, ctx) → RunResult`, streaming, async jobs, cancellation, context preservation, and side effects.
4. Show how `eval_agent_override` swaps prompt/tools/model and whether policy-enforced tool/model restrictions can be bypassed.
5. Inventory `external-*` APIs, MCP catalog, model gateway, external telemetry, and HITL. Which features actually work for apps in separate repos and how is authorization enforced?
6. Demonstrate the existing route auto-merge behavior in `data_synthesis_router`; establish whether app-manifest registration can be added incrementally.
7. List exact persisted resources, partition/sort keys, TTL, transactional updates, versioning, tenant/group boundaries, deployment lifecycle and run-state recovery behavior.
8. Identify any uses of dynamic `exec` or dotted imports in tool/subagent construction. Check if user-controlled config reaches them, and what allowlisting/validation is enforced.
9. Test evaluation side effects. In particular, determine whether an IntelliDoc evaluation writes production state and how to isolate evaluation runs.
10. Confirm repository release/build/deployment boundaries. Can agents and approved remote tools be published without a monorepo deploy?

## 16. Batch 2 source index

| Screenshot | Contents |
|---|---|
| 10 `IMG_B0DF28D2...jpeg` | Copilot's overall architecture assessment; client/ingress/control-plane architecture map. |
| 11 `IMG_A76074EF...jpeg` | Runtime/shared-services/state/evaluation/infrastructure architecture map. |
| 12 `IMG_E3DBBDCF...jpeg` | Cross-cutting service reuse table. |
| 13 `IMG_BDC876FE...jpeg` | App archetypes; reported eight-step new-app onboarding. |
| 14 `IMG_6B803F93...jpeg` | Pain points and initial architecture directions. |
| 15 `IMG_4B5BDB12...jpeg` | Architecture directions, suggested ordering and next steps. |

## 17. Change log update

- **v0.2, Dec 4, 2026:** Added screenshots 10–15. Captured holistic control plane, seven runtime paths, cross-cutting services, app archetypes, onboarding friction, architectural gaps and candidate directions. All code observations remain Copilot-reported and unverified against repository checkout.

---

# Batch 3: Google ADK comparison, proposed VenAI SDK and illustrative contracts (screenshots 16–26)

**Version 0.3 addendum, 4 December 2026.** **Evidence classes:** `SC` = captured Copilot screenshot (reported code inspection or proposed design); `WEB` = independently verified external public documentation; `DESIGN` = new VenAI architectural proposal, not implemented or tested. All filenames below represent paths or names cited by Copilot. The repository itself has not been inspected in this update. **Policy constraint:** VenAI operates its own agent management and execution platform; do not use AWS AgentCore Managed Harness/Runtime or equivalent managed hosting as its foundation. Ordinary AWS infrastructure and self-hosted open-source components remain possible.

## 17. Executive synthesis for the next VenAI design iteration

**Reported current state (SC):** VenAI already has reusable identity/authorization (Entra, Cedar/AVP), group/data scoping, inference profiles, guardrail helpers, audit/metrics/cost, DynamoDB configuration, evaluation datasets and promotion, guest-app endpoints, batch workers, some HITL, Strands agents and heterogeneous app-specific workflows. Copilot did not find a general hosted-platform Python client SDK in the backend repo. That is a repository-scoped negative observation, not proof no SDK exists elsewhere.

**External verification (WEB):** Google ADK is an open-source agent framework with declarative agent configuration, workflow/graph primitives, plugins, service abstractions, an API server, local developer tools and evaluation. Strands provides agent loops, hooks, a Graph API, agents-as-tools and related execution primitives. These are reusable *design patterns*, not a reason to replace VenAI's existing Strands implementation.

**Recommended direction (DESIGN):** Establish stable platform contracts and enforcement first; provide three deliberate developer experiences: (a) **consume** registered VenAI agents, tools and workflows remotely, (b) **compose** new agents/workflows using approved capabilities by YAML or Python builder, and (c) **extend** the platform by publishing reviewed tools, skills and external/guest applications. Keep agent orchestration separate from durable cross-step workflow orchestration. Make evaluation, access scope and guardrails server-owned, not optional developer callback registration.

**Highest-priority product insight:** The proposed SDK is more than `Agent(...)`. It is a resource management and capability distribution system with managed identities, versions, releases, discovery, execution, audit, budgets and revocation. Think S3/Boto3's resource-oriented *developer experience*, not an S3-equivalent security model.

## 18. Captured Google ADK assessment (SC) and web verification (WEB)

Copilot's screenshots compare ADK to VenAI across agent authoring, YAML configuration, graph execution, conditional/parallel edges, retries/timeouts, resumability, human input, collaborating agents, application containers, plugin callbacks, service backends, local tools, A2A/MCP, context management, and evaluation. Copilot's conclusion is **borrow ideas rather than adopt the entire Google framework**. The following table records whether a representative *capability family* is publicly supported, not whether the precise screenshot syntax is valid in every release.

| Idea from ADK | External verification and source | VenAI implication / confidence |
|---|---|---|
| Declarative agent definition | ADK's official Agent Config page documents file-based configuration and known limitations: https://adk.dev/agents/config/ | **DESIGN:** Define VenAI-owned `agent.yaml` + JSON Schema, mapping to `StrandsAgentModel`. Confirmed ADK pattern; VenAI schema is invented. |
| Graph workflows and typed data | ADK graph and data-handling docs: https://adk.dev/graphs/ and https://adk.dev/graphs/data-handling/ | **DESIGN:** A real run-spec executor with typed nodes, edges, routing, fan-out and joins could fix the reported metadata/runtime mismatch. Do not assume Strands Graph implements durable distributed Map. |
| Retry, timeout and dynamic flow control | Official ADK pages: https://adk.dev/graphs/retry/ and https://adk.dev/graphs/dynamic/ | **DESIGN:** add enforceable per-node retry, timeout and failure policy. Guard against retrying non-idempotent writes. |
| Plugins and hooks | ADK: https://adk.dev/plugins/ ; Strands: https://strandsagents.com/docs/user-guide/sdk/agents/hooks/ | **DESIGN:** mandatory VenAI execution middleware and trusted policy enforcement; callbacks alone are not a security boundary. |
| App/runtime/service structure | ADK service registration: https://adk.dev/agents/service-registration/ ; API server: https://adk.dev/runtime/api-server/ | **DESIGN:** separate SDK/API facade, application registration and pluggable storage adapters. ADK's dev API server is not automatically a multi-tenant hosted control plane. |
| Evaluation | ADK criteria: https://adk.dev/evaluate/criteria/ | **DESIGN:** preserve VenAI evaluations; add trajectory and policy regression tests, reproducible runs, mandatory promotion gates. |
| Framework-agnostic protocols | MCP SDK: https://py.sdk.modelcontextprotocol.io/v1/ ; A2A: https://a2a-protocol.org/latest/specification/ | **DESIGN:** use MCP for tools/resources/prompts, A2A later for agent-to-agent interoperability. Neither protocol replaces agent lifecycle/tenant authorization. |
| Strands Graph | Official docs: https://strandsagents.com/docs/user-guide/sdk/multi-agent/graph/ | **DESIGN:** prototype in-process graphs only after testing compatibility with VenAI's reportedly pinned `strands-agents~=1.8.0`; current docs describe newer releases. |

**Verified nuance:** The current public documentation contains Graph, Human Input, Retry and Dynamic Workflow sections under ADK 2.0. Feature availability, API shape and language coverage are version-specific, so the screenshots' one-line examples should not be treated as ready-to-run code. The open-source Python project is Apache-2.0: https://github.com/google/adk-python. The screenshot claim of an exact Python GA date was not independently confirmed in this update and is intentionally not restated as fact.

**Security nuance:** ADK plugin callbacks and Strands hooks are good instrumentation/enforcement *integration points* within a trusted runtime, but authorization must also be enforced at independent, non-bypassable boundaries: API gateway, model broker, tool broker, data access, and deployment promotion. Never allow an agent-defined plugin list to disable required controls.

## 19. Full capture of Copilot's proposed VenAI SDK package (SC, proposal only)

The captured proposal splits a prospective `venai-sdk` into three namespaces:

| Proposed namespace | Captured intent | Design qualification |
|---|---|---|
| `venai.client` | Remote hosted-platform consumption: `VenAI(env, auth).apps / .agents / .flows / .prompts / .eval / .hitl / .jobs`, agent invocation sync/async/batch/stream, job status/wait, HITL submission | No proof these methods exist today; define OpenAPI/permissions/serialization contracts first. |
| `venai.build` | Local/declarative composition: `Agent`, `Workflow`, `@tool`, `@node`, `HumanInput`, `Map`, `RetryConfig`, `App(manifest)`, `push` | Thin builder compiler should produce reviewed platform specs, not arbitrary trusted runtime code. |
| `venai.runtime` | Execution adapters for local or platform hosting; standard plugins for guardrails, prompt safety, cost, metrics and auth; session/artifact/HITL stores; model gateway; guest telemetry | Do not equate an external app's voluntary SDK wrappers with enforceable centralized governance. Remote or self-hosted guest runtimes need contractually mandatory gateway/tool access and explicit trust boundaries. |

**Proposed CLI commands from screenshots (NOT implemented):** `venai init`, `venai run`, `venai web`, `venai eval`, `venai push`, `venai promote`, `venai invoke`, `venai logs`, `venai jobs`. The illustration suggests consistent spec semantics across local evaluation, Lambda, K8s and a graph node. This is an aspirational portability target and requires environment abstraction, version pinning and behavioral parity tests.

**Proposed resource experience (DESIGN):**

```python
from venai.client import VenAI

client = VenAI(environment="dev")
agent = client.agents.get("intellidoc_file_agent", version=12)
run = client.agents.invoke(agent.id, input={"s3_path": "s3://approved-input/contract.pdf"})

# Separate authorized resource management capabilities:
draft = client.agents.create(spec="agent.yaml")
client.agents.evaluate(draft.id, suite="intellidoc_golden_v3")
client.agents.promote(draft.id, version=draft.version)  # server checks mandatory gates
```

**Important:** The code above is a design sketch. The screenshot example uses an explicit version (`agent@12`), asynchronous batch `.wait()`, `.hitl.list/.submit`, and `eval.run`; all should be represented in API design, not assumed implemented.

## 20. Proposed contract examples captured in screenshots (SC, no code changes)

### `agent.yaml` intent

The screenshot's agent definition maps selected fields to existing reported `StrandsAgentModel` concepts: `agent_id`, `version_id`, `prompt`, `tools`, `llm_id`, `llm_params` and `active`. It introduces *new, unimplemented* concepts: skills, explicit agent-as-agent references, independent JSON output schema, limits, untrusted inputs and an evaluation promotion gate.

```yaml
# Proposed specification, not a current VenAI schema
agent_id: intellidoc_file_agent
version: 12
model_profile: venai-balanced  # prefer platform-managed alias, not arbitrary model ID
instruction: ./instructions/core.md
skills:
  - termination-date-logic
  - reset-schedule
  - business-day-adjustment
tools:
  - venai.document.read
  - venai.calendar.lookup
sub_agents:
  - agent: intellidoc_reset_schedule_agent
    mode: single_turn
output_schema: ./schemas/contract_terms.json
limits:
  max_turns: 12
  timeout_s: 240
risk_controls:
  untrusted_inputs: [document_text]
evaluation:
  suite: intellidoc_golden_v3
```

Use server-resolved *registered* capability IDs/version constraints rather than importable dotted paths in the public spec. The screenshot specifically showed dotted Python tool names, but promoting those directly to an untrusted multi-team input could become an arbitrary-code-import risk. The loader should reject unsupported fields rather than silently ignore them.

### `flow.yaml` intent

The screenshots contrast a real sequential IntelliDoc flow (`main.extract_text`, `main.callAgent`, `main.json_format`, `main.validate_response`, `main.save_response`) with a proposed graph spec that adds `split_sections`, per-section `map` agent execution, merge, validate, conditional review, generic human input, then save. This is **a proposed redesign**, not a current flow implementation.

**Important graph semantics:** typed inputs/outputs, explicit fan-out and fan-in aggregation, concurrency bounds, retries, timeouts, idempotency, deterministic branch routing, checkpointing at completed nodes, resumability after HITL, and version pinning are all platform responsibilities. Define whether a join waits for *all* upstream nodes; do not infer that from a framework's default edge behavior.

### `app.yaml` intent

Copilot proposes a per-app manifest holding `app_id`, owner, hosting mode (`platform`/`external`), routes, flows, agent and prompt bundles, skills, application configuration, HITL schema/display, worker actions, access-scope rules, and evaluation adapter/runner. It would replace updates to shared `FUNC_MAP`, multiple HITL registries and worker action lists for every new app. Keep deployment-specific fields optional, and avoid accepting executable arbitrary module names from untrusted manifests without a signed/reviewed package process.

### Plugin, skill and CLI examples in the final screenshot

The final image supplies a `TenantGuard(Plugin)` sketch with `before_tool` denying tools absent from `ctx.app.allowed_tools` and `after_model` recording usage to `ctx.cost.record(resp.usage)`. **This is proposed pseudo-code**, and neither these hook signatures nor `ctx.deny()` have been verified as existing APIs. An actual enforcement layer must be **bound into the VenAI trusted execution runtime**, with independent tool-broker/data-layer checks. It must also handle tool arguments and scoped resources, not just tool names; protect logs against sensitive data exposure; and record cost even on failures or cancelled streams.

The final image also sketches a `skills/termination-date-logic/SKILL.md` frontmatter file and a CLI journey:

```text
venai init app intellidoc_strands --template flow-with-hitl
venai run flows/intellidoc_strands_flow.yaml --input sample.json --local
venai eval agents/intellidoc_file_agent.yaml --dataset golden_v3
venai push .
venai promote agent intellidoc_file_agent --version 13
venai invoke intellidoc_strands --s3 s3://approved-input/contract.pdf --wait
```

**Design questions preserved from Copilot:** Should `push` use the platform API for Cedar and audit, or write DynamoDB directly? **Recommendation:** require the API. Should bounded `Map` run in-process or compile to a durable workflow? **Recommendation:** support distinct execution profiles by job duration and durability requirements, not one universal engine. Should skills be authored in Git and synced to DynamoDB or edited in the UI? **Recommendation:** enable both with one versioned, reviewed canonical artifact and provenance metadata.

## 21. VenAI architecture options and decisions (DESIGN)

| Architecture pattern | Strengths | Risks and prerequisite |
|---|---|---|
| A. Thin SDK over current API | Fastest value, reuses auth/audit/eval, minimal execution change | Existing routes may be app-specific; API must expose stable resource contracts and policy gates. |
| B. Declarative agent factory + control-plane registry | Gives teams self-service creation, config and versioning without Strands knowledge | Requires capability registry, schema validation, agent lifecycle, isolation and immutable builds. |
| C. Reusable run-spec / graph workflow engine | Addresses real parallel/conditional/Map/review gap and metadata drift | Largest runtime change; durable state, joins, retries and failover demand explicit design. |
| D. MCP-centered capability catalog | Remote tools and tool discovery across teams; interoperable standards | MCP is not a trusted permission boundary or an agent registry by itself; secure tool gateway and scoped identities required. |
| E. Guest-app SDK and adapter | Allows independently deployed apps using VenAI model/eval/audit services | Governance guarantees differ from platform-hosted agents. Explicitly mark trust level and require managed gateways for critical policies. |
| F. Full migration to Google ADK | Rich framework primitives and developer experience | Replaces Strands and increases operational/migration risk. **Not recommended as default**; borrow patterns instead. |

**Recommended staged approach:** A → B → optional D/E → C, with cross-cutting server-side policy enforcement throughout. A and B can be developed without waiting for a new graph engine. Advance C only after specifying concrete workflow requirements from FundIntel, IntelliDoc, Veera and Data Refinery.

## 22. Detailed cross-cutting design requirements (DESIGN)

1. **Resource taxonomy:** agents, tools, skills, prompts, workflows, applications, sessions, runs, artifacts, evaluations, releases, access grants. Every object must have stable ID, workspace/owner, visibility, immutable version where appropriate, author, provenance and audit trail.
2. **Registry and lifecycle:** draft → validated → evaluated → approved → staged → active → deprecated → retired. Separate immutable configuration version from mutable deployment alias; enforce safe rollback and reference integrity.
3. **Tool contribution model:** (a) reuse approved platform tool, (b) publish a reviewed tool implemented as a signed internal Python package, (c) publish an approved remote HTTP/MCP server, (d) expose existing VenAI agent as a tool. Each tool declares schema, side-effect classification, authorization policy, timeout, rate limit, secret needs, network access and version.
4. **Trusted execution:** server resolves approved inference profile, tool versions, agent ownership, data scopes, evaluation/release status and cost quota. Refuse arbitrary executable imports, raw model endpoint overrides and disabled guardrails from untrusted specs. Apply authz again when tools touch resources.
5. **State and durability:** use DynamoDB for registry/run metadata and optimistic state transitions; S3 for larger input/output artifacts, immutable specs, evaluation evidence and trace exports. Queue workers for long runs. Keep explicit idempotency keys and checkpoint/heartbeat semantics; do not assume in-process Graph recovers after worker termination.
6. **Prompt and skill registry:** one versioned model for instructions, templates, examples and skills, with static safety rules always loaded and task-specific instructions loaded intentionally. `SKILL.md` may include helpful guidance but **is not itself a permission policy**.
7. **Observability and evaluation:** correlate app/workspace/agent version, run ID, session ID, tool calls, model profile, token usage, estimated cost, latency, evaluation suite, policy decisions, HITL and failure reasons. Record side effects for safe replay of evaluation workloads.
8. **User experiences:** `venai agents list/get/invoke`; create an agent from YAML or builder; discover and register tool; compose an agent as a tool or workflow node; evaluate and promote; review a HITL request; monitor, cancel and retry a run.
9. **Multi-tenancy:** separate resource discovery permission from invocation and data permission. Cross-team sharing must not inherit the creator's broader data grants. Include secrets isolation, artifact authorization and per-invocation scope narrowing.
10. **Testing:** contract tests for SDK/API parity, local-vs-hosted deterministic behavior, concurrency/join correctness, idempotent retry, cancel and resume, fail-closed tool restrictions, prompt injection and malicious skill content, data leakage, tenant escalation and promotion gate bypass.

## 23. Priority plan and proof-of-concept boundaries (DESIGN)

| Phase | Deliverable | Evidence of success |
|---|---|---|
| P0: repository truth | Verify `strands-agents` pin, actual control-plane routes, guardrail invocation, existing external app APIs, Strands Graph support; runnable baseline traces | An annotated call graph and tests showing where policy is mandatory vs app opt-in. |
| P1: resource contracts | Versioned JSON schemas for agent/tool/skill/app; resource identity and lifecycle; FastAPI endpoints; `venai.client` SDK and CLI list/get/invoke | Existing agent is discoverable/invokable by an external team with correct scopes; rejected calls audit properly. |
| P2: create and contribute | `agents.create/update/evaluate/promote`, reviewed tool registration, prompt/skill versions, manifest-driven app registration | A second team publishes a new approved agent/tool without modifying shared router source. |
| P3: local dev parity | `venai init/run/eval/push`, in-memory service adapters, test doubles, trace viewer | Same spec works locally and on VenAI-hosted worker; mandatory server checks can't be bypassed by local build flags. |
| P4: orchestration | Trial graph/run-spec with parallel/map/branch/join/retry/HITL and durable checkpoints | Kill worker mid-run; resume without duplicate side-effecting tool writes; compare with current FundIntel orchestration. |
| P5: interoperability | Catalog-backed MCP exposure; optional A2A discovery and delegated agent tasks | Another internal app safely uses a published VenAI tool/agent without learning internal Python module paths. |

## 24. External sources reviewed, 4 December 2026 (WEB)

Primary sources, selected for platform-relevant capabilities:

- Google ADK Agent Config: https://adk.dev/agents/config/
- Google ADK Graph Workflows: https://adk.dev/graphs/
- Google ADK Graph Data Handling: https://adk.dev/graphs/data-handling/
- Google ADK Retries and Timeouts: https://adk.dev/graphs/retry/
- Google ADK Dynamic Workflows: https://adk.dev/graphs/dynamic/
- Google ADK Plugins: https://adk.dev/plugins/
- Google ADK Service Registration: https://adk.dev/agents/service-registration/
- Google ADK API Server: https://adk.dev/runtime/api-server/
- Google ADK Evaluation Criteria: https://adk.dev/evaluate/criteria/
- Google ADK Python repository and Apache-2.0 license: https://github.com/google/adk-python
- Strands Harness SDK: https://strandsagents.com/docs/user-guide/sdk/
- Strands Graph: https://strandsagents.com/docs/user-guide/sdk/multi-agent/graph/
- Strands Hooks: https://strandsagents.com/docs/user-guide/sdk/agents/hooks/
- MCP Python SDK: https://py.sdk.modelcontextprotocol.io/v1/
- A2A official specification: https://a2a-protocol.org/latest/specification/

**Research limitations:** External links verify framework capabilities, not the VenAI repository or its deployments. Specific ADK v2.0 API syntax, exact GA dates, cross-language feature parity, the suggested plugin hook signatures, and Strands features in `strands-agents~=1.8.0` were not verified by executing dependency-pinned example code. These remain implementation verification tasks.

## 25. Screenshot source index for this batch (16–26)

| Screen | File | Subject |
|---|---|---|
| 16 | `IMG_356F8463...jpeg` | ADK framework overview and feature comparison, agent config, graph, retries, human input. |
| 17 | `IMG_E7E50D2C...jpeg` | ADK collaboration, plugins, services, eval, developer tools, MCP/A2A, context and resume. |
| 18 | `IMG_23705A73...jpeg` | Prioritized adoption ideas: graph, retry, human input, config, manifest, plugins, service adapters, CLI. |
| 19 | `IMG_7BE3E950...jpeg` | Proposed `venai.client` / `venai.build` / `venai.runtime` SDK split and CLI. |
| 20 | `IMG_7E5920A6...jpeg` | Features differentiating VenAI SDK, build order, risks, configuration draft preface. |
| 21 | `IMG_8B31EB10...jpeg` | Proposed `agent.yaml` for IntelliDoc; skills, subagent, guardrail and evaluation gate. |
| 22 | `IMG_32C009E4...jpeg` | Actual linear flow example vs proposed declarative graph `flow.yaml`. |
| 23 | `IMG_71A4C709...jpeg` | Illustrative `venai.build` Python workflow builder and start of app manifest. |
| 24 | `IMG_4AE9F395...jpeg` | Proposed `app.yaml`: routes, resources, config, HITL, workers, access and eval. |
| 25 | `IMG_6FB3A7D7...jpeg` | Proposed `venai.client` use cases, guest runtime, plugin introduction. |
| 26 | `IMG_C5CF618D...jpeg` | Proposed `TenantGuard` plugin, versioned `SKILL.md`, CLI commands and decisions. |

## 26. Cumulative document history (through v0.3)

- **v0.1:** First nine screenshots, reported sequential flow engine and Strands/skills implications.
- **v0.2:** Added six architecture-inventory screenshots (15 total), control plane, applications, shared services and onboarding gaps.
- **v0.3:** Added eleven ADK comparison and proposed contract screenshots (26 total), external primary-source verification, SDK/agent/tool/workflow design alternatives, explicit proposal labels and POC plan. Earlier sections remain intact.

## 27. Agno / AgentOS landscape comparison, 10 screenshots (NEW, v0.4)

**Source type:** Ten new screenshots of a VenAI-repository Copilot discussion (screens 27–36). Copilot's characterization of *VenAI* is **reported repository analysis**, not independently tested. Agno-specific capabilities below have been independently checked against official documentation where indicated. Any `venai.*` or example JSON schemas in the images are **proposed APIs and schemas, not implemented VenAI interfaces**.

### 27.1 Why Agno is an especially relevant comparison

**Source-reported assessment:** Agno is a closer reference than a pure developer agent framework for the desired VenAI developer experience, because Agno combines an agent-building SDK, a self-hostable FastAPI runtime (AgentOS), REST interfaces, and a control-plane experience. VenAI already has a broad control plane and substantial enterprise capabilities; the missing opportunity is a consistent developer-facing resource and execution surface. Copilot explicitly recommends borrowing Agno's product surface and lifecycle patterns, **not replacing VenAI's own runtime**.

**Externally verified:** Agno's AgentOS can serve registered agents, teams, and workflows through a FastAPI application hosted by the developer. Its API includes runs and state management. Agno's upstream SDK is licensed under Apache-2.0. See official resources:

- Runtime: https://docs.agno.com/agent-os/overview
- API: https://docs.agno.com/agent-os/using-the-api
- API reference: https://docs.agno.com/reference-api/overview
- Agno repository/license: https://github.com/agno-agi/agno

**Architectural boundary:** Agno's own agent SDK and AgentOS runtime are not necessary dependencies for implementing these design ideas on top of Strands and existing AWS resources. VenAI can own its FastAPI service, DynamoDB schema, S3 artifacts, and workers.

### 27.2 Capability comparison: screenshot claims vs external verification vs potential VenAI design

| Theme | Agno feature and validation | Reported VenAI state | Proposed VenAI interpretation |
|---|---|---|---|
| Agent/team/workflow serving | **Verified:** AgentOS serves registered components over FastAPI and exposes run routes / REST API. | Central handwritten `FUNC_MAP` with ~224 routes, multiple per-app integration points. | Registration-driven generic `/agents/{id}/runs`, `/flows/{id}/runs` APIs, backed by VenAI auth/audit. |
| Component versioning | **Verified:** Studio and `/components` APIs include drafts, published versions, current pointers and promotion/rollback; published versions immutable. | `version_id` and `active='Y'` concepts already exist in separate models. | Unified immutable release versions and an atomic `current` pointer; do not equate legacy active flag with tested release lifecycle. |
| Workflow control | **Verified:** `Step`, `Steps`, `Parallel`, `Condition`, `Router`, `Loop` and nested patterns supported. CEL expressions documented for conditional logic. | Generic `execute_flows` sequential; richer orchestration exists elsewhere. | Introduce a distinct run-spec / graph executor or selectively extend the existing flow engine, with static validation. |
| HITL | **Verified:** Step-level pauses and `continue_run`, including human input and review patterns. | App-specific HITL records and separate handlers; general flows lack pause-state semantics. | Standard approval record, durable run pause, authorized resolution and resume. |
| Agents as teams | **Verified:** Agno teams and collaboration coordination exist, but exact cross-version semantics need POC. | Agents-as-tools, and hand-built per-app thread pools. | Describe reusable `Team` orchestration modes on top of Strands where needed, not indiscriminately in deterministic pipelines. |
| Tool approvals | **Partially verified:** Agno documents HITL and approval patterns; scope of generic administrative approval policies requires independent product/version testing. | No cross-app generic approval reported. | Separate execution authorization from human approval for side-effecting operations. |
| Auth | **Verified:** AgentOS offers JWT verification, scoped routes, user isolation, service-account integration. | Entra, Cedar/AVP, resource grants, data scoping already reported. | Retain VenAI auth; add service identities and named agent invocation permissions. |
| MCP / A2A | **Verified:** AgentOS documents configurable MCP and A2A surfaces; exact auth/deployment requirements must be tested. | Existing MCP catalog primarily consumes capabilities. | Expose approved VenAI agents/tools as scoped MCP tools; A2A only if actual cross-platform use case arises. |
| Scheduling | **Verified:** AgentOS offers scheduler APIs, cron, history and retries. | EventBridge-based schedules elsewhere. | Create an API/SDK resource over existing scheduling infrastructure; avoid duplicating scheduler engines. |
| Storage abstraction | **Verified:** AgentOS uses configured DBs for sessions and service data; screenshot's broad 'one DB interface' claim is not necessarily a one-to-one schema mapping. | Multiple DynamoDB models and per-app HITL stores. | Define internal repositories/interfaces for metadata, runs, sessions, checkpoints and artifacts, backed by DynamoDB/S3. |
| Evaluation | **Verified:** Agno `Case` evaluations, CI integration, and production hook-based evaluation exist. | VenAI already has datasets, experiment orchestration, promotion, optimization, per-app adapters. | Borrow ergonomics and trajectory/production sampling; preserve VenAI evaluation as authoritative gate. |
| Observability | **Verified:** AgentOS advertises traces, metrics and runtime views. | CloudWatch/EMF, execution history and cost ledger reported. | Unified trace tree with correlation by app, agent version, run, step, tool and tenant. |

Primary source links: https://docs.agno.com/workflows/building-workflows ; https://docs.agno.com/workflows/hitl/overview ; https://docs.agno.com/agent-os/studio/introduction ; https://docs.agno.com/agent-os/security/overview ; https://docs.agno.com/agent-os/scheduler/overview ; https://docs.agno.com/features/evaluation ; https://docs.agno.com/agent-os/studio/cel-expressions.

### 27.3 Agno's most useful contribution to VenAI: one registered resource, many consumption surfaces

**DESIGN (not implemented):** A `VenAIResource` registry could contain `kind` (`agent|tool|workflow|team|skill`), `name`, `owner`, `workspace`, `published_version`, `current_version`, `schema`, `permissions`, `runtime_backend`, and `evaluation_gate`. A resource's approved version can be exposed through several **adapters** rather than duplicative code: VenAI REST API, Python SDK, internal UI, asynchronous worker, MCP, and optional A2A. Consistent authorization, data scoping, inference profiles, guardrails, trace, and cost policy must be enforced in the trusted service execution path, not only documented in the SDK.

**Execution distinction:** Registering a resource does not mean it can execute without a compatible backend. For Strands agents, VenAI resolves the configuration and tools to the Strands factory. For deterministic flows, VenAI uses a workflow runner. For external applications, it brokers calls through the existing guest-app tier.

### 27.4 Reusable workflow primitives: two levels of execution

**Source-proposed schema:** Extend the current `FlowModel` with an optional `graph` or `run_spec` while retaining the existing sequential `steps` for backward compatibility. Support `step`, `parallel`, `map`, `condition`, `router`, `loop`, `human_review`, and possibly nested flows. Each node supports typed I/O, retry policy, timeout, max concurrency, and error behavior. Expressions can use a sandboxed safe expression language like CEL, rather than `eval` or arbitrary Python.

**Warning, not yet solved by diagram:** Parallel/map need explicit fan-in semantics, typed output merging, bounded concurrency, cancellation, error propagation, retries and exactly-once *effects* policies. DynamoDB persistence of a run snapshot is not equivalent to durable execution. Checkpoint and idempotency semantics must be specified, including what happens if a worker dies after a tool has written to an external system but before it checkpoints.

**Option selection:**

- **Incremental:** Implement `retry` / `timeout` on existing linear steps, then `condition` and `human_review`; preserve current apps.
- **Dedicated orchestration engine:** Write a VenAI run-spec interpreter backed by DynamoDB conditional writes, queue workers and S3 output snapshots. Highest control, highest engineering and correctness burden.
- **Reuse a mature workflow runner:** Consider self-hosted orchestration libraries/workers or existing Step Functions for genuinely long-lived, cross-service workflows. The requirement excludes *managed agent hosting* such as AgentCore, not ordinary AWS building blocks already present in VenAI; still evaluate lock-in and operations.
- **Strands Graph where fit:** Prefer for bounded in-process agent graphs if its actual pinned version supports required routing and topology. It is not a substitute for durable distributed run/approval lifecycle without extra infrastructure.

### 27.5 Human review, run lifecycle and durable resume

**Source-proposed REST shape** (illustrative, not active):

```text
POST /agents/{agent_id}/runs
POST /flows/{flow_id}/runs
GET  /runs/{run_id}
POST /runs/{run_id}/cancel
POST /runs/{run_id}/continue
GET  /approvals?status=pending
POST /approvals/{approval_id}/resolve
```

**Source-proposed statuses:** `RUNNING`, `PAUSED`, `COMPLETED`, `FAILED`, with the implementation also needing `QUEUED`, `CANCELLING`, `CANCELLED`, `TIMED_OUT` and an explicit terminal-state transition policy.

A generic approval record could include: `approval_id`, `run_id`, `resource_version`, `step_id`, `workspace_id`, `kind`, `state`, `payload_ref`, `display_schema`, `assignee_group`, `expires_at`, `on_timeout`, `on_reject`, `resolved_by`, `decision`, `audit_ref`, and `checkpoint_ref`. Source screenshots show a similar proposed DynamoDB model and an S3 run-state reference.

**Safer implementation requirement:** `continue` must reauthorize the caller, verify approval status and run version, conditionally transition the run using an optimistic lock/fencing token, and schedule only unresolved work. Never trust a client-supplied `assignee_group` or arbitrary S3 checkpoint path.

### 27.6 Component publication and release lifecycle

**Source-proposed:** Treat agents, flows, prompts, skills and tools consistently: create draft → validate spec/schema and ownership → evaluate against approved datasets → authorize/promote immutable version → update `current` pointer → invoke pinned version → rollback by moving pointer (without mutating history). Preserve existing `active/version_id` semantics through an explicit compatibility adapter. Never claim all components today share the same lifecycle.

**External support:** Agno documents immutable published component versions and `set current` rollback. See https://docs.agno.com/agent-os/studio/introduction and https://docs.agno.com/examples/agent-os/studio/registry-and-components.

**Design nuance:** Pin exact tool/skill/prompt/model profile versions inside a published agent snapshot so a promoted agent remains reproducible when underlying shared resources change. Authorization policy should remain capable of emergency revoke without republishing the agent.

### 27.7 Other screenshot-derived VenAI API and SDK ideas

**Client (`venai.client`)**: `client.agent(id).invoke(...)`; `client.flow(id).run(..., background=True)`; `run.refresh()`, `run.pending_approvals`, `run.continue_run()`, `.cancel()`, `.output`, `.cost_usd`, `.trace_url`; `client.eval.run(...)`, `client.schedules.create(...)`, `client.registry.list()`. These are *conceptual* SDK methods, not code verified to run.

**Builder (`venai.build`)**: `Workflow(Step, Parallel, Condition, Router, Loop, HumanReview)`, `Team(mode='route|broadcast|coordinate|tasks')`, `Registry(...)`, declarative manifests. Distinguish workflow composition from agent-level LLM tool orchestration. A source example maps Veera's six-framework thread pool to `Team(mode='broadcast')`; this is a potential design only, and behavioral equivalence has not been shown.

**Evaluation (`venai.eval`)**: code-first `Case(...)` with input, criteria, expected tool calls, custom evaluator, CI exit code; optional post-run production sampling. Store evaluation outputs in existing VenAI models rather than creating a competing evaluation data plane.

**Connectivity:** named scopes such as `agents:{id}:run`, service accounts for server-to-server integrations, `registry.publish`, and configurable MCP exposure. Keep central Entra/Cedar/data scoping. OAuth/service-account credential issuance and revocation are first-class platform obligations and not automatically implemented by SDK wrappers.

### 27.8 Revisions and corrections to the Copilot interpretations

1. **Not all runtime infrastructure should be copied.** Agno's AgentOS is a working FastAPI application, but VenAI already has Lambda/K8s, DynamoDB/S3, and existing enterprise authentication and evaluation. Replacing the runtime would increase migration risk and could fragment ownership.
2. **'Auto-generated endpoints' needs precision.** Official docs verify a generic API surface for registered agents, teams and workflows. It does not imply automatically generating arbitrary bespoke business routes or all VenAI applications without registering valid executables and data policies.
3. **'One registry' should mean unified discovery/metadata, not necessarily one DynamoDB table.** Separate indexes/backing records for assets, versions, runs, approvals and events may be operationally appropriate.
4. **'Published versions immutable' should be a VenAI design rule, not a claim about current `active='Y'`.** Existing versions need data migration, ownership checks and concurrency-safe promotion.
5. **A paused workflow is not a sleeping worker.** Durable pause must persist enough state to resume; no worker should wait for a human while holding a Lambda or thread open.
6. **Don't conflate authorization with approval.** A person approving an external write does not replace least-privilege tool authorization, data scoping, or server-side guardrails.
7. **CEL is useful but not a policy boundary by itself.** Reject unbounded loops, control expression complexity, restrict variables and avoid exposing sensitive data to arbitrary conditions.
8. **Source's 5% production evaluation example is illustrative.** Sampling rate, PII handling, side effects, costs, dataset consent and retention require platform policy before enabling it.
9. **Avoid copying the proposed example's `run.refresh()` polling loop as-is.** Add exponential backoff, deadlines, retryability, async client, SSE and idempotency.
10. **Take caution with Agno's Studio/Control Plane.** Official docs distinguish self-hosted AgentOS runtime from its browser control plane at os.agno.com. Using the latter should undergo the enterprise security and data-flow review; VenAI can instead implement its own UI.

### 27.9 Incremental implementation plan informed by Agno

| Order | Deliverable | Why first / success criterion |
|---|---|---|
| 0 | Trace actual VenAI routes/runtime guardrails/versions and pin SDK dependency feature set | Verify baseline before changing shared code. |
| 1 | Unified component identity, draft/publish/current pointer and run status contracts | Can register an existing agent and invoke a specific immutable version. |
| 2 | Generic run/approval endpoints and thin Python SDK | Another team invokes and inspects an existing agent without modifying central `FUNC_MAP`; access denial is audited. |
| 3 | Declarative `agent.yaml`, tool/skill catalog, reviewed tool contributions | Teams create an agent from approved primitives with release/evaluation gates. |
| 4 | Workflow semantics trial: per-step retries/timeouts, condition, parallel, map/join, generic HITL | Representative IntelliDoc flow passes recovery/duplicate-write tests and existing flows remain backward-compatible. |
| 5 | MCP exposure, service accounts, scheduled invocations, optional team modes | Cross-app reuse is permissioned, observable, cost-attributed and rollback-safe. |

**Suggested immediate spike:** Implement the same 'invoke existing IntelliDoc agent → inspect run → approval pause/resume → evaluate version' journey using current VenAI services behind a small test FastAPI layer. It is more informative than replatforming the agent framework or implementing every graph primitive first.

### 27.10 Agno verification and reading list (primary sources, checked December 4, 2026)

- Agno source and license: https://github.com/agno-agi/agno (Apache-2.0).
- AgentOS server and how to register components: https://docs.agno.com/agent-os/overview
- REST API: https://docs.agno.com/agent-os/using-the-api and https://docs.agno.com/reference-api/overview
- Studio/versioning and immutability: https://docs.agno.com/agent-os/studio/introduction
- Component registry example and compare-and-set operations: https://docs.agno.com/examples/agent-os/studio/registry-and-components
- Workflow building and primitives: https://docs.agno.com/workflows/building-workflows
- Workflow human input, pause and resume: https://docs.agno.com/workflows/hitl/overview
- Safe CEL expression support: https://docs.agno.com/agent-os/studio/cel-expressions
- JWT, scopes and user isolation: https://docs.agno.com/agent-os/security/overview
- Scheduler: https://docs.agno.com/agent-os/scheduler/overview
- Evaluation cases, CI and production hooks: https://docs.agno.com/features/evaluation
- Runtime documentation caveat about durable queues: https://docs.agno.com/agent-os/overview

### 27.11 Screenshot source index, batch four (screens 27–36)

| Screen | File | Main content |
|---|---|---|
| 27 | `IMG_C2CF13B0...jpeg` | Agno/AgentOS vs VenAI: FastAPI, versions, registry, workflow primitives, HITL and approvals. |
| 28 | `IMG_7310BB9B...jpeg` | JWT scopes, MCP/A2A, schedules, storage, evals, observability, prioritization. |
| 29 | `IMG_1423759A...jpeg` | Adoption list and updated `venai.client/build/eval/runtime` interface and REST routes. |
| 30 | `IMG_9EC1A091...jpeg` | Proposed Python SDK run polling, human review and declarative workflow builder. |
| 31 | `IMG_B79E9555...jpeg` | `Team` broadcast, code-first eval cases and publication example. |
| 32 | `IMG_C1C2C0EF...jpeg` | ADK vs Agno comparison, suggested build order, start of example flow schema. |
| 33 | `IMG_43859EE4...jpeg` | Proposed `FlowModel.graph` with nested parallel, condition, review and error options. |
| 34 | `IMG_10D47A3A...jpeg` | Proposed router/loop, REST run lifecycle and paused approval response. |
| 35 | `IMG_E7E86735...jpeg` | Generic approval record and `execute_graph` pause/resume pseudocode. |
| 36 | `IMG_FA927329...jpeg` | Production evaluation sampling, publishing agents over MCP, backend-change assessment. |

## 28. Cumulative version history

- **v0.1:** First nine screenshots, reported sequential flow engine and Strands/skills implications.
- **v0.2:** Added six architecture-inventory screenshots (15 total), control plane, applications, shared services and onboarding gaps.
- **v0.3:** Added eleven ADK comparison and proposed contract screenshots (26 total), verified ADK/Strands documentation and SDK architecture proposals.
- **v0.4:** Added ten Agno comparison and platform/SDK contract screenshots (36 total), verified Agno AgentOS/workflow/HITL/versioning/auth/eval/scheduling concepts against official sources; preserved separation of proposals from existing VenAI code.


## 29. Omnara comparison: durable managed agents and remote tools (batch five, screens 37–41)

**Evidence policy:** All statements about the VenAI repository here are **reported** by Copilot in the screenshots. Omnara features marked **Externally verified** were checked against the current `omnara-ai/omnara` project README and license on December 4, 2026. Precise internal semantics such as lease durations, exact timeout/error/status codes, transaction boundaries, and API parameter names have **not** been independently established by reviewing source code. Example VenAI APIs are proposals, not existing implementation.

### 29.1 Why Omnara matters to VenAI

Copilot describes Omnara as a **durable conversation-centric agent platform** rather than a general graph/DAG or batch-document workflow engine. This distinction is central to the design: VenAI's reported strengths lie in request authorization, governed inference, evaluation, batch processing and enterprise execution infrastructure; Omnara is a reference for independent, long-running agent sessions, persistent interaction histories, remote custom tool calls and developer-facing resource contracts. **Do not replace VenAI's document pipelines or Strands execution merely to copy Omnara's agent loop.**

**Externally verified:** The current public README calls Omnara a self-hostable managed agent platform, licensed Apache-2.0, with agent YAML, API/TypeScript SDK/CLI, custom tools, MCP, skills, subagents, persistent state/recovery, per-tool permissions, RBAC, machines, event streaming/webhooks and agent history stored in Postgres for self-hosted deployments. This establishes that Omnara is a meaningful reference design. It does not establish compatibility with VenAI's DynamoDB/S3 schemas or make Omnara's implementation directly portable.

**Documentation caution:** Omnara has evolved. Some indexed `docs.omnara.com` pages still describe a coding-session remote-control product, while the current GitHub README describes the managed agent platform. Where they disagree, compare release/commit date and source code before claiming a specific behavior; avoid silently treating old docs as current API contracts.

### 29.2 Capability-by-capability comparison

| Capability | Omnara finding from screenshots / public project | VenAI status reported by Copilot | Reuse / new VenAI design | Evidence |
|---|---|---|---|---|
| Agent execution model | Conversation, event history, agent loop | Request-oriented Lambda/flow calls, orchestration history | Add **agent-run** semantics alongside existing flow/batch execution | Broad model externally verified; VenAI status reported |
| Durable history and recovery | Persistent steps, resume after failures; screenshots describe worker leases and an outcome-unknown state | Flow failure aborts, no generic mid-flow resume | Journal step boundaries and checkpoint durable runs. Handle side effects explicitly | Broad durable recovery externally verified; exact lease claims unverified |
| Immutable config references | Screenshots suggest compiled configs and ID pinning | Agent/prompt `version_id`; names may resolve at runtime | Resolve exact agent, tool, skill, prompt and model-profile revisions at run start | VenAI finding reported; implementation proposal |
| Remote custom tools | Worker in another team's service polls/receives and posts result | Existing tools reportedly Python dotted paths in central repo | **CustomToolWorker** backed by durable tool-call records, optional SQS notifications/webhook callbacks | Custom remote tools externally verified; VenAI API proposed |
| Tool permissions | Allow, ask, deny per tool | Dotted-path allowlist and central Cedar scopes; no reported per-call approval | Combine *authorization* with separately recorded *human consent* | Permission modes externally verified; VenAI integration proposed |
| Human interactions | Questions and approvals as agent/run interactions | Per-app HITL stores | Generic interaction/approval state machine, race-safe first valid response | Broad approval support verified; exact first-answer-wins rules unverified |
| Resource access | Project/organization permissions for shared providers and tools | Rich Entra/Cedar and group scoping | Continue using existing central access resolver; add resource grants for agents/tools/skills | Omnara RBAC externally verified |
| Usage budgets | Screenshot claims hierarchical enforced caps | Cost ledger / pricing but caps not confirmed | Pre-model-call budget checks, run caps, team attribution, parent-child aggregation | Screenshot claim; exact Omnara granularity unverified |
| Subagent limits | Delegated agents and execution limits | Strands agents-as-tools, unclear caps | Quotas for depth, fan-out, steps, duration, spend, tool calls | Subagents externally verified; specific caps unverified |
| Events / realtime | Streaming events, webhooks, API/SDK/CLI | Execution history, metrics, notifications | Durable event log, resumable SSE, signed webhook delivery | Streaming/webhooks externally verified; cursor design proposed |
| Hosting | Apache 2.0, self-hosted; Postgres, machines and sandbox options | VenAI uses DynamoDB, S3, Lambda/K8s and Step Functions | Treat as source/reference, not a migration mandate | Externally verified |

### 29.3 Strongest Omnara-derived opportunity: team-contributed remote tools

**Problem reported in screenshots:** An application outside the VenAI repository can already consume VenAI's APIs, but registering a new callable agent tool may require tool code inside VenAI's repository. That creates a contribution and deployment bottleneck.

**Proposed solution:** Distinguish approved *platform-managed tools*, *MCP-backed remote tools*, and *team-owned durable custom tools*. In the third model, teams register a contract and deploy their own workers, while VenAI retains control of discovery, invocation authorization, approval, rate limiting, audit, and result acceptance.

Illustrative `agent.yaml` excerpt (**proposal**):

```yaml
tools:
  create_ticket:
    kind: remote_worker
    input_schema: schemas/create_ticket.json
    permission: {mode: ask, approver_group: intellidoc-reviewers}
    side_effecting: true
    max_wait_seconds: 900
  read_document:
    kind: platform
    capability: venai.s3.read_document
    permission: {mode: allow}
```

Illustrative team-owned worker (**not a real VenAI API**):

```python
from venai.runtime import CustomToolWorker

worker = CustomToolWorker(client, app='intellidoc_strands')

@worker.tool('create_ticket')
def create_ticket(call):
    ticket = tracker.create(
        title=call.input['title'],
        idempotency_key=call.call_id,
    )
    return {'ticket_id': ticket.id}

worker.run()  # poll or receive a durable queue message
```

**Required workflow for security and reliability:**

1. The agent proposes a tool call. VenAI authenticates the invocation, resolves the exact tool version, checks tenant/user/resource permissions, and applies tool policy and budget limits.
2. If `ask`, VenAI records a pending approval and stops execution. Approval is not a replacement for authorization.
3. On approval, VenAI persists a durable `ToolCall` record with input schema validation, run ID, trace ID, deadline and idempotency key; notification may be delivered through SQS or a webhook.
4. A registered worker with an authorized service identity obtains the call through an authenticated endpoint or queue. Use visibility timeouts, claims/leases and retry-safe consumption.
5. The worker invokes its own business API and reports output/structured errors to VenAI. VenAI conditionally accepts only the first valid completion for that call ID and emits an auditable event.
6. A resumed agent receives the result. Revocations, timeouts, cancellations and duplicate reports must have explicit semantics.

**Design warning:** Exactly-once *external effects* cannot be guaranteed merely by deduplicating a posted tool result. The external system must support an idempotency key, or the run must record an **UNKNOWN_OUTCOME** state and require reconciliation before automatic retry. An HTTP `409` on duplicate completion is an optional API design choice, not a verified Omnara rule.

### 29.4 Durable run journal, recovery, and pinned revisions

Proposed separation of run control from app functions:

| Model/record | Suggested fields | Purpose |
|---|---|---|
| `Run` | `run_id`, owner/tenant, app/agent ID, `status`, `revision_bundle`, `cursor`, timestamps, authorization context | Stable execution identity and pinned inputs |
| `RunStep`/journal | `run_id`, sequence, `step_id`, attempt, `state`, `input_ref`, `output_ref`, effect classification, error, worker claim | Recoverable step ledger |
| `ToolCall` | `call_id`, `run_id`, tool version, args reference, permission outcome, assignee, lease, result ref, idempotency key | External capability contract |
| `RunEvent` | `run_id`, monotonic sequence, event type, timestamp, payload ref, actor | SSE, webhooks, UI timeline, audit |
| `Approval` | `approval_id`, run/step/call IDs, assignee/group, decision, version, resolution timestamps | Durable HITL and policy trace |
| `RunArtifact` | object URI, checksum, encryption/retention metadata, source step | Large payloads stored outside DynamoDB |

At the start of a run, **compile/pin** exact versions: agent, workflow, prompts, skills, tools, model profile and relevant evaluation policy. Persist the snapshot manifest in S3 with a checksum, point to it from DynamoDB. Published versions should not change during a run. **Security revocation must still take effect immediately** even for a pinned version. Do not pin temporary credentials or bypass new deny policies.

A minimal durable state model could include `QUEUED`, `RUNNING`, `PAUSED`, `COMPLETED`, `FAILED`, `CANCELLED`, `TIMED_OUT`, and `UNKNOWN_OUTCOME`. Step states include `PENDING`, `STARTED`, `SUCCEEDED`, `FAILED`, `SKIPPED`, `WAITING_APPROVAL`, and `UNKNOWN_OUTCOME`. Define legal transitions and conditional writes in DynamoDB to resist duplicate SQS notifications or competing workers. Store outputs in S3 where payload size or retention warrants it.

**VenAI-specific fit:** This should complement, not automatically displace, the current `OrchestrationPipe`, `ExecutionHistory`, K8s worker registry, queue handling and Step Functions uses. Prototype recovery for one representative flow and a remote side-effecting tool before adding broader DAG execution.

### 29.5 Policy, budgets and subagent governance

The screenshots propose `allow / ask / deny` on each tool. Prefer a **default-deny** interpretation with centrally enforced policy. Policy checks must happen at tool-call time, not just when the agent is created. Preexisting Entra/Cedar/group controls remain authoritative. Human permission determines whether the approved caller wishes to proceed with a sensitive operation; it does not broaden data access or tool roles. For remote workers, do not give teams shared platform infrastructure credentials.

Budgets may be scoped by organization, team, app, agent, run and user. Implement soft warnings and hard-stop limits using spend **reservations** before model calls to avoid concurrent overspend, then reconcile actual consumption using VenAI's cost ledger. Failed/bypassed accounting must have a documented policy. Child/subagent costs must be attributed to parent runs without double counting. Likewise impose limits on max turns, model tokens, total run duration, max subagents, depth, concurrently active children, and tool-invocation rate. The limits shown by Copilot are *proposed*, not confirmed existing VenAI features.

### 29.6 Event stream, SDK and SDK-resource design

A VenAI-owned API could expose (all **proposed**, no existing routes confirmed):

```text
POST /v1/agents/{agent_id}/runs
GET  /v1/runs/{run_id}
POST /v1/runs/{run_id}/cancel
POST /v1/runs/{run_id}/resume
GET  /v1/runs/{run_id}/events?after={cursor}      # SSE
POST /v1/tool-calls/{call_id}/claim
POST /v1/tool-calls/{call_id}/result
GET  /v1/approvals?status=pending
POST /v1/approvals/{approval_id}/resolve
POST /v1/budgets
```

Run-event endpoints should use stable event IDs and documented replay semantics. A resumable SSE stream needs durable event storage and reconnection cursor handling. Webhooks should be signed, have deduplication IDs, retries/backoff, and dead-letter handling. An API key or webhook secret alone does not authorize retrieval of cross-tenant events.

The SDK can present the same functionality via `venai.client` for invoking agents and watching runs, `venai.build` for registering approved tool definitions, and `venai.runtime.CustomToolWorker` for team-owned remote tools. The proposed SDK should wrap VenAI-hosted APIs, not permit direct DynamoDB writes by other teams.

### 29.7 Updated cross-platform comparison and design choices

| Reference | Most relevant reusable concept | Avoid copying blindly |
|---|---|---|
| Strands SDK / Harness | Existing agent loop, tools, hooks, context, selective skills and subagent support | Default shell/web/file access, changed package versions, assuming it provides durable workflows |
| Google ADK | Authoring DSL, typed graph, dev loop, testability, local server, retry/timeout primitives | A framework migration; assuming ADK control plane replaces VenAI's policy/data plane |
| Agno / AgentOS | Component registry, generic API, workflow primitives, approvals, versioned components, CLI | Moving to its Postgres-centric runtime or separate browser control plane |
| **Omnara** | Durable conversational sessions, remote contributed tools, event log, permissions, signed callbacks, pinned configs | Replacing VenAI batch/flow engine with a conversation agent loop; adopting sandbox/machine APIs by default |
| **VenAI (reported)** | Enterprise authorization/data scoping, hosted inference profiles, evaluations, cost ledger, DynamoDB/S3, batch and K8s execution | Continuing per-app hand-coded plumbing and optional governance |

**Recommended initial scope:** A managed resource catalog and thin SDK; immutable/versioned agent and tool specifications; a per-run pinned manifest and durable run journal; a remote custom-tool contract; server-enforced allow/ask/deny with enterprise policies; and run inspection/replay events. Add generic DAG and team coordination when driven by real applications, not because each reference framework has a different graph model.

### 29.8 Verification notes, mismatches and open implementation questions

- **Verified:** Omnara's public repository is Apache-2.0 and advertises self-hosting, custom tools, MCP, approvals, SDK, event streaming, persistence and crash recovery.
- **Only reported in screenshots:** approximately 30-second worker leases, single-result conflict semantics, exact budget hierarchies, exact subagent cap dimensions, provider-specific error statuses, and whether all resource configuration is immutable by design. Treat these as source-code verification items.
- **Potential terminology mismatch:** Screenshots call an 'agent' a durable conversation, while Omnara's newer README separately shows a reusable agent configuration and an agent launch. For VenAI, explicitly distinguish **AgentDefinition**, **AgentVersion**, **Run**, **Session**, and **Conversation** so consumers do not conflate configuration with an invocation.
- **Important safety condition:** Capability publication and permission to invoke are separate. A tool must be reviewed, scoped, rate-limited, and revocable; publishing a tool to a shared catalog must not make it callable by every user.
- **Architecture question:** Should remote custom tool execution be pull-based polling, SQS delivery, or an HTTP callback? A hybrid durable registry plus SQS notifications fits the reported existing worker infrastructure, subject to network/security constraints.
- **Durability question:** What recovery guarantees can current `ExecutionHistory`/`OrchestrationPipe` already provide? Do not build a second state store if existing records can be extended.
- **Audience question:** Are long-lived interactive agents a priority, or are document/batch pipelines the primary early adopters? Start by supporting both as separate run profiles if necessary.

### 29.9 Primary references reviewed December 4, 2026

1. Official Omnara repository, current feature overview, self-hosting and SDK: https://github.com/omnara-ai/omnara
2. Official license: https://github.com/omnara-ai/omnara/blob/main/LICENSE
3. Official README: https://github.com/omnara-ai/omnara/blob/main/README.md
4. Omnara documentation index (check that a page matches current release): https://docs.omnara.com/llms.txt
5. API schema referenced from the project README: https://github.com/omnara-ai/omnara/blob/main/api/openapi/openapi.yaml

### 29.10 Screenshot source index, batch five (screens 37–41)

| Screen | Filename | Contents |
|---|---|---|
| 37 | `IMG_7509916A-7263-4143-8B3B-14370AE22669.jpeg` | Omnara vs VenAI: execution unit, durability, pinned configs, remote tools, permissions and interactions |
| 38 | `IMG_6933DDB3-BC07-4E5B-9998-CEE9D6763DBC.jpeg` | Resource grants, budgets, subagent limits, machines, events, developer interface and adoption priority |
| 39 | `IMG_80D5AD96-63F6-4A76-B216-020B12840032.jpeg` | Omnara-inspired remote tool YAML, allow/ask/deny policies, budgets and worker interface |
| 40 | `IMG_D367110D-FE17-40D0-96E8-85289DEF9AB0.jpeg` | CustomToolWorker, run pinning/journal, budget APIs and event-stream design drafts |
| 41 | `IMG_62782518-4CB2-4929-BB73-1FECDE6B8A3F.jpeg` | ADK/Agno/Omnara comparison and updated architecture build order |

## 30. Cumulative version history

- **v0.1:** Nine screenshots on flow execution, Strands, orchestration, and skills.
- **v0.2:** Fifteen screenshots total. Platform architecture, reusable services and app onboarding.
- **v0.3:** Twenty-six screenshots total. Google ADK and SDK/manifest/workflow proposals.
- **v0.4:** Thirty-six screenshots total. Agno/AgentOS and durable workflow/API patterns.
- **v0.5:** Forty-one screenshots total. Omnara remote custom tools, run journal and version pinning, per-tool permissions, budgets, event APIs, and updated cross-platform architectural priorities.


## 31. Batch six: Agent Skills across frameworks, and self-service VenAI SDK (screens 42–51)

### 31.1 What the screenshots add, and confidence levels

**Reported repository findings (not independently verified):** Copilot reviewed VenAI route mappings (`FUNC_MAP`) and identified existing routes for Strands-agent CRUD (`app_settings/agents`), Bedrock agents, flows, prompts, guardrails, knowledge bases, invocation/status, model gateway, telemetry, HITL, access and evaluation. It says there is no direct hosted `run this agent` API for ordinary callers; agents run through flows, whereas an evaluation invoker has an agent-config route. It also reports that the Python `ven-ai-be` backend is present but a separate `venai-sdk` client package was not found, and that application work typically requires editing the shared backend. Verify route paths, request shapes, required permissions and deployment boundaries in source before implementing the SDK.

**External claims checked:** Open Agent Skills defines a `SKILL.md` directory specification. Strands documents a skill plugin with progressive disclosure and in-code skills; Google ADK documents `SkillToolset` and a Google Cloud registry integration; Agno documents skill loaders and progressive disclosure; Omnara provides a managed skills API with ownership/grant behavior. These are **ecosystem features**, not evidence that they work on VenAI's pinned Strands dependency or that the internal SDK already exists.

**Proposals in screenshots:** SkillModel/revision registry, `agent.yaml`, `flow.yaml`, `venai.client`/`venai.build`/`venai.runtime`/`venai.eval`/CLI, `CustomToolWorker`, remote tool catalog, direct agent run endpoint, workspace/profile/grant model, budgets, draft/eval/promotion, and the staged architecture are *design drafts*. Do not mistake the Copilot illustrative code for executable VenAI APIs.

### 31.2 Cross-framework skills comparison: actual patterns worth borrowing

| Dimension | Strands | Google ADK | Agno | Omnara | Proposed VenAI lesson |
|---|---|---|---|---|---|
| Runtime skill shape | `AgentSkills` plugin and `Skill` object; load skill metadata then instructions | `SkillToolset`, files or inline skill and optional cloud skill registry | `Skills` with loaders such as `LocalSkills`; exposed instructions, reference and script tools | Managed skills visible through ownership/grants and agent configuration | Standardize **portable asset format**, not framework runtime APIs |
| Authoring | Directory `SKILL.md`, optional resources, programmatic construction | File-based or inline definition | Local skill directory | Managed upload/revisions and attachment | Support Git-authored skills, import/export, and a registry |
| Discovery | Summary/description in context | Catalog/search, then explicit load | Summaries then on-demand details | Catalog filtered by permission | Searchable authorized catalog + resolved skill revisions |
| Versioning/governance | Plugin loader is not an enterprise asset registry | Google Cloud Skill Registry is a separate integration | Loader is not enterprise approval | First-class permissioned managed resources | VenAI registry with draft/review/publish/grant/revoke |
| Code execution | Depends on tools and runner configuration | Skills may reference assets/scripts in agent environment | Skill scripts can be executed through exposed tools | Resource-package behavior is platform-specific | VenAI skills **instructions and references only** initially; reviewed tools execute code |

**Verified reference links:** https://agentskills.io/specification ; https://strandsagents.com/docs/user-guide/sdk/plugins/skills/ ; https://adk.dev/skills/ ; https://github.com/google/adk-docs/blob/main/docs/integrations/skills-registry.md ; https://docs.agno.com/skills/overview ; https://docs.omnara.com/api-reference/endpoints/skills/list-skills-visible-through-ownership-authority .

**Important correction:** The statement in the screenshots that “all four use the same format” should be treated as a broad *compatibility trend*, not as a guarantee that their metadata validation, loader, references, script execution, registries, and permissions are interchangeable. Test specific package/release versions. The screenshots also suggest Strands has no versioning; that is true of using its loader as a local loading mechanism, but versioning could be implemented externally, which is precisely the VenAI opportunity.

### 31.3 What a skill should mean for VenAI

Distinguish four resources that should not be conflated:

1. **Skill:** Reusable model-facing instructions, examples, templates and vetted references (for example `termination-date-logic`), independent of which agent uses them.
2. **Tool:** Callable code/API with declared input/output schema, infrastructure access, side effects and authorization, e.g. `s3.read_document` or `tickets.create`.
3. **Agent:** A governed composition of instructions, approved tools, selected skills, approved model profile and policies.
4. **Workflow:** A deterministic or hybrid graph of functions, agents, approvals and parallel branches, with execution semantics and recovery distinct from skill loading.

The strongest value of skills is **composable, testable, versioned domain knowledge**, not guaranteed token reduction. A fixed extraction pipeline that always needs the same instructions may perform better with an inlined, cached prompt. An open-ended assistant choosing among many task families may benefit from progressive disclosure. A skill does not grant tool permission, bypass Cedar, or excuse server-side validation.

**Candidate prompt files (sizes are screenshot-reported, approximate, not independently measured):**

| Reported file | Approximate size | Preliminary fit |
|---|---:|---|
| `resume_insight/prompts/raw_prompts.py` | 29 KB | Multiple task families, investigate decomposition |
| `intellidoc_strands/prompt.py` | 27 KB | High. Separate field-specific extraction examples |
| `data_refinery/prompts/planning_prompts.py` | 21 KB | Evaluate planning instructions versus sandbox-operating guidance |
| `accelerator_builder/services/prompt_builder.py` | 19 KB | Determine generated-at-runtime portions first |
| `veera/scoring/prompts.py` plus framework prompts | 15 KB plus separate prompts | Centralize reusable scoring rubric where appropriate |

**Proposed initial skill registry**: `skill_id`, `owner_workspace`, `revision`, `name`, `description`, `skill_md_ref`, `reference_refs`, `content_hash`, `review_state`, `allowed_workspaces`, `created_by`, `published_at`, and `retention_class`. Keep asset contents in S3 and metadata/access records in DynamoDB. Resolve `latest` to an immutable revision at run creation and record its hash in the run manifest; revocations continue to apply at invocation time. `allowed-tools` in a skill header is descriptive only, not VenAI authorization.

Example *proposal*:

```yaml
# agent.yaml, illustrative contract, not implemented
api_version: venai/v1
agent_id: intellidoc_file_agent
workspace: contracts
prompt: intellidoc_core@7
skills:
  - {name: date-extraction, revision: 4}
  - {name: renewal-terms, revision: 2}
  - {name: party-names, revision: 3}
tools:
  - s3.read_document@approved
model_profile: extraction-balanced
skill_policy:
  allow_scripts: false
  max_loads_per_run: 6
```

**Proposed A/B evaluation:** Take the same golden dataset and run (A) monolithic prompt, (B) core + on-demand skills, and (C) core + pre-inlined skill instructions. Keep model, sampling parameters, retrieval and tool versions fixed. Measure task-level correctness and calibration, tool/skill selection, token usage, dollars per document, p50/p95 latency, failure modes and prompt-cache hit rate. Inspect model failures to load needed skills; report metrics by document type and by skill. Reuse VenAI's `eval_agent_override` and dataset system where feasible.

### 31.4 What the screenshots say about VenAI's existing REST surface

**Reported, to check in `FUNC_MAP`:**

| Need | Candidate existing route | Proposed SDK wrapper | Gap/caveat |
|---|---|---|---|
| Create/edit Strands agent | `app_settings/agents` | `client.agents.upsert()` | Validation against approved capabilities, version/draft/ownership semantics |
| Store/update flows | `app_settings/flows`, `app_settings/orchestrations` | `client.flows.upsert()` | Generic flow execution is reported sequential |
| Prompts | `app_settings/prompts` | `client.prompts.upsert()` | Python-string prompts and skill assets need migration policy |
| Execute a flow | `invocations/invoke`, `invoke_batch` | `client.flows.run()` | Map exact shape, async semantics and auth |
| Read status | `invocations/status` | `client.runs.get()` | A uniform run/event model is not established |
| Invoke guarded model | `gateway/invoke_model` | `client.models.invoke()` | Single model call, not an agent loop |
| Evaluation | `/evaluation/...` | `client.evaluations.run()` | Need CLI/CI-friendly contract and side-effect-free runs |
| Auth/access | `app_settings/groups`, grants, Cedar | `client.resources.list_grants()` | Explicit workspace ownership and sharing semantics |
| Telemetry/HITL | `telemetry/metrics`, HITL/external HITL | `client.runs.events()`, `client.approvals` | Unified schema for new apps not confirmed |

**Crucial practical distinction:** A thin SDK can *wrap existing API routes* quickly, but cannot promise `agents.run()`, arbitrary new agents, remote tools, workspace grants, or generic workflow pause/resume until corresponding **server features** exist. SDK design and backend build are separate deliverables. A current `POST` route may use upsert behavior or a request shape different from the illustrative SDK, so introspect current OpenAPI/router Pydantic models first.

### 31.5 Design target: teams ship agents independently of the VenAI backend

**Ownership boundary (proposal):** A product team owns its `agent.yaml`, prompts, skill assets, evaluation datasets/thresholds, optional `flow.yaml`, and business-specific remote tool service. VenAI owns the schema, resource registry, execution adapters, hosted Strands agent factory, allowed inference profiles, shared tools, identity, tenant data scoping, budget enforcement, evaluation gates, version promotion, logs, and infrastructure. Teams submit through APIs, not direct DynamoDB writes or changes to shared `FUNC_MAP`.

**Four levels of self-service (increasing complexity):**

| Tier | Teams author | VenAI platform provides | Requires added backend work? |
|---|---|---|---|
| 0. Agent config | Agent manifest and approved prompts/skills/tools | Validation, registration, invocation through one managed agent loop | Direct agent-run API and policy enforcement may be needed |
| 1. Workflow config | Agent/function nodes, sequencing, branches, HITL | Run-spec engine, state, retries, access and evaluation | Yes for graph/HITL semantics beyond today's flow |
| 2. Remote tool | Team-owned tool service/MCP server with typed schema | Admission, tool registry, per-call Cedar checks, approval, remote worker contract | Yes for outbound custom-tool request handling |
| 3. External app | Independent application using VenAI gateway, telemetry, evaluation and HITL | Tenant-aware shared services and SDK | Existing guest-tier route reuse; gaps vary by service |

**Corrections to screenshot simplifications:** Tier 0 and tier 2 should not be labeled fully “no VenAI development” until direct agent execution, registration validation and remote-tool execution have shipped. Also, the conceptual claim that all teams can own their own tool implementations must be reconciled with code review, secrets, network boundaries, egress and resource permissions.

### 31.6 Proposed SDK package structure and API contracts

```text
venai-sdk/
  venai/client/     # HTTP agents, flows, runs, tools, approvals, evals, grants, events
  venai/build/      # serializable Agent, Tool, Workflow, Skill, App manifests
  venai/runtime/    # approved tool worker and local/hosted adapters
  venai/eval/       # cases, golden sets, score and CI conventions
  venai/cli/        # init, validate, dev, eval, push, promote, invoke, logs
```

**Design rule:** `venai.client` is an ordinary Python SDK over VenAI's REST API, *not* an SDK that lets teams instantiate unconstrained Strands agents against internal infrastructure. `venai.build` emits validated resource definitions. `venai.runtime` serves team-owned remote functions and local testing, but its development stubs are not security substitutes for platform-enforced checks. The same source manifests should work through CLI and UI import/export. Document API version and SDK semantic version separately, with a supported compatibility/deprecation matrix.

Illustrative developer journey:

```bash
venai init contract-bot --template agent
venai validate                 # compares local schema + server capability catalog
venai dev sample_input.json   # local loop, with explicit mocked or real gateway mode
venai eval run --dataset golden_contracts_v3
venai push --draft            # auth + authorization + audit; registers immutable candidate
venai promote --to prod       # enforced evaluation gate + approver + pointer update
venai invoke contract-bot --input sample_input.json --wait
```

Proposed `agent.yaml` references a workspace-scoped model profile, an immutable prompt/skills set, approved tool IDs, limits, and evaluation targets. For a remote tool, a separate **registered remote worker** calls into VenAI to retrieve permitted tool requests (or receives signed notifications), handles per-call idempotency, and posts results. Credential issuance and per-call authorization stay server-side. The SDK must not equate “permission to publish a tool” with “permission to run it against any data”.

### 31.7 Additional ideas Copilot identified after comparing all four references

| Cross-platform inspiration | VenAI adaptation | Suggested sequencing |
|---|---|---|
| Omnara agent profiles and resource grants | Approved templates inherited and overridden by workspace teams; discoverable per-team capability catalog | Early resource model |
| ADK plugin/callback interface | Immutable server-installed policy/telemetry plugins; optional approved user hooks | Early governance, later extensibility |
| ADK service registry | Local in-memory test stores vs production DynamoDB/S3 adapters | Alongside CLI local dev |
| Agno/Omnara SSE and signed callbacks | Cursor-based persisted run events, resumable UI/SDK streams, signed webhooks | Alongside run API |
| Agno/Omnara service accounts/scopes | Machine identities for independently deployed apps and workers, least-privilege token scopes | Required before external tool beta |
| Agno scheduler | User-facing scheduled run definitions using existing EventBridge/worker infra | Later |
| Agno Studio-like UI | UI-first authoring with YAML import/export and same validation schema | Later or alongside developer pilot |
| ADK and Omnara interoperability | MCP server export for registered agents; evaluate A2A only with a real interoperability use case | Later |
| Omnara/Agno memory/session concepts | Separate session resource only where long-lived conversational use cases justify | Workload-driven |
| OpenTelemetry | Export trace tree with per-step/tool visibility and cost attribution | Early observability |

### 31.8 Recommended exploration sequence, not a committed roadmap

1. **Inventory and prove the existing APIs.** Capture current router/controller schemas for the route table above. Verify which actions can be invoked by non-platform teams and what auth, data scopes and guardrails are actually enforced.
2. **Define resource contracts and developer ownership.** Workspace, AgentDefinition, AgentVersion, Profile, ToolDefinition, SkillVersion, Grant, WorkflowVersion, Run, Approval and Budget. Define what “published”, “current”, “deprecated” and “revoked” mean.
3. **Create a thin `venai.client` MVP.** Existing agents/flows/prompts, invocation/status/evaluation and catalog discovery; generated or hand-written client based on actual OpenAPI. Do not pretend direct agent-run APIs exist.
4. **Enable agent self-service.** Immutable manifests, profile inheritance, server validation, direct hosted Strands execution, mandatory policy and evaluation. Demonstrate a team deploying a new configuration without `ven-ai-be` code changes.
5. **Pilot skills on one real prompt.** Pick IntelliDoc or resume insights. Evaluate monolith vs inlined vs on-demand. If beneficial, build `SkillModel`, promotion and grants.
6. **Add remote custom tools and approvals.** Team-owned workers, schema validation, idempotency, per-tool permissions, audit, budgets. Test unknown outcomes and authorization revocations.
7. **Add durable workflow/graph and scheduling only where needed.** Avoid replacing FundIntel's Step Functions or existing document pipelines without demonstrated benefit.

**Success criteria:** A team can (i) discover and invoke an existing agent, (ii) create/version/evaluate/promote a new agent using approved resources, (iii) publish a reviewed new tool from its own codebase and grant restricted use to another team, and (iv) inspect a failed or paused run. All without modifying VenAI's main router or bypassing audit and authorization.

### 31.9 Evidence gaps, contradictions and immediate verification items

- Confirm actual pinned `strands-agents` release and whether `AgentSkills`/Graph classes are available in **that exact release**; public docs describe newer versions and do not establish pin compatibility.
- Verify that current `app_settings/agents` can publish definitions without changing backend tool dotted-path imports; read endpoint model and all server-side validation.
- Verify current `invocations/invoke` allows a non-platform app to invoke an approved user-created flow, including Entra/Cedar scoping.
- Identify any existing SDK code outside the inspected repository, such as separate packages or internal artifact registries. Copilot did not find one in this repo, which is not proof it does not exist anywhere.
- Resolve whether VenAI policies are universally enforced in the gateway/tool executor or are currently wired application by application.
- Skills case study: check prompt-byte sizes and task families in actual repo, not only screenshot-reported sizes.
- Skills are never an independent execution sandbox. A script in a skill is untrusted code without a separately approved runtime/tool interface.
- Define whether an agent or a workflow is the default customer-facing unit, and whether long-lived conversational sessions are in initial scope.
- Validate catalog, version and permission semantics in selected reference projects before copying exact endpoints or error codes.

### 31.10 Screenshot source index, batch six (screens 42–51)

| Screen | Uploaded file | Screenshot focus |
|---|---|---|
| 42 | `IMG_25FD0643-AD71-40E9-93B4-9FF167FA7F4B.jpeg` | Strands/ADK/Agno/Omnara skills comparison, discovery and revisioning |
| 43 | `IMG_E60C672D-E015-4774-8975-4970BAAB5C2E.jpeg` | Why skills matter, prompt inventory and governance risks |
| 44 | `IMG_0DDFC630-FEFE-423B-B375-6306E974640E.jpeg` | Small reversible skills pilot, proposed SkillModel and agent YAML |
| 45 | `IMG_663C8BD9-A425-4FF0-B0C0-12D0C1B4E78D.jpeg` | SKILL.md example and reported existing VenAI route inventory |
| 46 | `IMG_65184462-36A7-4514-9FE3-B1F3480B28A8.jpeg` | Ownership split and self-service tiers |
| 47 | `IMG_90EAB79D-DF74-40F6-8991-DFE344D10038.jpeg` | SDK modules and existing route mapping |
| 48 | `IMG_52423235-6E58-4505-9007-56E348EC8CCD.jpeg` | Proposed workspace agent manifest, remote worker and CLI workflow |
| 49 | `IMG_78457FAC-FE80-4972-AD6A-6FC0B15D402A.jpeg` | Central security controls and proposed phased deliverables |
| 50 | `IMG_049C418F-C5FE-4418-BD0B-2C8AEB078091.jpeg` | Missing cross-framework ideas: profiles, grants, plugins, SSE, UI, scheduler, A2A |
| 51 | `IMG_D8B14542-9777-4277-9243-3C8054DA38FA.jpeg` | SDK design adjustments, versioning policy and evidence gaps |

### 31.11 External primary references checked December 4, 2026

- Agent Skills format: https://agentskills.io/specification
- Strands Skills plugin: https://strandsagents.com/docs/user-guide/sdk/plugins/skills/
- Google ADK Skills: https://adk.dev/skills/
- Google ADK Skill Registry integration: https://github.com/google/adk-docs/blob/main/docs/integrations/skills-registry.md
- Agno Skills documentation: https://docs.agno.com/skills/overview
- Omnara skills visibility API: https://docs.omnara.com/api-reference/endpoints/skills/list-skills-visible-through-ownership-authority

## 32. Prior version history (through v0.6)

- **v0.1:** Nine screenshots, execution, Strands orchestration and early skills.
- **v0.2:** Fifteen total, platform architecture and shared services.
- **v0.3:** Twenty-six total, ADK comparison and proposed SDK/manifest contracts.
- **v0.4:** Thirty-six total, Agno/AgentOS API, workflow and versioning ideas.
- **v0.5:** Forty-one total, Omnara remote tools, journaling, budgets and event APIs.
- **v0.6:** **Fifty-one total**, cross-framework skill models, prompt decomposition experiments, current route inventory, self-service tiers, `venai-sdk` package structure, ownership boundaries, and revised staged delivery.


## 33. OpenHands Software Agent SDK research: architecture and engineering patterns (batch seven, screenshots 52–58)

**Evidence:** Seven Copilot screenshots focused on OpenHands SDK docs and VenAI design extrapolations. Claims about VenAI source code are **Copilot-reported**, not independently run or inspected. The OpenHands repo/package split, SDK/server boundaries, TypeScript/REST interfaces, and local/remote workspace modes were independently checked in official sources on December 4, 2026. Other precise feature behaviors in these screenshots (hook exit codes, migration APIs, tool annotations, named skill triggers, OpenAI-compatible endpoint semantics) remain **reported claims pending API/source verification**; do not implement as though the OpenHands SDK contract has been independently confirmed.

### 33.1 What OpenHands actually is and which parts are relevant

**Verified external architecture:** OpenHands's software-agent SDK is designed for coding agents. Its repository owns the core SDK and agent-server implementation and browser-compatible TypeScript client. It separates packages into `openhands.sdk` (core agent framework), `openhands.tools` (optional concrete tools), `openhands.workspace` (additional workspace implementations) and `openhands.agent_server` (optional API server). The same agent implementation can run in-process locally or use a remote/Docker workspace and HTTP/WebSocket server. The OpenHands repository notes that UI and automation functionality live in other repositories, using the server/client contracts.

This is **not** a plug-in replacement for Strands and not an enterprise VenAI multi-tenant control plane. It is a useful *software architecture reference* showing how to keep a narrow core, optional execution backends, separate client SDK, and API-first user experiences.

**Primary references (checked):**
- https://github.com/OpenHands/software-agent-sdk (README, package layout, `clients/typescript`, `examples`, MIT license)
- https://github.com/OpenHands/docs/blob/main/sdk/arch/overview.mdx (four-package design, two deployment modes)
- https://github.com/OpenHands/docs/blob/main/sdk/arch/agent-server.mdx (HTTP/WebSocket agent server)
- https://github.com/OpenHands/software-agent-sdk/blob/main/DEVELOPMENT.md (package/test/dependency engineering conventions)
- https://arxiv.org/abs/2511.03690 (research paper; not used as a source for API-specific claims)

### 33.2 Copilot screenshot inventory: what is being proposed versus verified

| Screenshot-reported OpenHands pattern | How it could benefit VenAI | Evidence / status | Decision or caution |
|---|---|---|---|
| Core SDK separated from tools/workspaces/API server | Split `venai.client`, `venai.build`, `venai.runtime` and separately hosted execution workers | **Verified** architectural pattern | Adopt separation concept, not OpenHands implementation wholesale |
| Same agent code locally or remotely with a workspace adapter | Self-service `venai dev` and centrally managed execution using the same manifest | **Verified** high-level pattern | Local mode must still be policy-equivalent to production or explicitly non-production |
| Immutable components and append-only conversation events | Version-pinned agent manifests plus durable run journal and trace replay | **Reported** design principle | Evaluate DynamoDB event schema, ordering and compaction rather than claiming event sourcing already exists |
| `schema_version` and `from_persisted` migration chain | Add schema evolution to agent/workflow/tool/skill resource envelopes | **Reported**, API-level detail not verified | Test round-trip compatibility and migration; never put encrypted secrets directly in agent models |
| Read-only/destructive/idempotent/open-world tool annotations | Structured tool metadata to drive default policy, retry rules and approval prompts | **Reported** precise annotation vocabulary | Define VenAI's own semantics and server-enforced allow/ask/deny; annotations alone do not authorize execution |
| Typed Action/Observation/Executor | Typed input/output schemas and standardized tool results | **Reported** specific names | Useful design pattern; make JSON Schema and Pydantic contracts and error taxonomy framework-neutral |
| `AlwaysConfirm` / `NeverConfirm` / `ConfirmRisky` and risk analyzer | Per-tool approvals with deterministic policy plus optional risk scoring | **Reported** API details | Cedar/permission engine is authoritative; LLM risk analyzers are advisory only |
| PreToolUse/PostToolUse/Stop/SessionStart/SessionEnd hooks, blocking exit semantics | Centralized guardrails, cost ledger, validation, tracing, and controlled extension hooks | **Reported**, exact hook/exit semantics not independently verified | Ensure platform-enforced hooks cannot be replaced or bypassed by team code |
| Judge-driven goal loops | Bounded verification loops for extraction with explicit evidence and schema acceptance | **Reported** feature | Compare with current validate/retry; require cost/max-iteration limits and evaluator independence |
| Markdown/YAML file-based agents with examples and inherited settings | Accessible authoring for teams unfamiliar with Strands constructors | **Reported** feature | Adapt to `agent.yaml`, workspace profile inheritance and reusable templates |
| Bundled plugins / file-triggered skills | Proposed VenAI **Pack** bundling agents, skills, tool references, eval sets and policies | **Proposal**, not a verified built-in VenAI feature | Package manifest with signed/pinned dependencies and independent grants; no arbitrary skill script execution |
| OpenAI-compatible `/v1/chat/completions` and `/v1/responses` | Optional broad interoperability endpoint for applications unable to install VenAI SDK | **Reported**; endpoint specifics unverified | Explore later, map model IDs to authorized agent versions and preserve streaming/audit behavior |
| Events query/export, fork/replay, pause/steer | Powerful debugging, regression evaluation, run inspection | **Reported** capabilities | Fork/replay is a later-stage feature: non-idempotent side effects must never be automatically replayed |
| Provider-agnostic error taxonomy, profile fallback | SDK/client-consistent errors and gateway-controlled failover | **Reported** feature patterns | Map existing VenAI inference profiles and API errors; preserve original trace details |
| Automations, event choreographies, warm pools, secret references | Schedules/triggers, independent cross-team stages, optional latency optimization, safer credential use | **Reported** patterns | Prefer VenAI's existing EventBridge/K8s/SQS/Secrets Manager integrations; add only for real workload demand |

### 33.3 Design decision: borrow engineering boundaries, not coding-agent defaults

**Recommended:** Keep Strands as VenAI's engine and the existing Entra/Cedar, inference profiles, evaluation system, DynamoDB and S3 as the authority. Use OpenHands as an architectural model for: (1) separately versioned contracts and SDKs; (2) typed input/output for all tools; (3) optional runtime adapters; (4) Pydantic/JSON-schema version migrations; (5) trace/event APIs; (6) structured, server-enforced lifecycle hooks; (7) user-friendly authored agents; and (8) a future component-bundle resource.

**Do not automatically import:** OpenHands's shell/file/browser tool catalog, workspace isolation assumptions, coding-specific agent workflows, or a per-conversation server architecture. Those would expand VenAI's security and operational scope without meeting the initial self-service agent objective. Also distinguish application packaging from the actual tenant-safe, centrally enforced run host.

### 33.4 Revised VenAI resource model and sample SDK surface (proposal)

Building on the prior v0.6 resource model, add:

- `ResourceEnvelope(schema_version, kind, id, workspace, owner, revision, provenance, created_at, permissions)` with immutable published definitions and explicit migrations.
- `ToolDefinition(name, input_schema, output_schema, security_class, idempotency, side_effects, approval_mode, secret_refs, executor_ref, version)`; action execution permitted only through the trusted platform tool gateway/worker.
- `RunEvent(run_id, sequence, timestamp, type, actor, resource_revision, payload_ref, trace_id)` as an ordered append-only journal, keeping sensitive payloads in scoped S3 objects and metadata/events in DynamoDB.
- `AgentProfile` as an approved template with inheritance and workspace grants. Team definitions can override only approved fields.
- `PackDefinition` as a versioned, distributable manifest of referenced agent/workflow/skill/tool/evaluation resources, not an executable arbitrary-code bundle.
- `HookPolicy` with mandatory platform hooks and optional team extension hooks that cannot weaken platform controls.

**Proposed API examples**, not existing VenAI routes:

```python
venai.agents.create_from_file('agent.yaml')
venai.tools.register('create_ticket', schema='tool.schema.json', executor='remote:legalops')
venai.packs.publish('contract-analysis', version='1.0.0')
run = venai.agents.invoke('contract-summarizer', input={'s3_path': 's3://...'})
for event in venai.runs.events(run.id, after=0):
    print(event.type)
```

**Proposed server enforcement chain:** authenticate service account/user → authorize workspace and resource grants → resolve approved immutable dependency versions → validate input and tool schemas → apply mandatory model/tool/PII and data controls → execute authorized tools → append event and cost record → evaluate/validate output → persist result → emit resumable stream and/or signed webhook. Local developer harnesses should expose fake/in-memory adapters but must not present local-success as production authorization approval.

### 33.5 What this means for SDK layout

| Package | VenAI role | Engineering lesson from OpenHands |
|---|---|---|
| `venai.client` | Typed sync/async REST client, run/session/event APIs, error classes | Separate interface/client from server implementation; generate TypeScript client from OpenAPI if needed |
| `venai.build` | YAML/Python authoring for agents, workflows, skills, tools and packs | Composable, serialized definitions rather than requiring users to instantiate Strands |
| `venai.runtime` | Trusted execution adapters and hooks, worker integration; optional local test adapters | Run local or hosted through implementation adapters; do not distribute platform credentials to developers |
| `venai.eval` | Datasets, code-first cases, replay, release gates | Tests and verification are separate from SDK construction and cannot be bypassed by SDK clients |
| `venai.cli` | `init`, `validate`, `dev`, `eval`, `push`, `promote`, `logs`, `inspect` | Developer experience is a first-class deliverable, not just an API wrapper |

**Versioning:** `schema_version` for resource format, published `revision` for immutable definition, semantic SDK package version for client API compatibility, and optional `api_version` in HTTP negotiation. Migration functions must be deterministic, tested for old snapshots, and audit-log any transformation.

### 33.6 New POC and verification backlog

1. **Verify the exact OpenHands contracts before porting details:** Read corresponding tagged source for tool annotations, typed actions, lifecycle hooks, plugin manifest/skill triggers, OpenAI-compatible routes and event replay. Check which APIs are stable in the version you would study.
2. **Tool schema POC:** Define VenAI `ToolDefinition` and two concrete examples: read-only S3 metadata query (idempotent) and ticket creation (side-effecting, approval required, requires idempotency key). Execute both through the same server-side tool policy gateway, with denied and duplicate requests tested.
3. **Event journal POC:** Write ordered DynamoDB metadata with S3 payload references, expose `GET /runs/{id}/events?after=<cursor>`, test retry, duplicate emission, interrupted worker recovery and audit completeness. An event log alone does not guarantee exactly-once side effects.
4. **Schema migration POC:** Decode older `StrandsAgentModel` and `FlowModel` samples via a documented migration pipeline, validate after migration, and preserve original raw revision for reproducibility.
5. **Agent pack POC:** Publish a versioned `contract-analysis` pack linking agents, date-extraction skill, approved tool grants, model profile and eval suite. Install or reference it from a second workspace without duplicating executable code; test revocation.
6. **Local/remote parity POC:** One manifest runs in local unit tests and in VenAI's managed Strands worker; compare schema validation and traces. Verify every production tool and model call is reauthorized server-side.
7. **Review workflow POC:** Require a person to approve a sensitive tool invocation and persist decision/denial events. Tool risk-class hints may suggest approval but only central rules decide policy.

**New comparison perspective:** Strands = agent engine; ADK = authoring/local workflow ideas; Agno = control-plane APIs, workflow/HITL and versioning; Omnara = remote tools, durability, grants and budgets; **OpenHands = modular SDK/server engineering, typed extension contracts and event-oriented runtime visibility**. These are selective inspirations, not an instruction to replace VenAI's existing framework.

### 33.7 Screenshot index, batch seven (screens 52–58)

| Screen | Uploaded file | Focus |
|---|---|---|
| 52 | `IMG_CC3AA266-2231-47FF-A61C-0EAE0AA3DF7C.jpeg` | OpenHands package layering and design principles |
| 53 | `IMG_40902E2F-A153-4834-91CE-ED8C6F3FFA29.jpeg` | Settings migrations, tool annotations, hooks, judge loops |
| 54 | `IMG_06E3014F-2124-47AA-AC38-A4278F39FF02.jpeg` | File-based agents, plugins, trigger skills, endpoint/events |
| 55 | `IMG_320053E7-B20C-4D53-89F4-58B752B20188.jpeg` | Model profiles, exceptions, workflows, automations, secrets |
| 56 | `IMG_E805070E-4536-4281-A151-F32AC108552E.jpeg` | What not to adopt, revised resource and interface design |
| 57 | `IMG_862CDAAC-8DB1-457D-8AAC-1B414F0FF468.jpeg` | Proposed file-based agent and trigger-based skill manifests |
| 58 | `IMG_74A35386-0329-4C6E-9B50-228189047A91.jpeg` | Hook config, proposed OpenAI-like endpoint, pack manifest, framework comparison |

## 34. Cumulative version history (updated)

- **v0.1:** Nine screenshots, execution, Strands orchestration and early skills.
- **v0.2:** Fifteen total, platform architecture and shared services.
- **v0.3:** Twenty-six total, ADK comparison and proposed SDK/manifest contracts.
- **v0.4:** Thirty-six total, Agno/AgentOS API, workflow and versioning ideas.
- **v0.5:** Forty-one total, Omnara remote tools, journaling, budgets and event APIs.
- **v0.6:** Fifty-one total, cross-framework skill models and VenAI self-service SDK proposal.
- **v0.7:** **Fifty-eight total**, OpenHands SDK/server architecture, typed tool/security annotations, schema migrations, hooks, event journal, agent packs, local/remote parity, and updated verification/POC priorities.

## 35. S3-inspired managed resource architecture and DDL/DML SDK design (batch eight, screens 59–67)

**Added:** December 7, 2026. **Source:** Nine user-provided photographs of a Copilot conversation: S3/Boto3 analogy; unified resource API; control/data/management planes; resource envelope; creation and consumption paths; inventory and policy; imperative agent CRUD/DDL and run/DML. This is **design research**, not proof that the proposed VenAI SDK or management model exists. The repository capabilities mentioned are **Copilot-reported**, not independently inspected.

### 35.1 The central insight: the platform owns resources; SDKs are interfaces

**Copilot proposal:** Instead of starting with `venai-sdk`, define a **canonical resource model and resource API**, then allow different interfaces (Python/TypeScript SDKs, CLI, UI, YAML/apply, REST, optional IaC) to act on it. This is a useful architectural reframing of the user's analogy to Amazon S3.

- **Control plane:** create, read, list, validate, update drafts, publish, promote, grant access, tag, deprecate, retire; manage immutable revisions and current-environment pointers.
- **Execution/data plane:** `run`, `stream`, `run_batch`, `run_inline` (restricted), cancel, resume, approve; capture run/session state and tool execution.
- **Management/governance plane:** inventory, lineage, cost allocation, budgets/quotas, posture/evaluation gates, retention, audit, event notifications, SLOs and operational telemetry.
- **Clients:** same APIs reachable through UI, Python SDK, TypeScript SDK, CLI, Git/YAML, automation and, potentially, IaC. AI agents creating other agents are merely highly privileged API clients, not a special unrestricted execution path.

**Evaluation:** Agree with API/resource-first. Do **not** implement a universal, free-form resource CRUD endpoint first. Introduce a shared envelope and resource-kind-specific validators, authorization and lifecycle rules. `Agent`, `Tool` and `Flow` are distinct domain objects with different dependency, approval, runtime and deletion semantics. Generated OpenAPI clients support consistency; a hand-crafted ergonomic layer may provide `client.agents.create()` and fluent run helpers on top.

**Important architectural correction:** Agent resources are not equivalent to S3 objects. Agents call external systems, incur variable spend, may access sensitive data and may produce nondeterministic effects. Therefore policy evaluation, execution authorization, output validation, cost limits, dependency pinning, run journals and approval cannot be mere metadata decorations.

### 35.2 Evidence from the screenshots, separated by confidence

| Source idea | Status | Engineering interpretation |
|---|---|---|
| Agent, flow, prompt and guardrail definitions already exist in DynamoDB | **Copilot-reported repository finding** | Reuse existing models and management endpoints, but inspect actual data schemas, route behavior, ownership checks and migrations before coding |
| `StrandsAgentModel` has `agent_id`, `version_id`, `prompt`, `tools`, `llm_id`, `active`; `app_settings/agents` creates/updates | **Copilot-reported** | A CRUD façade appears feasible, but existing persistence is not evidence of safe self-service draft/publish or direct invocation |
| Cedar, grants, data scopes, retention, eval and cost ledgers already exist | **Copilot-reported** | Reuse these systems, but central enforcement must be tested on every execution path; previous screenshots report opt-in or app-owned checks |
| `AgentSpec` with `apiVersion/kind/metadata/spec/status` | **New VenAI design proposal** | Good inspiration from Kubernetes-style API conventions; choose a stable wire schema, and avoid exposing mutable status in client create/update operations |
| CLI, Python, TypeScript, REST, IaC and UI all manipulate the same resource | **Design recommendation** | Aim for semantic equivalence with shared validation; feature parity need not be automatic or immediate |
| `agents.create`, `validate`, `publish`, `set_current`, `run`, `run_inline` | **New VenAI API proposal** | Implement a guarded, minimum viable subset first; inline execution should not silently bypass production governance |
| Immutable published versions and independent current alias | **Design recommendation** | Prefer immutable content/revision and explicit environment promotion; resolve and pin all transitive approved dependencies at run start |
| Fleet inventory, resource tags, posture checks, quotas and lineage | **Design recommendation** | Extend existing tagging/cost/audit capabilities, with separate hard-blocking controls and advisory signals |

### 35.3 Resource kinds and a minimum viable contract

**Recommendation:** Implement only `Agent`, `Tool`, and `Flow` as first-class user-managed resource kinds for the first end-to-end POC. Treat model profiles, policies, prompt templates and evaluation suites as **platform-approved references** in v1, even if they are managed resources internally. Add `Skill`, `Pack`, `Schedule`, `KnowledgeBase` and `Team` later as demand warrants.

Illustrative agent wire representation (not a real endpoint or approved VenAI schema):

```yaml
apiVersion: venai/v1alpha1
kind: Agent
metadata:
  name: contract-summarizer
  workspace: legal-ops
  labels:
    cost-center: legal
    data-classification: confidential
  annotations:
    purpose: contract-intake
spec:
  instructionsRef: prompt:contract-summary@7
  modelProfileRef: profile:balanced@2
  toolRefs:
    - tool:read-document@3
    - tool:knowledge-search@5
  limits:
    maxSteps: 8
  evaluationSuiteRef: eval:contract-golden@4
```

**Server-owned fields returned on GET only:** `id`, `createdAt`, `createdBy`, `updatedAt`, `resourceVersion`/ETag, `publishedRevision`, `currentDeployment`, `status.posture`, `status.lastEvaluation`, `status.lastRun`, `status.cost`, `status.conditions`. Do not allow callers to assign trusted `createdBy`, `approved`, `evalPassed`, or `status.posture`. These are computed from authenticated requests and controlled system processes. Names need workspace uniqueness, not global uniqueness.

**Versioning should be deliberately split:**
1. `apiVersion` or `schemaVersion`: version of input format and compatibility contract.
2. `resourceVersion` / ETag: optimistic-concurrency token, changes on edits.
3. `revisionId`: immutable, content-addressed or server-generated published agent definition revision.
4. `deploymentAlias`: mutable environment pointer (e.g. `dev`, `prod`) to an approved revision.
5. `run.pinned`: immutable list of resolved transitive dependency revisions, including tool implementation and model profile resolution.

`metadata.version: 13`, `status.current: true` in the screenshots are **not adequate by themselves** because they mix mutable resource record state with immutable release identity and make lifecycle conditions ambiguous. Kubernetes' `metadata/spec/status` distinction is worth borrowing, not copying blindly.

### 35.4 DDL, DML and management verbs

| Class | Proposed operations | Rationale and controls |
|---|---|---|
| Agent definitions / DDL | `create`, `get`, `list`, `validate`, `update_draft`, `diff`, `list_revisions`, `publish`, `promote`, `deprecate`, `retire`, `clone`, `export` | Immutable releases; optimistic concurrency; RBAC/Cedar checks; evaluation and policy gates; dependency reference integrity |
| Tool definitions / DDL | `register`, `inspect`, `validate`, `test`, `publish`, `grant`, `revoke`, `deprecate` | Trusted execution adapter, input/output JSON Schema, side-effect classification, secret references, approvals and network policy |
| Run operations / DML | `invoke`, `run_batch`, `get_run`, `list_runs`, `events`, `cancel`, `resume`, `resolve_approval` | Run-specific auth, quotas, pinned versions, idempotency keys, durable state, event journaling; side-effect replay protocol |
| Management | `tag`, `grant`, `revoke`, `set_budget`, `set_quota`, `usage`, `dependencies`, `posture`, `audit`, `notifications` | Organization visibility and stewardship, with server-managed outcomes |
| Advanced / restricted | `run_inline`, `create_agent_as_tool`, bulk `apply`, IaC provider | Require separate privileges and sandbox/ephemeral restrictions; not part of baseline production self-service |

The SQL DDL/DML analogy is useful for explaining APIs, but **agent invocation is not ordinary database DML**. Treat it as a long-running compute operation that needs a distinct `Run` resource and audit record.

### 35.5 A compact, typed Python client contract (proposed)

```python
from venai import Client, AgentSpec, ToolRef

v = Client(workspace="legal-ops")
agent = v.agents.create(
    AgentSpec(
        name="contract-summarizer",
        model_profile="balanced",
        instructions="Summarize contracts with citations.",
        tools=[ToolRef("read-document"), ToolRef("knowledge-search")],
    ),
    idempotency_key="legalops-contract-agent-v1",
)
report = v.agents.validate(agent.id)  # structured findings, not an approval
if report.ok:
    revision = v.agents.publish(agent.id)  # server must verify policy/eval gates
    v.agents.promote(agent.id, revision.id, environment="prod")
run = v.agents.invoke(agent.id, input={"document_uri": "s3://example/contract.pdf"}, environment="prod")
for event in v.runs.events(run.id):
    print(event.type)
```

This example is illustrative, not runnable against today's VenAI. In a real implementation, `publish` and `promote` should have distinct authorization checks and return asynchronous operation resources if evaluation or deployment takes time. `validate()` cannot be trusted as the sole gate because a client can simply skip it.

A separate `venai apply -f agent.yaml` command should **translate declarative state into those same APIs**. For the first version, avoid building a full Kubernetes-style reconciler or Terraform provider. Support deterministic preview/diff and one-resource upsert initially. Add multi-resource dependency ordering only when needed; make partial failure explicit instead of promising atomic batch changes.

### 35.6 Suggested HTTP contract and error semantics

| Method / path (illustrative) | Operation | Notes |
|---|---|---|
| `POST /v1/workspaces/{w}/agents` | Create draft | `Idempotency-Key`; no arbitrary caller-chosen trusted owner/status |
| `GET /v1/workspaces/{w}/agents/{id}` | Inspect resource | Returns ETag/revision references; no secrets |
| `PATCH /v1/workspaces/{w}/agents/{id}` | Update draft | `If-Match`/ETag, return `409 Conflict` or `412 Precondition Failed` on mismatch |
| `POST /v1/workspaces/{w}/agents/{id}:validate` | Dry-run checks | Structured diagnostics; validation is not security clearance |
| `POST /v1/workspaces/{w}/agents/{id}:publish` | Create immutable revision | Server enforces evaluation, authorization and approval |
| `POST /v1/workspaces/{w}/agents/{id}:promote` | Advance env alias | Optimistic pointer update and audit event |
| `POST /v1/workspaces/{w}/agents/{id}/runs` | Execute | Resolve and pin approved revision; return run ID |
| `GET /v1/runs/{runId}` | Poll | Typed states, cost/trace references, no cross-workspace leakage |
| `GET /v1/runs/{runId}/events?after={seq}` | Incremental events | Cursor semantics, retention, privacy and ordering specified |
| `POST /v1/runs/{runId}:cancel` | Request cancellation | Best-effort cancel; explicit terminal state after worker acknowledges |

**Operational controls:** retry-safe create/publish/run requests require *application-level* idempotency keys scoped by workspace/action/parameters. DynamoDB's transaction client tokens only have a bounded 10-minute window and do not replace durable application deduplication. Use DynamoDB conditional writes for version checks and short cross-item transactions only where warranted.

**SDK implementation:** FastAPI/Pydantic can generate OpenAPI; use OpenAPI Generator for a baseline Python/TypeScript transport client. Retain handwritten ergonomic wrappers, pagination, long-running operation helpers, streaming, typed errors and sensible retries. Do not promise automatic UI/CLI/IaC parity, because resource presentation and workflows differ.

### 35.7 How to build this on the reported VenAI stack

**A feasible incremental architecture:**

1. **Agent resource façade** over `StrandsAgentModel` and `app_settings/agents`, translating external `AgentSpec` into internally validated legacy models. Avoid a breaking migration of every app's data on day one.
2. **Workspace-aware authorization** via existing Entra/Cedar/resource grants and `DataScopedModel`, applied on create, read, update, publish, invoke, dependency resolution and run inspection.
3. **Draft + revision + alias data model** in DynamoDB; keep latest/current pointers separate from immutable revision records and use conditional writes to advance them.
4. **Existing Strands builder** constructs agents only from resolved approved snapshots; the API should not accept arbitrary executable dotted paths from untrusted callers.
5. **Direct agent run endpoint** reuses the underlying invocation logic, but must not bypass input/output guardrails, token accounting, evaluation overrides, audit or group-scoped data access merely because it skips a flow.
6. **Run journal + durable worker integration** only after baseline creation and invocation works. For recovery, distinguish idempotent tasks from side-effecting actions; no claim of exactly-once execution without a separate result/commit protocol.
7. **Control-plane inventory and posture** aggregate existing audit, cost, tags, model resolution and evaluation outcomes. Keep a hard gate for policy failures and advisory warnings for nonblocking posture findings.

**No AWS AgentCore managed agent services.** Preserve VenAI's self-managed Strands execution and DynamoDB/S3/Lambda/K8s resources. AWS infrastructure primitives can be used but are not an external agent runtime/control plane.

### 35.8 Engineering tradeoffs and refinements to the Copilot proposal

**What to adopt:** The S3 analogy as product model; a uniform, versioned resource contract; SDK and YAML equivalence; independent run resources; tags/cost/owner inventory; version-locked promotion; well-defined `create/validate/publish/invoke` verbs; explicit lifecycle; capability discovery.

**What to revise:**

- The API, not Python `AgentSpec.model_validate`, is the **trust boundary**. Client-side parsing is helpful UX but never sufficient for production permission checks.
- A resource API is the **source of authority**, but revisioned Git/YAML can remain the **source of desired state** for deployments. Use reconciliation/diff semantics instead of declaring only one 'source of truth' in all senses.
- `validate()` should produce a report, not automatically certify a resource forever. `publish()` must recheck against the exact candidate revision and current policy/evaluator versions.
- Separate immutable release revision from mutable workspace deployment alias and from an individual runtime invocation snapshot.
- Blocking policy violations, advisory posture scores and evaluation quality metrics are different concepts; don't fuse them into one `status.posture=ok` flag.
- Do not infer that agents can always run in-process: the screenshot set reports Lambda/K8s workflows and app-specific execution semantics. Select execution backends based on timeouts, data access, workload and required durability.
- Resist `run_inline` in production unless it undergoes the same governance and resource controls as a published agent. Early iterations can confine it to nonproduction/workspace sandboxes with strict quotas.
- Avoid cross-workspace permissions inherited from resource names or labels. Every referenced tool, skill, knowledge source and data request needs an explicit enforceable grant.
- Soft delete should block *new* use, preserve historical audit, and handle dependent live aliases/schedules; existing runs may need a documented grace period or cancellation policy.
- `create` operations should be idempotent and race-safe; `update` should reject stale ETags; promotion should be atomic and logged.

### 35.9 Prioritized POC: build the narrowest end-to-end resource service

**Phase A (minimum viable platform, avoid a big-bang rewrite):** Pick one existing Strands agent and one approved read-only tool. Introduce schema-backed `AgentSpec`, `AgentRevision`, `DeploymentAlias` and workspace ownership. Expose create/get/list/validate/publish/promote/invoke. Add a thin typed Python client and `venai apply -f` that uses the same API. Verify no edit to central `FUNC_MAP` is needed for each new resource.

**Phase B (production trust):** Enforce Cedar grants, allowlisted tool/model resolution, guardrail hooks, request-scoped data permissions, evaluation gates and audit on direct agent calls. Test malicious prompt instructions, unauthorized tool calls, cross-tenant reads, invalid model profiles, stale ETags, repeated idempotency keys and skipped validation calls.

**Phase C (operate and extend):** Add run history/events, budget quotas, per-agent cost and quality dashboards, dependency/impact analysis, external team-owned tool registration, approval flows and revocation. Next evaluate skills/packs and optional IaC providers.

**Acceptance tests:** A second team independently creates and promotes an agent using only workspace privileges and a published VenAI SDK; uses it from REST and CLI without a `ven-ai-be` code change; cannot invoke a forbidden tool or see another workspace's run; a repeated create key doesn't create duplicates; concurrent edits conflict rather than overwrite; old published revision remains runnable and inspectable after draft updates; audit identifies actor, pinned version, model, tools, evaluated policy and cost.

### 35.10 New risks and decisions for the architecture review

1. **Resource domain:** Do we start with only `Agent`, `Tool`, `Flow`, or treat `Application`/`Workspace` and model profiles as v1 authorable kinds? Keep initial scope small.
2. **Deployment architecture:** Do legacy apps remain on existing `FlowModel` while newly defined agents gain the resource API? Strongly prefer backward-compatible façade first.
3. **Versioning:** Should current pointers be per environment, workspace and channel? Define rollback and unpublish behavior.
4. **Source-of-desired-state:** Code-first SDK, Git/YAML apply, or UI all submit to same server. Which can update production, and which require protected approval?
5. **Runtime:** Synchronous limits, asynchronous job resource, event stream, batch semantics, data retention and worker recovery must be separate explicit contracts.
6. **Creation privileges:** Can an agent itself create other agents? Initially deny production autonomous publication; allow controlled draft generation with delegated scope and full audit.
7. **Deletion and access:** Define soft-delete, grant revocation on archived revisions, impact analysis and schedules.
8. **Pricing/quotas:** What quota hierarchy is enforceable at the inference gateway, and how is in-flight spend reserved/accounted?

### 35.11 Sources and verification (December 7, 2026)

**External documentation checked for architectural patterns, not VenAI implementation:**

- Kubernetes API conventions, separate `metadata`, desired `spec`, observed `status`, optimistic concurrency / `resourceVersion`: https://cos.googlesource.com/third_party/kubernetes/+/2306992b7ea02696c06fcb39d223f01477070add/docs/api-conventions.md
- Kubernetes API server architecture and server-side apply intent: https://github.com/kubernetes/apiserver/blob/master/ARCHITECTURE.md
- DynamoDB versioning, conditional writes and optimistic locking: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/BestPractices_ImplementingVersionControl.html
- DynamoDB transaction idempotency and its documented window: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html
- OpenAPI Generator supported Python/TypeScript client generation: https://github.com/OpenAPITools/openapi-generator
- S3-specific analogies remain **analogies**; no AWS S3 implementation detail creates agent functionality automatically.

**Source photograph index, batch eight:**

| Screen | Uploaded file | What is visible |
|---|---|---|
| 59 | `IMG_AC3B662A-CAB2-4CFC-9B1E-40B2AD796D4D.jpeg` | S3 managed resources vs VenAI resources, controls, access, versions and tagging |
| 60 | `IMG_6A0D6595-7941-4231-B00C-56312AD9BAE2.jpeg` | One resource API feeding many interfaces; control/data/management planes |
| 61 | `IMG_331E8744-7827-4217-9DFA-F6028C94DECA.jpeg` | Resource envelope, spec/status, lifecycle, reported usage |
| 62 | `IMG_43ED8723-87D1-4C28-816E-C712B68FB15C.jpeg` | Creation/usage paths, analogy breaks, dependency and policy consequences |
| 63 | `IMG_BA4F2085-B374-410A-907F-090A99E1EF11.jpeg` | Inventory, posture, lineage, phased API and IaC proposals |
| 64 | `IMG_7D2E4F4E-8E41-49F7-9DDB-7787F04989EE.jpeg` | DDL/DML feasibility, existing model and missing lifecycle controls |
| 65 | `IMG_AF2567E9-A97B-40F6-AA42-14EDC4FE28D9.jpeg` | DDL/DML verb mapping and illustrative agent create SDK |
| 66 | `IMG_F3005C5F-139B-4885-8295-AC38BF4C996E.jpeg` | Publish, runs, etags, inline execution, file vs code tradeoffs |
| 67 | `IMG_36998158-C24A-4B4A-8C6B-1321B879E150.jpeg` | Design rules, one canonical schema, production gates and decisions |

## 36. Cumulative version history (updated)

- **v0.1:** 9 screenshots, execution/Strands baseline.
- **v0.2:** 15 screenshots, shared platform services and app architectures.
- **v0.3:** 26 screenshots, Google ADK and agent/flow/app YAML ideas.
- **v0.4:** 36 screenshots, Agno lifecycle/runtime/workflow patterns.
- **v0.5:** 41 screenshots, Omnara remote tools/journal/budgets.
- **v0.6:** 51 screenshots, skills and self-service SDK foundation.
- **v0.7:** 58 screenshots, OpenHands and engineering contracts.
- **v0.8:** **67 screenshots total**, S3-inspired resource model, DDL/DML API design, versioning and lifecycle, Python client vs file-based authoring, resource governance/inventory and phased proof of concept.


## 37. Platform hardening before SDK expansion: Strands, platform services, and storage (batch nine)

**Source set:** Nine additional photographs, screens 68–76. They contain a Copilot investigation of VenAI's custom evaluation, guardrails, observability and orchestration, two comparison tables (VenAI vs Strands and broader platform readiness), a suggested spike protocol, and a sequence of foundational improvements. This section extends, rather than replaces, sections 1–36. **Evidence classes:** **Reported** means the screenshot describes Copilot's repository inspection; **Verified externally** means an official public source was checked as of December 7, 2026; **Recommendation** means a VenAI design decision for discussion. We did not execute the internal repository.

### 37.1 The question underneath the SDK question

The current objective is **not simply to reduce handwritten code**. It is to make platform capabilities consistent and upgradable so that one centrally managed model gateway, one authorization path, one tracing contract, one evaluation contract, and one agent/runtime configuration apply whether the caller is an internal VenAI application, a team-developed managed agent, an external application, the CLI, or a future Python/TypeScript SDK.

A useful decision rule is **own the policy and lifecycle semantics; reuse mature implementations of mechanics through small, testable adapters**. Examples of semantics VenAI should own: team ownership and data scope, Cedar authorization decisions, approved model profiles, approved tool grants, resource lifecycle and promotion, evaluation gates, run history, cost attribution and budgets, approvals, audit and retention. Examples of mechanics to evaluate rather than rewrite: agent loops, provider APIs, telemetry transport, token/accounting hooks, evaluation metric implementations, session/context helpers, and MCP transport. Calling something a "port" does not make it reusable until it has a stable contract, an integration test and at least one real implementation.

**Reported repository sizes from the first screenshot, not code measurements independently verified here:** `app/evaluation` approximately 83 Python files / 15.9k non-test lines; orchestration approximately 45 files / 11k lines; `aws_components` around 25 files / 4.1k lines; `gen_ai/guardrails` around 18 files / 2.6k lines. The observability directory was **not sized or fully inspected** in that screenshot. These numbers are discovery leads, not reasons alone to replace code.

### 37.2 Reverification and important corrections (December 7, 2026)

1. **Strands is a practical candidate for runtime hooks and telemetry.** Current Strands documentation describes lifecycle hooks for model/tool/agent events and OpenTelemetry-based tracing. This supports experimenting with replacing duplicate custom instrumentation, but it does not demonstrate that the application's bespoke business events are all emitted automatically. [Official hooks](https://strandsagents.com/docs/user-guide/sdk/agents/hooks/) | [Official traces](https://strandsagents.com/docs/user-guide/sdk/observability-evaluation/traces/).
2. **Harness is a preassembled agent, not a multi-tenant platform-services layer.** Its documented defaults cover tools, context-window management, sessions/memory, prompt caching and a system prompt, and it returns a standard Strands Agent. Any adoption must explicitly disable or substitute unsafe defaults and preserve VenAI's tools, tenant scoping, approved models and retention. [Official harness](https://strandsagents.com/docs/user-guide/harness/) | [Configuration](https://strandsagents.com/docs/user-guide/harness/reference/configuration/).
3. **Strands Evals exists and should be compared with the current DeepEval adapter, not presumed to replace the evaluation control plane.** Current Strands Evals documents experiment execution, cases and programmatic or CLI invocation. VenAI can retain its datasets, evaluations schedule, experiment metadata, promotion logic and human review while adapting the metric implementation or trajectory evaluator. [Strands Evals documentation](https://strandsagents.com/docs/user-guide/evals-sdk/) | [Open source](https://github.com/strands-agents/evals).
4. **There is a significant potential Strands version gap.** Screenshots report `strands-agents~=1.8.0`. PyPI lists Python package **1.69.0 released December 3, 2026**, newer than the 1.68 number visible in one Copilot comparison. These are separate from the independently versioned `strands-harness` package. The installed/locked version, not the public docs, determines what runs in VenAI. [PyPI releases](https://pypi.org/project/strands-agents/) | [Strands changelog](https://strandsagents.com/changelog/).
5. **Human-in-the-loop features need both SDK and platform evaluation.** Strands documents interrupts/interventions, including a `HumanInTheLoop` handler. They can support the mechanism inside an agent. A VenAI `Approval` resource still needs durable persistence, authorization, reassignment, timeout policy, audit and worker recovery independent of a running Python process. [Human in the loop](https://strandsagents.com/docs/user-guide/sdk/agents/interventions/human-in-the-loop/) | [Interrupts](https://strandsagents.com/docs/user-guide/sdk/interrupts/).
6. **Bedrock Guardrails are existing provider controls, not comprehensive authorization.** The `ApplyGuardrail` API can evaluate content independently; Converse can apply a guardrail to configured message content, but the official Converse documentation distinguishes coverage across content locations, including tool-result handling. IAM also supports enforcing a particular Bedrock guardrail on inference requests. These do **not** authorize tool execution, verify source-data entitlements, or ensure all remote model routes use an equivalent check. [Independent API](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-independent-api.html) | [Converse coverage](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-use-converse-api.html) | [IAM guardrail enforcement](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-permissions-id.html).
7. **OpenTelemetry is the portability layer; the exact GenAI semantic conventions still evolve.** Keep a versioned VenAI canonical run-event schema and map it into OTLP and selected GenAI attributes. The official GenAI convention project marks significant parts of the specification as **Development**; do not treat every `gen_ai.*` field as a frozen long-term database schema. [GenAI semantic conventions](https://github.com/open-telemetry/semantic-conventions-genai).
8. **DynamoDB storage impacts design.** AWS documents a **400 KB maximum item size**. Large prompts, traces, step outputs and session history should live behind S3 references, while DynamoDB stores bounded metadata, aliases, indexed state and event pointers. Use conditional writes for deduplicated state transitions and optimistic concurrency; DynamoDB alone does not provide automatically safe replay of external side effects. [DynamoDB constraints](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html).

### 37.3 Table 1. VenAI today vs Strands SDK/Harness, recommendations and storage changes

The "today" column below is **Copilot-reported**. The Strands column summarizes externally documented building blocks where possible. Storage changes are proposed, not instructions to create a table for every domain concept.

| Domain | VenAI today (reported) | What Strands SDK/Harness offers | What VenAI should do | DynamoDB / S3 consequence |
|---|---|---|---|---|
| Agent definition | `StrandsAgentModel`, keyed by agent and version; prompt, tools, `llm_id`, params and some pipeline fields are inline | Typed `Agent` construction, tools, hooks, limits, context and optional harness defaults | Build a validated, versioned `AgentSpec`; compile the stored spec into a Strands Agent with central policies applied | Add `schema_version`, workspace, draft/published status, limits and pinned dependency refs; migrate old records on read |
| Managed Bedrock agents | Separate `AgentModel` for action groups, model, orchestration instruction | Strands agent is a different agent runtime | Keep separate implementation adapters behind one AgentRuntime contract, not falsely assume interoperability | Type/engine discriminator and adapter-specific spec fields |
| Prompts | Inline strings plus `PromptTemplateModel`, with uneven reuse | System prompts and caching/context mechanisms | Permit versioned prompt references and preserve temporary inline compatibility; pin at release/run | Prompt revisions, content hash and optional S3 body ref; no forced bulk migration |
| Tools | Python dotted-path allowlist in `tool_manifest`; MCP server configs elsewhere; no standalone first-class internal tool records reported | `@tool`, schema metadata, tool hooks, agents-as-tools, MCP integrations | Introduce typed ToolSpec/registry with approval, ownership and behavior metadata; keep tool allowlist and Cedar as enforcement | Start with registry items or extensions, not necessarily a new physical table; version tool schemas; store endpoint references rather than credentials |
| Skills | No runtime `SkillModel` reported | AgentSkills plugin / harness skills with on-demand loading | Pilot 3–5 skills on a large prompt, compare inlined vs fetched; separate instructions from executable tools | Skill revisions + S3 attachments if pilot succeeds, pinned references in AgentSpec |
| Guardrails | Bedrock guardrail config plus custom wrappers; some application-invoked checks | Hooks/interventions and provider integration points, not tenant-policy replacement | Central GuardrailPort and mandatory checkpoints on input/output/tool-result paths; separate policy from content safety | Guardrail/policy version refs and redacted decisions in run events; never store secrets or full private content by default |
| Model gateway | Several LLM call paths, per-app inference profiles, mixed custom throttle/cost wrapping | Model provider abstraction, instrumentation, limits | Build one ModelClient contract for allowed inference, pricing, profile resolution, cost accounting and optional fallback | Versioned model profile reference; per-run resolved model/region; immutable billing facts |
| Generic flows | Sequential `FlowModel` with dormant parallel/conditional fields | Graph and agents-as-tools; Harness is not a durable workflow engine | Keep existing flows; add per-step retries/timeouts first, then conditional/parallel/map when tests justify; Step Functions remains option for durable fan-out | Graph spec revision, node IDs, checkpoints and bounded step-state pointers in S3 |
| Multi-agent | Generated agent-as-tool wrappers, bespoke thread pools | Native agent-as-tool, graph/swarm patterns and orchestrator hooks in newer SDK docs | Pilot native delegation for one app behind AgentRuntime; enforce max depth, child count and budgets | Capture parent run ID, subagent version and per-child cost/run span |
| Sessions | Request-level state and `orchestrationPipe`; persistent conversational session not universal | Session/context and memory implementations | Make sessions optional; needed for chat agents, not every batch document run | New session access pattern only if a use case needs it; potentially Dynamo metadata + S3 history |
| Human review | Many per-app HITL models and UI conventions | SDK interrupts and human-input mechanisms | Generic durable Approval resource, keep existing drawers as adapters during migration | Indexed approval records (run, step/tool, assignee, deadline) with secure resume token and idempotency |
| Observability | Reported EMF, structured logs, execution history, custom hooks and some OTEL; directory not audited in screenshot | OTEL traces, model/tool spans, token metrics, lifecycle hooks | Canonical run events and OTLP exporter; reuse Strands spans, retain VenAI business events | Run summary/index in Dynamo; detailed trace/event payload in log store or S3 with retention and masking |
| Evaluations | Broad custom datasets, schedules, promotion, optimization, adapter to DeepEval | Strands Evals and telemetry-driven trajectory analysis | Preserve VenAI's evaluation management; implement `Evaluator` adapter SPI, add trajectory cases and CI gate | Eval result references release revision/run IDs and metric implementation version |
| Publishing | `version_id` / `active` flags, no general immutable release contract reported | Not an SDK framework service | Add draft → validated → immutable published revision → environment alias with gate, rollback and conflict checks | Immutable revision + separate pointer/alias item, conditional update and audit |
| Resource catalog | MCP catalog, disparate agent/tool/prompt records | Skills and tools discoverability, modular registration | One per-workspace catalog and policy-filtered capability discovery | Index by resource kind/owner/grants; avoid hot partitions and unbounded `list` scans |
| Harness adoption | Not currently used according to screenshots | Preassembled single agent with overrideable default tool/context/memory behavior | **Selective pilot only** on an open-ended assistant; never enable default shell/web/file tools by accident | No new store required unless choosing harness sessions/cache; map all persistence to VenAI retention requirements |

**Trade-offs:** References and pinning improve composition, reproducibility and evaluation attribution, but add dependency resolution and permission checks. Store a compiled or manifest-hash snapshot with each release/run so execution is not vulnerable to mutable aliases mid-run. A separate DynamoDB table is justified by access patterns, isolation and throughput, not by the mere existence of a new class. Avoid duplicating Strands telemetry and custom middleware unless it carries a business-specific requirement the SDK omits.

### 37.4 Table 2. Platform changes to make *before* a self-service SDK

| Capability | Current constraint (reported) | Inspiration | Recommended change | Gate / priority |
|---|---|---|---|---|
| Stable API and resource envelope | Large hand-maintained router, inconsistent resource registration | Agno REST, Omnara platform config, S3/Kubernetes patterns | Stable `metadata/spec/status`, per-workspace resource operations, versioned OpenAPI; route discovery instead of editing a large central map | P1: a resource can be created/read without app-specific backend edits |
| Typed specs and schema evolution | Version IDs but limited schema-version/upgrade strategy | OpenHands migrations, ADK config | `schema_version`, tolerant migration loader, explicit compatibility tests and diff | P1: old agent records still load after upgrade |
| Version and release lifecycle | Active flag with mixed references | Agno drafts/publish, Omnara pinning | Drafts, immutable published revisions, alias/promote with policy and eval gate | P1: rollback restores prior working behavior |
| Direct managed-agent run API | Existing paths reportedly route many agents through flows | Omnara/Agno run APIs | `POST agents/{id}/runs` with exact snapshot, identity, tool and model checks | P1/P2: direct run cannot evade flow-level controls |
| Canonical telemetry and cost | EMF, logs, OTEL and run history not one consistent schema | Strands traces, OTLP, OpenHands events | One run and correlation envelope across Lambda/K8s/Strands/model/tool, with exporter adapters | P1: end-to-end trace and accurate total cost for each run |
| Model access consistency | Multiple inference paths, duplicate accounting/throttle/guard behavior | Strands models; Bedrock IAM guardrail enforcement | Central `ModelClient`, shared profile registry and hard policy checks | P1: deny unauthorized/unguarded call on every route |
| Evaluation as upgrade gate | Strong evaluation product but tailored runners/adapters | Strands Evals, DeepEval, Agno cases | `Evaluator` port, goldens, trajectory cases, no-side-effect eval mode, gated release in CI | P1: upgrades show no unacceptable quality/cost regressions |
| Generic approvals | App-specific HITL tables/registries | Strands HITL, Agno workflows, Omnara approvals | Generic approval with event-backed pause/resume, reassignment and timeout | P2: second review action is idempotent, unauthorized reviewer denied |
| Durable run journal | Step outputs and history, but no complete replay contract | Omnara journaling, OpenHands events | Append-only run journal, version snapshot, step checkpoint, idempotent resume and unknown-outcome states | P2: process killed mid-run can recover without duplicate writes |
| Tool registry and remote tools | Dotted-path allowlist plus MCP consumption | Omnara remote tools, OpenHands annotations | Typed ToolSpec, grants, side-effect labels and approved team-hosted worker option | P2: independent team can register safe tool without code merge |
| Flow execution | Sequential generic executor | ADK/Agno workflows, Strands Graph, Step Functions | Start with retries/timeouts; selectively support conditions and bounded parallel/map | P2: correctness with joins, timeout and retries validated |
| Governed sharing and budgets | Cedar/scoping exist, cost ledger but hard quotas uncertain | Omnara grants/budgets | Workspace grants, per-tool permission, run/agent quotas and budget enforcement in gateway | P1/P2: budget rejection occurs before paid model call |
| Agent skills/packs | Runtime skills not modeled; huge prompts | Strands/ADK/Agno skills, OpenHands plugins | Pilot skill loading; only if worthwhile add versioned skill/pack registry | P3: eval supports per-skill quality, latency and cost comparison |
| SDK and developer tooling | No dedicated client SDK or local run loop reported | ADK local dev, typed API clients | Generate transport client; hand-design Python facade; file/CLI/UI same backend validation | P3: new team ships agent without editing `ven-ai-be` |
| Interop and schedules | MCP catalog consumes external tools; triggers app-specific | MCP, A2A, Agno schedules | Later: expose agents as tools, schedules and event hooks | P4: observable, permissioned, version-pinned integrations |

**Change in recommended sequence:** Unlike a pure resource-API-first effort, the screenshots make a reasonable case for establishing **security and quality contracts alongside the first resource API slice**. Do not defer all runtime instrumentation or guardrail consolidation until after client SDK release. Equally, do not block a thin read-only SDK on a multi-month rewrite: existing resources can be queried safely while write/publish/run APIs mature.

### 37.5 Suggested foundation architecture (proposal, not a deployed diagram)

```text
UI / CLI / Python SDK / TypeScript SDK / IaC / external app
              |
      Resource API + authN/authZ
              |
  AgentSpec / ToolSpec / FlowSpec / Policy refs
              |
        compiler / validator
              |
     immutable published revision --------> DynamoDB registry + alias
              |                                 S3 large payloads
      Managed Run API (sync/async/batch)
              |
    InvocationContext (workspace, identity, grants,
    data scope, budgets, release snapshot, correlation IDs)
              |
     AgentRuntime / FlowRuntime adapters
       |                     |
     Strands agent          flow/Step Functions/K8s
       |                     |
  ToolExecutor -- per-tool policy/approval/idempotency
       |
  ModelClient -- model profile + Bedrock guardrail + quotas
       |
  canonical events -> run journal / audit / cost -> OTLP + eval
```

**Non-negotiable boundary:** A developer's desired `guardrail` or `model_profile` must only select from resources that the server allows. They cannot turn off platform policy with a request field, a plugin, direct model access, or an unreviewed tool. Every entry point (direct agent run, flow step, child agent, batch worker, external/guest app) must create the same `InvocationContext` and invoke the same policy-enforcement chain. Requests to run provider models outside the approved gateway need explicit policy and credential restrictions; SDK hooks alone are not a security boundary.

**Ports to introduce incrementally, not as a framework rewrite:** `AgentRuntime`, `ModelClient`, `ToolExecutor`, `GuardrailService`, `Evaluator`, `EventSink`, `RunStore`, `ApprovalStore`, `ResourceRegistry`. Prefer explicit composition in an application factory to global monkey-patching or optional runtime hooks that can be skipped. A compile step resolves references, checks grants and emits one executable manifest with a content hash.

### 37.6 Proposed canonical run-event contract and DynamoDB access patterns

A small event envelope should be the basis for observability, evaluations, audit correlation and future SDK streaming. It **does not require putting all events into one DynamoDB item**.

```json
{
  "schema_version": 1,
  "event_id": "evt_01...",
  "run_id": "run_01...",
  "sequence": 27,
  "event_type": "tool.completed",
  "time": "2026-12-07T18:00:00Z",
  "workspace_id": "legal-ops",
  "agent_revision": "contract-summarizer@13",
  "span_id": "span_...",
  "parent_span_id": "span_...",
  "step_id": "extract",
  "tool_ref": "document.read@3",
  "outcome": "success",
  "duration_ms": 412,
  "cost_usd": 0.0000,
  "payload_ref": "s3://approved-run-artifacts/...",
  "policy_decision_ref": "decision_..."
}
```

- **Event taxonomy proposal:** `run.created`, `run.started`, `step.started`, `step.completed`, `model.call.started/completed`, `tool.call.requested/approved/denied/completed`, `guardrail.checked`, `approval.requested/resolved`, `run.paused/resumed/completed/failed`, `cost.recorded`, `eval.scored`. Establish what each event means and its uniqueness constraint. A trace span is not automatically a durable business event.
- **Run index:** `PK=WORKSPACE#<id>`, `SK=RUN#<run-id>` or a separate run table/GSI optimized for workspace/status/date listing. Record release snapshot, budget, status, timestamps and summary pointers.
- **Run journal:** choose `PK=RUN#<id>`, `SK=EVENT#<sequence>` (or an append-only event store with a GSI). Conditional writes ensure a single event at each sequence, with `event_id` dedupe and a bounded source-of-truth for transitions. For high-volume traces, put bulk telemetry in OTLP/log store and an S3 archive instead of forcing per-token records into DynamoDB.
- **Published specs:** resource revision records are immutable and identify dependency revisions. Mutable deployment pointers (`current` per environment) are separate, small records using version/ETag conditional writes; active runs never resolve `latest` during execution.
- **Content refs:** prompt bodies, large tool schemas, snapshots, outputs and approved evaluation fixtures can live in versioned S3 under tenant-scoped access, checksum, encryption and retention. **Never** place complete prompts/tool payloads or personally sensitive contents unredacted in shared telemetry.
- **Approvals:** store one logical `Approval` indexed by run/step/assignee; completion uses conditional state transition `pending → resolved` and an idempotency key. Resume only after server-side Cedar authorization and a verified unexpired run checkpoint.
- **Safe retries:** a read-only tool can usually be retried under policy. For side-effecting tools, call with a stable `tool_call_id` and external idempotency key; a failed worker can leave **outcome unknown**. Do not replay automatically without reconciliation. Exactly-once external side effects cannot be inferred from a DynamoDB lease or workflow checkpoint alone.
- **Data governance:** apply workspace/group scoping, Cedar, audit, key management, TTL/retention and DR policies consistently. Verify existing `VenAIDynamoModel`, `DataScopedModel` and export/import behavior before deciding whether to extend tables or add new ones.

### 37.7 Model, tool and guardrail enforcement matrix

| Checkpoint | What to enforce on server | What to record | Failure behavior |
|---|---|---|---|
| API ingress | Principal, workspace, resource grants, schema, rate/budget admission | Auth decision ID, request/run ID | Deny before creating executable run |
| Prompt/data load | Data-scope grants, classification, prompt/KB version and prompt-injection handling | Content hashes/ref, data provenance (redacted) | Deny or quarantine untrusted content |
| Before model call | Allowed profile/provider/region, Bedrock guardrail and rate/budget restrictions | Resolved model/profile, guardrail ID/version, tokens/cost estimates | Fail closed before paid inference |
| Before tool call | Exact tool grant, arg schema, side-effect classification and approval requirement | Tool revision, decision, normalized/redacted args hash | Deny/pause; never allow the LLM's preference to override policy |
| After tool result | Result schema, sensitive-data handling, untrusted tool-output classification | Result hash, origin, guardrail finding | Redact/filter/deny before reuse by model |
| Before user-visible response | Output validation, sensitive output and required citations/quality gates | Guardrail verdict, output schema result | Block/revise/fail with inspectable reason |
| After run | Cost/accounting reconciliation, trace completion, audit, optional async evaluation | Run summary and immutable event refs | Mark completeness; notify and optionally block promotion |

**Caution:** Do not turn model-based risk classification into the sole policy decision. Use Cedar and approved registry metadata for deterministic authorization; optional model/judge recommendations may route to human review. Likewise, IAM Bedrock guardrail enforcement is defense in depth, not proof that all tool/result/remote inference paths are protected.

### 37.8 Evaluation protocol for platform modernization

Start with two representative application archetypes reported in the screenshots: **IntelliDoc** (linear document extraction) and **Veera** (multi-agent scoring). Add an external/guest-app smoke test before publishing an SDK contract.

**Benchmark each change against the *same* pinned datasets, agent/prompt/model/tool versions and run conditions.** Measure: task accuracy and schema completeness, groundedness, missing/incorrect tool calls, p50/p95 latency, input/output/cached tokens, effective USD per document/run, guardrail decisions, interruptions, error rates, trace coverage, audit completeness, team/tenant isolation, and rollback time. For nondeterministic outputs, use paired repetitions/confidence intervals, not a single-run green check. Keep side-effecting operations out of evaluation or route them to controlled fixtures.

| Spike | Candidate and baseline | Success gate | Rollback/decision |
|---|---|---|---|
| 1. Observability | Strands OTEL and hooks versus current EMF/log/OTEL implementation | Every model/tool/child-agent event attributable to run and tenant; no confidential raw data leak; same cost facts | Disable adapter behind feature flag if trace gaps, excess overhead or unsafe payloads |
| 2. Evaluation | Strands Evals / DeepEval adapter versus current eval pipeline | Golden-set score within approved tolerance, trajectory metrics usable, CI gate reproducible, no unreviewed database writes | Keep current evaluators if candidate adds expense without incremental signal |
| 3. Guardrails | Central GuardrailPort + Bedrock IAM guardrail enforcement versus app-invoked wrappers | Every call path covered; forbidden tool/model blocked even if SDK omitted hooks; audit verdict returned | Retain existing wrapper but enforce same gateway rules until migrated |
| 4. Agent loop | Current Strands 1.8 pin versus controlled upgrade to 1.69; optional Harness configuration | No loss of output accuracy, approved tools, isolation, latency budget, cancellation or cost attribution | Pin old engine via runtime adapter and record API/behavior compatibility |
| 5. Workflow | Existing linear executor versus per-step timeout/retry and bounded conditional/parallel executor | Correct failure/partial success, idempotency, recovery, per-step audit and resource limits | Keep linear path unchanged for unaffected apps |
| 6. SDK readiness | Existing backend CRUD route versus create/validate/publish/run end-to-end resource service | New team ships approved agent without modifying central routing, while denials and promotion gates remain enforced | Expose read-only client until all security and lifecycle gates pass |

**Scoring rubric for adopting a library:** use a 0–3 score per dimension (0 cannot meet, 1 requires major rewrite, 2 meets with adapter, 3 native fit), weighted for (a) tenant/Cedar/data-scope/security, (b) Lambda/K8s runtime and durability, (c) replacement of custom code, (d) tracing/audit/cost fidelity, (e) eval regression, (f) latency/cost overhead, (g) upgrade stability, (h) maintainability. **Hard gates outrank weighted scores**: no passing score excuses cross-tenant leakage, missing approvals, untracked side effects, or bypassable guardrails. Record each spike's ADR with measured results, rejected alternatives, owner, rollback path and upgrade review date.

### 37.9 Roadmap for team discussion, with actionable deliverables

**Foundation F0: baseline and inventory.** Map every model entry point, agent builder, eval adapter, guardrail call, telemetry writer and route. Verify actual pinned dependencies. Produce one run trace across Lambda, worker, agent, tool and model plus current golden quality/cost benchmarks. Confirm whether `app/evaluation` is side-effect free in tests and where tenant data reaches logs.

**Foundation F1: enforce and observe.** Consolidate ModelClient and GuardrailPort with explicit call-site inventory and IAM/credential policy. Define RunContext and stable event types. Add native Strands OTEL telemetry and a cost/export adapter with redaction. Put regression evaluation in CI for one example application.

**Foundation F2: modernize selectively.** Upgrade Strands in a branch, test native agent-as-tool, hooks, interventions and cancellation; compare the Harness only for an assistant workload. Introduce Evaluator and ToolExecutor ports if measured duplication exists. Add per-step retry/timeout for the existing sequential executor without changing old flow semantics.

**Foundation F3: prepare managed resources.** Introduce schema-versioned AgentSpec and immutable revisions, registry and policy-filtered catalog, `validate/publish/promote`, and direct-run policy parity. Add idempotent run ID and approval/journal access patterns only when supporting resumable workflows or remote tools.

**Foundation F4: developer SDK.** Expose consistent OpenAPI, Python and later TypeScript client, `venai init/validate/eval/push`, and optional YAML/GUI authoring. Add remote custom tools, skills, packs, scheduling and richer graphs only after proving the first self-service agent can be managed safely without a VenAI code change.

**Deliverable for the next architecture meeting:** two diagrams (current call-path and proposed enforced call-path), one prototype `AgentSpec` to Strands build adapter, one shared event schema with an example trace, a guardrail coverage matrix by invocation path, a regression-eval scorecard, and an ADR on Strands upgrade vs Harness adoption.

### 37.10 Questions and disagreements to preserve for validation

- **"Everything custom should be rented" is too broad.** VenAI's eval workflows and tenant-aware policies may be genuine platform value. Replace only the metric/judge/instrumentation primitives where a library is demonstrably better.
- **"A single GuardrailPort solves security" is incomplete.** It must cover caller credentials, direct Bedrock access, remote tools, data classification and after-tool-result handling. Server-side checks and IAM enforcement are essential.
- **"One canonical event schema" should not imply one physical event store.** Operational metrics, append-only business events, raw traces and immutable audit may need different retention, throughput and access controls, linked by IDs.
- **"Use Graph to solve parallel flow" is not an automatic choice.** In-process graphs and long-running distributed map/checkpoint workflows have different scaling, retry and failure models. Strands Graph must be assessed against the project's actual installed version and join/error semantics.
- **"One DynamoDB table per model" should not be the default.** Model logical entities separately and choose physical table/index design from query patterns, tenant isolation, size limits, throughput and migration cost.
- **"Strands hook = mandatory enforcement" is unsafe if any call path can bypass it.** Favor a policy-checked gateway and tool dispatcher; hook/intervention callbacks are defense in depth and instrumentation points.
- **Reported bug and documentation leads remain open:** `agent_id` / native `strands_agent` flow config mismatch, agent-as-tool string execution, `FlowModel.execution_pattern` not enforced, evaluation writes to application tables, alleged LangGraph documentation drift, unknown observability directory coverage. Do not silently treat these as fixed.

### 37.11 Source index for batch nine (screens 68–76)

| Screen | Uploaded file | Visible content |
|---|---|---|
| 68 | `IMG_2B27A872-2268-418D-BA86-F70879A8D7EC.jpeg` | What is handwritten, approximate code sizes, own-versus-rent principle |
| 69 | `IMG_4E1EE711-BB2B-4E91-86FD-509EDD753BAB.jpeg` | Recommendations by capability and candidate evaluation rubric |
| 70 | `IMG_7B967351-FEBD-4855-AC5B-06FCFA130B75.jpeg` | Spike protocol, platform foundations and technical debt priorities |
| 71 | `IMG_19FB97A3-C98F-426D-9099-4FA57D3EF2B4.jpeg` | Suggested implementation sequence, caveats, request for two comparison tables |
| 72 | `IMG_CC97029C-2DAA-4A83-967D-70029272B9AA.jpeg` | Existing DynamoDB models and first section of Strands comparison |
| 73 | `IMG_5A04B380-D7B8-47F8-93A6-923E17E2CE31.jpeg` | Agent, prompt, tool, skill, guardrail, model and workflow comparisons |
| 74 | `IMG_6A60744B-9C92-47B7-A6E2-D5836F53B51D.jpeg` | Sessions, approvals, telemetry, evaluation, version and registry comparison |
| 75 | `IMG_325F513D-6A5B-4A18-9B56-A9B6B80B6CFC.jpeg` | Platform readiness table, API/validation/lifecycle/flows/runs/tools |
| 76 | `IMG_E65E72AD-FB94-4D4A-90A7-CAF123F0C527.jpeg` | Platform readiness table, governance, eval, observability, authoring and provider hygiene |

### 37.12 Cumulative version history addendum

- **v0.9:** **76 screenshots across nine batches**. Added platform-before-SDK modernization strategy, current custom code inventory, external verification of Strands/Harness/Evals/HITL and Bedrock/OTel behavior, two detailed comparison tables, resource/storage implications, server-side enforcement matrix, spike evaluation protocol and practical phased roadmap.


# Batch 10: VenAI ideal target state and implementation proposal (screenshots 77–84)

**Version 1.0, architectural proposal. Date: December 7, 2026.** This chapter extends, and does not replace, sections 1–37. Its purpose is to turn the prior platform inventory, SDK research, S3 analogy, architecture critiques, and framework comparisons into one actionable target design. The eight screenshots in this batch are a *Copilot proposal*, not proof of deployed behavior. VenAI facts marked **Reported** originate in the previous screenshot-based code analysis. **Verified external** statements cite public documentation. **Design** decisions are recommendations that require team review and implementation tests.

## 38. Executive decision and what changes from Copilot's proposal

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

## 39. Complete logical architecture and ownership


**Visual companion:** [Target architecture diagram](VenAI_Target_Architecture_v10.png). The detailed, editable diagram logic also appears in Mermaid under section 39.

The canonical diagram is also exported as `VenAI_Target_Architecture_v10.png`. It shows five interacting concerns: experiences, resource control, run orchestration, execution adapters, and platform safety/operations. All user-facing access reaches the same identity and authorization perimeter. **Control-plane actions do not execute arbitrary agent code.** Run initiation resolves an immutable, authorized execution plan; the scheduler chooses a supported execution target; gateways and dispatchers enforce policy for actual model and tool calls.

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

### 39.1 Deployable boundaries: start modular, not microservices everywhere

Keep a *logical* separation now: (1) control API, (2) run API/orchestration, (3) executor workers, (4) model/tool gateway, (5) event and evaluation processors. These can initially share deployment units and existing routers. Split physical services only when scaling, trust, release cadence, or blast-radius evidence justifies it. **Avoid a premature all-new platform rewrite.** Use an anti-corruption adapter over existing `venai_app_router.py`, `FUNC_MAP`, AppRunner and current DynamoDB models during migration.

## 40. Domain/resource model, ownership and lifecycle

### 40.1 The resource envelope and immutable publication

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

### 40.2 Resource catalog and release sequence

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

### 40.3 Configuration inheritance and override boundaries

Effective configuration should be explicit: `platform mandatory baseline` + `workspace defaults` + `published profile` + `agent/flow overrides` + `per-run limited overrides`. Merging is **field-specific**. Strictness, data classification, denied tools and required approvals can only become *more restrictive* at lower levels. Budgets use the minimum applicable remaining allowance. A request cannot silently change a published agent's model, tool list or prompt in production. Approved run-time overrides must be typed, logged, policy-checked and reflected in the pinned plan. Different values across CLI/UI/SDK must not produce different effective policy.

## 41. Execution architecture: agent vs workflow vs batch vs guest app

### 41.1 Four supported execution shapes

| Shape | Primary runtime | Contract and semantics | Existing workloads that inform it |
|---|---|---|---|
| Single managed agent | Strands SDK behind `AgentExecutor`, hosted short-lived or worker | Tool-use loop, bounded steps/tokens/time, optional session, structured output | `strands_agent_builder` and IntelliDoc agent (**Reported**) |
| Deterministic flow and small graph | VenAI `FlowExecutor` with versioned node definitions | Sequential, conditional, parallel/map, joins, retries, partial failure, human-review node | IntelliDoc, Resume Insight, Deep Lens (**Reported**) |
| Durable/large job or fan-out | K8s workers, SQS, AWS Step Functions Standard when suitable | Checkpoints, queue leases, deadlines, retries, redrive, large artifacts on S3 | FundIntel, Veera, Data Refinery, batch pipeline (**Reported**) |
| External / guest integration | Existing VenAI gateway, run/telemetry/HITL APIs, remote tool workers | Team-hosted service uses VenAI model/access/governance; VenAI may not own its internal execution | Existing guest-app layer (**Reported**) |

These are *invocation shapes*, not four incompatible product stacks. Common run IDs, model gateway, tool policy, budget, evaluation and telemetry apply regardless. A flow node may call a managed agent. An agent can use another approved managed agent as a tool. A guest app can invoke a managed agent without being forced to move its own code into VenAI.

**Do not collapse all these shapes into Strands Graph.** Official Strands documentation shows Graph for in-process dependency routing, while application logic remains responsible for persistence and failure policy. Existing Step Functions workloads already have durable AWS-native semantics and quotas. A managed flow compiler may target different backends if the semantics match, but avoid claiming identical recoverability across them without tests. See sources S2, S6 and S7.

### 41.2 Proposed run state machine and durable execution

`QUEUED -> RUNNING -> (WAITING_APPROVAL | WAITING_TOOL | PAUSED | RETRYING) -> RUNNING -> (SUCCEEDED | FAILED | CANCELLED | TIMED_OUT)` with terminal states immutable except a new retry/fork run. Record transition reason, actor, timestamp, previous revision and correlation ID. `cancel_requested` is distinct from `cancelled` while a tool or worker is still active. Human approval expiration follows a declared policy, not a hanging Lambda invocation.

On request, VenAI authenticates, authorizes and applies data scope, resolves the published revision and explicit overrides, estimates quotas/budget, creates the run and a pinned execution plan, then publishes a dispatch command. Executors acquire fenced leases and checkpoint meaningful progress. Durable state is conditionally updated; an append-only event is emitted using an idempotent/outbox-compatible design. Avoid holding a Lambda waiting for human approval. On resume, verify caller permissions again and resume from persisted cursor/state.

**Exactly-once execution is not universally achievable.** For side-effecting external tools, provide deterministic `tool_call_id`, downstream idempotency key, execution receipts and reconciliation. If a worker disappears after a remote write but before acknowledgment, mark `OUTCOME_UNKNOWN`; never blindly replay. Read-only and genuinely idempotent operations can be retried under explicit bounded policy. Distinguish *delivery*, *effect*, and *acknowledgment* semantics in API docs.

### 41.3 Execution plan compiled by the control plane

A `CompiledRunPlan` is immutable for one run and contains resolved resource revisions, approved tool manifests, inference profile, effective access/grants, data classification, retention and region, cost/loop caps, required guardrails, release/eval policy, executor strategy and feature flags. It should be buildable in a dry-run without invoking a model. Plan compilation is the best place to catch missing resources, forbidden tools, incompatible structured outputs, and disabled execution modes. Runtime checks still reauthorize high-risk tool actions and credential use, because grants and policies can be revoked after plan creation.

## 42. Safety, identity, and budget enforcement: a multi-layer trust model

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

## 43. Tools, MCP, skills, knowledge and collaboration

**Tool registry:** typed JSON-schema inputs and outputs; `source = platform | approved_mcp | remote_worker`; stable tool ID/version, owner, workspace grants, risk annotations, secret references, runtime timeout, retry/side-effect classification, and telemetry tags. Separate `catalog` (discovery) from `executor` (dispatch). Policy-filter catalog results so an agent cannot discover a tool it is forbidden to invoke. For remote teams, a `RemoteToolWorker` can poll for approved calls and submit a signed result using call IDs. Plan for leases, timeout, cancellation, result size, duplicate detection and `OUTCOME_UNKNOWN`. Existing MCP *consumption* is not automatically MCP *serving*.

**Skills:** `SKILL.md` files convey reusable instructions, examples and references. Distinguish (a) developer-time coding-assistant skills under `.github/skills` and (b) production runtime agent skills. For VenAI's first production version, treat skill content as **data, not executable scripts**. Trigger-based mandatory rules belong in deterministic policy/workflow code rather than relying on the model to load a skill. Pilot 3–5 long-prompt decompositions, measure accuracy, latency, cost and actual skill selection. Publish independent skill revisions and pin them in the agent plan only after that test.

**Prompts and evaluation:** move recurring large in-code prompts to named, revisioned templates where valuable, with explicit variables, output schemas, ownership, permissioned sharing and separate experiment branches. Do not automatically migrate every tiny prompt. Changes to a skill or prompt require evaluating all dependent published agents before promotion. Keep tool output citations and reference evidence for high-stakes extraction.

**Knowledge bases and sessions:** expose approved KB/vectorstores as access-scoped resources, with document lineage, refresh status and index version. A `SessionStore` is optional for conversational agents, never mandatory for deterministic document jobs. Context compaction, prompt caching and memory policies must be chosen per agent profile, with retention controls and no cross-workspace retrieval. Model fallbacks cannot change to a forbidden region or lower-grade privacy policy.

**Multi-agent:** support three deliberate patterns over time: `delegate` (manager and specialist agents), `parallel + reduce` (e.g. Veera scoring), and `graph` (explicit dependencies/branching). `swarm/autonomous handoff` remains experimental and gated behind tool, token, depth, stop, and budget limits. Team modes are a user-friendly authoring vocabulary, not a new runtime tier that bypasses the execution plan.

## 44. Canonical observability, evaluation and data architecture

### 44.1 Correlation is universal; physical storage need not be

Define one versioned **run event contract** used by agents, flows, model calls, tools, guardrails, approvals and workers. Event fields include `schema_version`, `event_id`, `occurred_at`, `run_id`, `trace_id`, `span_id`, `parent_run_id`, `workspace_id`, `agent_or_flow_revision`, `step_id`, `event_type`, `attempt`, `actor`, `status`, `duration_ms`, redacted payload reference, and request/response content hashes where safe. `model_call.completed` adds provider/model/profile, input/output tokens, cached tokens, effective cost and guardrail outcome. `tool_call.completed` adds tool revision, risk class, idempotency key, external receipt and decision. Events should be safely typed and stable across frameworks.

**Four related projections:** (1) Run snapshots/operational state for fast API reads and resume, (2) append-only domain execution events for durable investigation, (3) OTel traces/logs/metrics for operational debugging, (4) accounting and immutable audit records for finance/compliance. Correlate them, and do not conflate retention or trust requirements. For very high-volume model-token streaming and span data, keep a compact event index and store dense traces/large payloads in OpenTelemetry storage or S3, not a huge DynamoDB item or a hot run partition. Protect secrets and prompts in traces by default.

### 44.2 Suggested physical persistence and access patterns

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

### 44.3 Evaluation as the platform's evolution mechanism

Retain VenAI's reported higher-level evaluation capabilities: dataset catalog, experiments, evaluators, thresholds, HITL reviews, optimizer, comparisons and release promotion. Make lower-level evaluators pluggable through an `EvaluatorPort` (current evaluators, DeepEval, Strands Evals/trace-based judges) with equivalent result contracts. Test run isolation so evaluation does not accidentally write to production app tables. Support three modes: (1) dev/CI preflight and agent-draft comparison, (2) mandatory promotion gate for high-impact revisions, (3) optional consented production sample quality monitoring.

Required coverage for upgrades includes output quality/schema, citations and groundedness, tool choice and least privilege, prompt injection and sensitive data, approval behavior, interruption/resume, race/cancellation/timeout, model/provider fallback, p50/p95 latency, tokens and cost, event completeness, and tenant separation. Test representative workloads: IntelliDoc linear extraction, Veera parallel multi-agent, FundIntel Step Functions, Data Refinery planner/K8s, and one external integration. **Reproducible** means pinned definitions and recorded model/environment settings, not identical probabilistic outputs. Inspect regressions by resource lineage and block promotion when thresholds fail.

## 45. Developer and consumer experiences: one semantic API, multiple interaction styles

### 45.1 Proposed REST contract (illustrative, not deployed)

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

### 45.2 Python SDK illustrating both creation and use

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
    alias = v.agents.get_alias(agent.id, "current")
    v.agents.set_current(agent.id, version.revision,
                         expected_etag=alias.etag)

run = v.agents.run("contract-summarizer", input={"document_uri": "s3://approved/path.pdf"},
                   idempotency_key="document-123")
for event in run.events():
    handle_event(event)
print(run.wait().output)
```

The SDK is a **client for VenAI-managed resources**, not an instruction to embed Strands on every developer laptop. Low-level `strands.Agent(...)` stays an internal executor concern. Developers who want file-based reviews may submit the same `AgentSpec` as YAML/Markdown through `venai apply`. The server remains the source of truth for validation, policy and publication. Local `venai dev` can use recorded/fake tools and the real governed model gateway if authorized; offline mock runs cannot claim production-equivalent safety guarantees.

### 45.3 Six user journeys to design and test

| Persona / journey | Workflow | Minimum acceptance criterion |
|---|---|---|
| Analyst/team agent author | Browse approved profile/tools -> create draft -> edit instructions -> validate -> evaluate -> publish | No edit to `ven-ai-be`; deny disallowed model/tool and bad workspace grants |
| Application consuming existing agent | Discover agent -> create sync/async run -> wait/stream -> inspect cost/results | One stable documented contract, pinned version and structured errors |
| Multi-stage workflow owner | Link agents + functions -> declare failure/retry/HITL -> run batch | Correct checkpoints, partial results, retries, joins and auditable pause/resume |
| External tool provider | Register schema/owner -> validate grants -> run external worker -> post tool result | Tools stay in team's network, strict idempotency/authn, approved agent access only |
| Evaluator/release reviewer | Run golden suite -> inspect trajectory and regressions -> approve promotion | Promotion gate cannot be bypassed via SDK/CLI/UI/legacy route |
| Platform operator | Inventory by workspace/owner -> monitor cost, posture and errors -> rollback/revoke | Cross-team lineage, kill switch and traceable remediation within agreed SLOs |

**A critical UI distinction:** tool/agent *builders* and agent *consumers* need different UX. A nontechnical author sees approved templates, safe configuration fields and test runs; a platform owner sees policy and posture; an app developer sees stable typed invocations, streaming and run diagnostics. Do not expose a low-level Strands builder to all users as the only creation mechanism.

## 46. Migration plan mapped to VenAI's reported application archetypes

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

## 47. Prioritized delivery program, acceptance gates and operating metrics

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

### 47.1 First pilot that proves the platform concept

Choose an *approved document-analysis agent* with a prompt reference, two read-only platform tools, structured output and a golden dataset. Let a non-VenAI team create it through the REST API or Python client, receive a validation failure for one forbidden tool, fix the draft, run evaluation, publish, invoke from a separate application and inspect trace/cost/output. In parallel, exercise an existing IntelliDoc flow unchanged through a compatibility adapter. This tests the desired S3-like creation/usage experience and confirms that governance cannot be bypassed. Follow with a single side-effecting remote tool requiring human approval and crash recovery before declaring the guest-tool tier ready.

## 48. Architecture decisions, risks, and deliberate non-goals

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

## 49. Evidence, verification, external sources, and limitations

### 49.1 What is grounded, and what is not

- **Screenshot-derived, not directly re-inspected:** `venai_app_router.py`, `FUNC_MAP`, AppRunner, `StrandsAgentModel`, `FlowModel`, `PromptTemplateModel`, `GuardRailsModel`, `tool_manifest`, `app/evaluation`, Cedar/AVP, `DataScopedModel`, Step Functions, K8s and other repository paths. All underlying source paths and asserted code behaviors still require independent repository inspection.
- **Verified documentation:** Strands SDK/Harness/Graph/HITL; Google ADK graph/workflow and local authoring; Agno AgentOS/Studio and workflows; Omnara managed agent APIs; OpenHands SDK/agent-server boundaries; AWS Bedrock guardrail enforcement; DynamoDB concurrency/event sourcing guidance; Step Functions service quotas.
- **Proposed, not implemented:** every `venai.io/v1alpha1` schema, `AgentSpec` and `CompiledRunPlan`, all new endpoints/clients, shared event contract, resource lifecycle transitions, tool-worker protocol, and phased roadmap. Code snippets are illustrative interfaces, not importable VenAI packages.
- **Not verified:** actual production dependency versions, exact runtime compatibility of new Strands capabilities, availability of direct-run routes after Copilot's checkout, complete observability code, correctness of all current `FlowModel` metadata, actual data models/throughput, pricing and legal retention constraints. Resolve these in P0/P1.

### 49.2 External sources checked December 7, 2026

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

### 49.3 Screenshot source index, batch ten (screens 77–84)

| Screen | User-uploaded file | Distinct material captured |
|---|---|---|
| 77 | `IMG_98F215A3-9D6C-4720-8F0E-047500D1C3B9.jpeg` | Copilot's target platform vision, guiding principles and beginning of layered architecture |
| 78 | `IMG_BBAED12D-7E2B-4515-B7DF-92DF7647E89F.jpeg` | Full layered architecture, public APIs, control/data planes, ports, adapters, events and storage |
| 79 | `IMG_4237D7FD-F946-4139-B153-E456B89993C8.jpeg` | Proposed common envelope and resource taxonomy |
| 80 | `IMG_5710CBE1-720F-4AAF-8FFE-0E24A237462A.jpeg` | Remaining resource types, proposed lifecycle, storage migration and DynamoDB implications |
| 81 | `IMG_CB585BBE-9EF1-4D47-A312-BA1E92F303BB.jpeg` | Execution, guardrails, HITL, tools and state choice, plus evaluation/observability |
| 82 | `IMG_09F60A7B-6E24-4F20-87FC-CEEE8CA630E9.jpeg` | SDK surface, creation/invoke examples, application archetypes and governance |
| 83 | `IMG_5485ABB9-7751-4DCB-8709-3DEA8272C401.jpeg` | Migration steps, success metrics, risks and open decisions |
| 84 | `IMG_C093F6F6-820A-484D-ACF7-B7DADCA09153.jpeg` | SDK package structure, personas, UI/CLI/Python/REST usage examples |

### 49.4 Cumulative document history

- **v1.0:** Extended v0.9 without replacing its 37 previous sections. **84 screenshots across ten batches.** Added corrected ideal-state architecture, 5-boundary operating model, resource taxonomy, proposed schema and SDK, policy and execution design, tool/skill/eval/observability/store choices, application migration map, delivery gates and ADR backlog. External framework claims checked against primary documentation; VenAI repository-specific claims remain Copilot-reported.
