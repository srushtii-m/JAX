# VenAI: Strands Harness vs Strands Harness SDK
## Technical comparison, adoption strategy, architecture evolution, and implementation proposal

**Document version:** 1.0  
**Prepared:** December 7, 2026  
**Primary internal baseline:** `VenAI_Technical_Reference_v10.md` (84 Copilot screenshots and cumulative architecture analysis) and `VenAI_Ideal_Target_State_and_Implementation_Proposal.md`  
**Decision status:** Engineering proposal. Not an implemented design or a verified audit of the VenAI codebase.

> **Crucial terminology update (checked against official Strands documentation):** **Strands harness** is the preassembled, configurable agent created with `strands_harness.create_harness()`. **Strands Harness SDK** is the underlying extensible SDK, using `from strands import Agent` in Python (package `strands-agents`). The SDK is also commonly called the *Strands Agents SDK* in older documentation and in VenAI's Copilot screenshots. **Strands Evals** is an additional, separately installable evaluation SDK. There is no need to use **Amazon Bedrock AgentCore managed runtime/harness** to adopt any of these open-source libraries. See [S1], [S2], [S3].

---

## 1. Executive decision

**Recommendation: Use the Strands Harness SDK (core `Agent` primitives) as the default implementation layer for the VenAI agent runtime. Treat the preassembled Strands harness as an optional, selectively adapted runtime profile for restricted, open-ended assistants. Integrate Strands Evals behind VenAI's existing evaluation abstractions, rather than replacing VenAI's evaluation platform.**

VenAI should **not** adopt the preassembled Harness as the universal execution engine. It assumes a relatively autonomous agent with capabilities such as shell, files, web, long-term memory, sessions, subagent delegation, and evolving context. VenAI's dominant existing workloads include **deterministic document flows, controlled tools, batch workers, human review and strong data isolation**. Those workloads need guaranteed policies and stage semantics that the Harness does not itself provide.

The SDK is preferable because VenAI can assemble an agent using **its own tool resolver, model gateway, guardrails, identity/scoping, approval service, budgets, trace/event sink and version-pinned specifications**, with only selected SDK features underneath. It can also accommodate tool-driven agents, agents-as-tools, Graph/Swarm experiments, structured outputs, sessions, interventions and skills without imposing Harness defaults.

**No big-bang migration:** retain the current `seq_orch.py`, Step Functions and K8s worker paths until specific improvements prove their value and are covered by regression tests.

### Short answer by use case

| VenAI use case | Preferred base | Why | Harness role |
|---|---|---|---|
| IntelliDoc and Resume Insight document extraction | VenAI flow engine + individual SDK `Agent` nodes | Predictable extraction/validation, controlled tools, batch, replayable steps | Usually unnecessary |
| Data Refinery planning and execution | VenAI deterministic plan/workflow with governed SDK agents inside planner nodes | Separate proposed actions from authorized execution and review | Possibly useful for a sandboxed planning assistant only |
| Veera's six parallel assessment agents | SDK agents-as-tools / Graph **or** VenAI bounded parallel executor | Parallelism, cost limits, consistent results and aggregate scoring | Not the orchestration solution |
| FundIntel portfolio fan-out | Existing Step Functions / K8s orchestration + SDK agent nodes | Durable Map/Parallel/Choice at scale | Unnecessary |
| General FAQ, research and conversational assistants | SDK with optional Harness-selected context/memory components | Open-ended tool use and session continuity | **Good isolated pilot candidate** with safe defaults removed |
| External teams building governed agents | VenAI resource API + client SDK + SDK-powered server runtime | Self-service, tenant isolation, versioning, evaluation and audit | Invisible implementation detail, not the public VenAI SDK |

**Interpretation rule:** A *runtime framework* does not equal a *managed agent platform*. Neither Harness nor the SDK provides VenAI's multi-tenant managed resource API, registry lifecycle, data-scoped authorization, S3/DynamoDB governance, team publishing or fleet inventory by itself.

---

## 2. What each component actually is, and is not

| Dimension | Strands harness (preassembled) | Strands Harness SDK (foundation) | Strands Evals (separate) |
|---|---|---|---|
| Python entry point | `from strands_harness import create_harness` | `from strands import Agent` | `strands-agents-evals` / `strands_evals` |
| Core purpose | Quickly build a capable general-purpose agent with prechosen defaults | Design a custom agent runtime and loop with components selected explicitly | Evaluate outputs, trajectories, interactions and failure behavior |
| Level of abstraction | Opinionated factory returning a regular `Agent` | Components, protocol implementations, callbacks, tools, plugins, interventions, multi-agent patterns | Experiments, cases, evaluators, detectors, simulators, CLI |
| Model | Selectable provider/model with Harness presets | Explicit provider/model, custom model adapter possible | Evaluates output of supplied agent/task; does not host agents |
| Tools | Built-in shell/file/web plus overrides and added tools | Register only the approved VenAI tools, custom tools and MCP tools | Tests tool-use behavior |
| Prompt | Tuned system prompt; customizable | Entirely VenAI-owned prompt resolver and policy layer | Measures prompt/version variants |
| Context | Default management and caching behavior | Choose context/window strategy and provider caching | Compare quality, tokens and cost |
| Sessions and memory | Default session and long-term memory options | Optional explicit session manager and memory components | Can test multi-turn and session outcomes |
| Skills | Detects/loads Agent Skills under configured locations | Optional `AgentSkills` plugin or custom VenAI skill loader | Evaluates skill activation, relevance and resulting outputs |
| Subagents | Built-in helper agent behavior | Agents-as-tools, explicit workflows, Graph and Swarm | Can measure delegation, cost and trajectories |
| Flow/DAG orchestration | No general durable platform workflow engine | In-process Graph/Swarm and programmatic workflows, **not** a replacement for Step Functions | No workflow engine |
| Human approval | SDK mechanisms available through returned Agent | Interrupts, interventions and tool-call gates; VenAI must persist approvals | Can evaluate approval-sensitive behavior |
| Safety and tenancy | Does **not** supply VenAI's Cedar grants and mandatory enforcement | Extension points for enforcement, still needs server authority and credentials restrictions | Can provide evidence, not replace enforcement |
| Observability | Underlying SDK traces/metrics plus harness features | OTEL traces, runtime metrics, hooks and lifecycle events | Reads/assesses trajectories and outputs |
| Hosting and REST | Not an independently managed multi-tenant agent service | Embeddable in VenAI-owned Lambda/K8s/FastAPI; VenAI builds APIs | CLI/CI runners and evaluation processes |
| Durability | Session continuity is not general workflow checkpointing | State/session facilities; external run journal and job orchestration still required | Records evaluation evidence |
| Version pinning | Pin the Harness version *and* compatible SDK dependency | Pin the SDK, provider deps and integration behavior | Pin evaluators, model judges, datasets and rubric versions |
| Recommended VenAI usage | Optional controlled profile, or source of ideas | **Default runtime foundation** | **Complementary evaluator adapter** |

**Version snapshot, December 7, 2026:** The official docs list **SDK Python 1.69.0 (Dec 3, 2026)** and **Harness Python 0.7.0 (Dec 3, 2026)**. Screenshots report VenAI pinned near `strands-agents~=1.8.0` and an earlier Harness 0.4.0. Those are different generations. **Confirm the exact resolved lockfile and API support before using examples or designing a migration.** [S2], [S4]

### A precise analogy

- **Strands Harness SDK:** comparable to an application/runtime development library that supplies an `Agent` loop, callbacks and tool/multi-agent primitives.
- **Strands harness:** comparable to a ready-made configured application built from that library.
- **VenAI SDK:** should be a *different product*: a thin, stable **client and authoring interface** to VenAI's managed resources, analogous to Boto3's control/data APIs.
- **VenAI managed platform:** the control plane, run plane, registry, governance and infrastructure all clients use.

The VenAI client should not require a team to import Strands or instantiate `create_harness()` in its application. Teams should declare/invoke VenAI resources; the server resolves the approved SDK implementation.

---

## 3. VenAI baseline from the technical reference

**Evidence class: Copilot-reported repository observations. They are *not independently verified* by reading or executing the private repository.** The internal baseline is the v10 reference, especially chapters 1–10, 29–31, 37 and 38–49.

| Existing capability or concern | Reported implementation | Implication for Strands adoption |
|---|---|---|
| Agent configuration | `StrandsAgentModel` in DynamoDB: agent/version ID, prompt string, tools list, `llm_id`, params, optional pipeline fields | Preserve existing records; introduce typed `AgentSpec` and resolution/validation layer without forcing an immediate schema rewrite |
| Agent builder | `strands_agent_builder.py`, tool references by dotted Python path, per-run eval overrides | Refactor to a single `VenAIAgentFactory` and safely resolve only approved registered implementations |
| Agents as tools | `agent_utils.py` reportedly generates dynamic tool wrappers by string templates and `exec` | Replace with SDK-native agent-as-tool where semantics match, and explicitly pass governed child invocation context |
| Generic flow engine | `flow_builder.py`, `seq_orch.py::execute_flows` sequential step loop | Keep it; add bounded retry/condition/parallel only when validated. Harness cannot correct this by itself |
| Advertised flow patterns | `FlowModel.execution_pattern`, `condition`, `max_concurrency` reportedly used for presentation, not generic execution | Treat as a product/design mismatch to fix or remove, independent of Harness |
| Other orchestration | FundIntel-specific Step Functions, K8s workers, batch Lambda fan-out and in-app thread pools | Keep durable distributed orchestration separate from in-process agent graph execution |
| Tools | `tool_manifest.py` allowlist, in-repo dotted tools and an MCP catalog | Keep allowlist and Cedar authorization authoritative. Optionally expose typed SDK/MCP tools through a common tool dispatcher |
| Guardrails | Bedrock `ApplyGuardrail` wrapper and Strands input/output flow steps, plus prompt-safety helpers | Route through one platform-owned policy/enforcement path; app-level hooks are not sufficient |
| Models | `inference_profiles/`, `AppsConfigModel`, Bedrock/model gateway and separate call paths | Create one VenAI `ModelClient` contract and model-profile resolution before requests reach providers |
| Evaluations | `app/evaluation` with datasets, experiments, prompt/model overrides, evaluators, promotion, optimizer and HITL; DeepEval adapter | Keep this mature platform; add optional Strands Evals adapters for trajectory/tool/interaction analysis |
| Observability | CloudWatch EMF, logs, OTEL spans, cost ledger, execution history, hooks | Standardize event contract and correlation, then export traces/metrics. Avoid duplicate unbounded telemetry |
| Human review | App-specific HITL models and general external HITL surfaces | Introduce a generic Approval resource. Strands interruptions provide a local pause *mechanism* but not the platform's durable workflow policy |
| Storage | DynamoDB `VenAIDynamoModel`/`DataScopedModel` and numerous entity tables; S3 artifacts, plus app-specific RDS | Reuse data scoping, TTL, audit and tenancy; add small version/run/event/approval resources only where access patterns justify them |
| Onboarding | Central routing and several per-app registries; ~8 reported integration touchpoints | Generate agent/workflow registration and client from one contract, not from a new Harness-specific convention |
| Existing app diversity | IntelliDoc, Resume Insight, Data Refinery, Veera, Deep Lens, FundIntel, Data Synthesizer, external guests | No single agent-loop abstraction should erase these distinct workloads |

**Current unknowns to verify before any upgrade:** which Strands versions are actually deployed; whether the suspected native `strands_agent` config mismatch exists; whether eval runs write to business tables; whether the `exec` agent-tool path is reachable from untrusted authors; what mandatory policy is enforced in every entry point; exact Strands tracing/hook behavior in Lambda/K8s.

---

## 4. Capability adoption matrix: Harness vs SDK vs VenAI evolution

**Legend:** **Core** = implement in central VenAI architecture; **Pilot** = benchmark on selected workloads; **Optional** = only with demonstrated demand; **Avoid default** = do not inherit without an explicit security or operational review.

| Capability | Harness behavior | SDK capabilities | Recommended VenAI design | Priority / treatment |
|---|---|---|---|---|
| Agent loop | Preassembled | Low-level `Agent` | Compile approved `AgentSpec` into SDK `Agent`; enforce `RunContext` | **Core / SDK** |
| Agent factory | `create_harness()` | Construct/compose `Agent` | VenAI factory resolves model/tool/prompt/skills/hook versions and policies | **Core / SDK** |
| Runtime extensibility | Replace defaults | Explicit components/plugins/hook APIs | Port/adapters to isolate Strands version changes | **Core / SDK** |
| System prompt | General-purpose defaults | Caller defined | Resolve versioned prompts and inject non-optional platform instructions | **Core / SDK** |
| Context window | Defaults and optional caching | Configurable context managers | Per-app profile, monitor context loss and PII; use selectively | **Pilot** |
| Prompt caching | Model-aware default handling | Provider-specific caching | Central profile and spend instrumentation; cache-key isolation | **Pilot** |
| Long-term memory | Ready memory facilities | Memory interfaces/components | Only opt in for conversational workflows; workspace-scoped, retention-governed | **Optional** |
| Session continuation | Ready session options | Explicit session/snapshot manager | SessionStore adapter backed by authorized data and documented single-writer semantics | **Optional / Pilot** |
| Shell / filesystem / web | Often available by default | Optional tools only | No default shell, writes or arbitrary web/network egress in shared workers | **Avoid default** |
| Registered in-repo tools | Custom tool overrides | Typed custom `@tool` and tool wrappers | Strong schema + allowlist + approval + result validation | **Core / SDK** |
| MCP consumers | Custom tooling | MCP tool clients | Apply existing MCP catalog, connection grants, secret scopes and timeout policy | **Pilot** |
| Remote team-owned tools | Not a managed platform service | Tool wrappers can call remote endpoints | VenAI Tool service / worker-pull queue with idempotent tool calls; server mediation | **Core later** |
| Agent-as-tool | Built-in helper | Native agents-as-tools | Replace dynamic generated `exec`; resolve child grants/budget/depth | **Pilot** |
| Multi-agent Graph | Not the Harness's main job | Graph with custom nodes, conditions, nested systems | Choose per-app in-process graph for bounded coordination; not global durable DAG engine | **Pilot** |
| Swarm/handoffs | No managed fleet | Swarm / handoff primitives | Optional for open-ended collaboration with max depth/cost and trace | **Optional** |
| Deterministic workflow | Not provided | Workflow-in-code / Graph | VenAI-owned Flow executor and Step Functions/K8s for durable map/retry/fan-in | **Core outside SDK** |
| Parallel batch fan-out | No general durable map service | Bounded in-process parallel patterns | Keep Lambda/K8s/Step Functions; use SDK agents in steps | **Preserve** |
| Schema structured output | Default agent benefits | Structured output support | Validate with typed schemas and fail/review on uncertainty | **Core / SDK** |
| Retries and model errors | SDK behavior under Harness | Retry/middleware/model features | Central rate-limit/backoff policy and per-node attempt journal | **Core**, define idempotency |
| Cancellation/timeouts | Underlying SDK | Agent cancel/limits and related events | Propagate deadline/cancel from VenAI run to all agents, tools and children | **Core / Pilot** |
| Hooks | Harness uses SDK hooks | Typed lifecycle hook events | Use for instrumentation and context, not sole hard security boundary | **Core / SDK** |
| Plugins | Configured by Harness | Custom and shipped plugins | Governed plugin registry, versioned and mandatory platform-owned subset | **Pilot** |
| Interventions | Available via SDK | Typed proceed/deny/guide/confirm/transform | Cedar-based pre-tool and model gating, with explicit fail-closed behavior | **Core / SDK** |
| HITL interrupt/resume | Inherited from SDK | Interrupt and resume | Approval API + persisted run state + authorized single resolution | **Core with VenAI service** |
| Agent Skills | Default optional discovery/loading | `AgentSkills` plugin or custom loader | Versioned, approved, non-executable instruction assets with optional deterministic activation | **Pilot** |
| Skill security | Skill metadata, not a security boundary | Tool execution remains permissioned by host | Ignore skill `allowed-tools` as an enforcement mechanism; gate actual tools | **Core policy** |
| Model providers | Configurable provider | Provider abstractions / custom model provider | Single VenAI ModelClient with approved inference profile, guardrail, cost, retries | **Core / SDK** |
| Streaming | Through returned agent | SDK streaming interfaces | VenAI run events/SSE with tenant-safe, cursor-based retrieval | **Pilot** |
| Traces and metrics | SDK tracing | OTEL and execution metrics | Common IDs, redaction, run event normalization and CloudWatch exporter | **Core / SDK** |
| Evaluation | Not a general platform replacement | Separate Strands Evals package | Plug in to existing VenAI evaluation platform; retain datasets, gates and promotion | **Pilot** |
| Optimizer / judge | Not Harness core | Strands Evals optimization/evaluator options | Use as versioned evaluators with provenance and golden benchmarks | **Pilot** |
| Resource lifecycle | None | None | VenAI CRUD/validate/publish/promote/retire, version-pinning and grants | **Core / VenAI** |
| SDK for other teams | No managed platform client | SDK is a *local* runtime framework | Build separate VenAI REST/Python SDK, CLI and optionally YAML/UI | **Core / VenAI** |

**Compatibility nuance:** These are current public documentation capabilities, *not* proof that `strands-agents~=1.8.0` has the same APIs. The upgrade experiment must import, instantiate, trace, interrupt and run under the exact candidate version.

---

## 5. Recommended architecture

### 5.1 Keep four independent contracts

1. **Resource / management contract:** Create, validate, version, grant, publish and retire agents, prompts, skills, tools, workflows and policy/profile references.
2. **Execution contract:** Run/pause/resume/cancel, invocation context, resolved resource versions, budget, lifecycle and event/journal semantics.
3. **Runtime adapter contract:** Build/invoke/shutdown a Strands `Agent` in a controlled process, and convert SDK events/errors into VenAI conventions.
4. **Evaluator contract:** Execute datasets/evaluators and persist evidence/promotion decisions independently of the chosen runtime.

The preassembled Harness can be plugged **inside** the runtime adapter as one profile, but it must not define any public VenAI resource, grant, event or lifecycle semantics.

### 5.2 Logical design

```mermaid
flowchart TD
  subgraph Clients[Developer and application interfaces]
    C1[VenAI UI / CLI] 
    C2[VenAI Python or TypeScript client SDK]
    C3[REST / IaC / external apps]
  end
  C1 --> API[VenAI API and policy gateway]
  C2 --> API
  C3 --> API
  API --> CP[Resource control plane: registry, versions, validation, grants, publish]
  API --> RP[Run service: scheduling, checkpoint, approval, cancel, budget]
  CP --> COMP[Spec compiler and dependency pinning]
  COMP --> RP
  RP --> FACTORY[VenAIAgentFactory / AgentRuntime port]
  FACTORY --> SDK[Strands Harness SDK Agent + approved plugins]
  FACTORY -. Optional profile .-> HARNESS[Preassembled Strands harness without unsafe defaults]
  HARNESS --> SDK
  SDK --> MODEL[VenAI ModelClient / inference gateway]
  SDK --> TOOLS[VenAI ToolDispatcher: registry, Cedar, MCP, remote tools]
  SDK --> SKILLS[Version-pinned skills and prompt resolver]
  MODEL --> BEDROCK[Approved model providers / Bedrock]
  RP --> FLOW[VenAI workflow + Step Functions / K8s / queues]
  FLOW --> FACTORY
  RP --> EVENT[Run events / OTEL / audit / cost]
  RP --> STORE[DynamoDB run journal, S3 snapshots and artifacts]
  EVENT --> EVAL[VenAI Eval platform + Strands Evals adapter]
  EVAL --> CP
```

*Architecture principle:* The model, tool and data gate must be enforceable **without a cooperative app-level callback**. In particular, ensure model credentials and tool executors cannot be used to call providers or arbitrary backends directly outside the approved path.

### 5.3 Proposed runtime adapter interface (VenAI design, not a Strands API)

```python
# Conceptual VenAI protocol, not shipped code.
class AgentRuntime(Protocol):
    async def invoke(self, resolved_spec, run_context, input_payload): ...
    async def stream(self, resolved_spec, run_context, input_payload): ...
    async def cancel(self, run_id): ...
    def supports(self, feature: str) -> bool: ...

class StrandsRuntime(AgentRuntime):
    def __init__(self, model_client, tool_dispatcher, event_sink, policy): ...

    def build_agent(self, compiled_spec, run_context):
        # Resolve approved, pinned model/profile, prompts, tools and plugins.
        # Do not accept arbitrary import strings from tenant input.
        # Bind the server-supplied RunContext to every child/tool call.
        # Instantiate the underlying Strands Agent under platform policy.
        ...
```

**What should never be user-definable as raw Python code in a hosted agent spec:** model-provider credentials, arbitrary tool imports, unreviewed plugin classes, unrestricted network egress, cross-workspace resource IDs, raw Cedar bypass flags, or an ability to disable mandatory logging/guardrails.

### 5.4 Agent profile selection

| VenAI runtime profile | What VenAI assembles | Appropriate workload |
|---|---|---|
| `task_agent` (default) | SDK Agent; exact allowed tools; short context; fixed output schema; bounded tokens/turns | Document extraction/classification, deterministic flow steps |
| `planner_agent` | SDK Agent; read-only/planning tools, optional skills; output must be a typed plan; approval before real execution | Data Refinery planner or investigation |
| `collaborative_agent` | SDK agents-as-tools / bounded Graph; child depth/parallelism caps | Veera assessment and cross-specialist analysis |
| `assistant_agent` (optional) | Harness-derived context/session/skills conveniences, stripped of unsafe tools and rebound to VenAI stores | Research/FAQ assistants, long-lived conversations |

**Implement as a VenAI-owned preset or profile resource, not as a flag that lets authors silently choose privileged Harness defaults.**

---

## 6. Agent factory, agent-as-tool and multi-agent orchestration

### 6.1 Factory implementation sequence

1. Load the agent spec under workspace/data-scope and Cedar grants.
2. Resolve **immutable** versions of prompt, skills, tools, model profile, policy and child agents.
3. Validate schemas, provider capabilities, tool security annotations and budgets.
4. Construct SDK tools wrapping **VenAI ToolDispatcher**, not direct unrestricted code imports.
5. Build an approved SDK `Agent` with a mandatory `RunContext` and policy callback stack.
6. Emit `agent.compiled` event and snapshot/pin content hash before first model/tool call.
7. Invoke and stream normalized events to the VenAI run service.
8. Release per-run state and resources, reconcile usage/cost, preserve audit evidence.

### 6.2 Replace dynamic agent-as-tool wrappers carefully

The technical reference reports that existing `agent_utils.py` composes subagent wrappers with dynamic strings/`exec`. The SDK supports agents-as-tools directly. Prefer an explicit `tool` wrapper that does **not** expose unrestricted imports and that invokes each child with its own tracked subrun, inherited tenant principal, cumulative budget, depth and cancellation token.

**Do not assume invoking a child agent automatically enforces parent's Cedar policy.** Parent and child must be authorized separately, and child access should be the intersection of the parent's delegated grants and the child's declared capabilities.

### 6.3 Graph is useful, but not the workflow authority

The current Python Strands Graph supports agents, custom deterministic nodes, nested patterns, conditional routing, cycles and real-time events. **Python Graph defaults to OR-style joins** when a node has multiple incoming edges. An explicit predicate is needed for AND-style fan-in; SDK languages differ. The current Python docs also describe **fail-fast node exceptions**. [S7]

Do **not** translate `FlowModel.execution_pattern='parallel'` directly into Graph without defining:

- when a join fires (all, any, quorum or explicit branch completion);
- whether failure cancels sibling work or returns partial success;
- stable IDs, state snapshots, retries and deadlines;
- child concurrency, budgets and fair scheduling;
- idempotency for side effects;
- durability across Lambda timeout or worker restart.

For in-process bounded parallel work, Graph can be a good adapter. For dynamic Map across thousands of documents, external review lasting days, or work exceeding compute lifetime, **VenAI's run/workflow service, K8s workers and Step Functions remain responsible**. An S3 object is not durable because the SDK maintains a local list of previous messages, and a workflow is not crash-resumable merely because Graph supports cycles.

### 6.4 Example multi-agent use cases

- **Veera:** fan out six framework-specific agents with bounded concurrency, then deterministic aggregation, version-pinned scoring rules and eval. Benchmark SDK Graph against existing thread-pool code.
- **IntelliDoc:** function extract -> governed SDK extraction agent -> schema validator -> conditional human review -> save. More than one agent is not necessary if prompts/skills alone give sufficient specialization.
- **Data Refinery:** agent produces plan; compiler checks permissions and SQL/file impact; human approves; deterministic pipeline performs the writes. Keep tool actions and database mutations outside the planner's default authority.

---

## 7. Harness-specific features: what to reuse, reject, or benchmark

### 7.1 Tool defaults and security

Harness is optimized for broad agent capability and includes shell, file and web tools by default. Tools execute with the hosting process's permissions. This conflicts with a multi-tenant Lambda/K8s service that has central AWS credentials and sensitive data. [S1], [S5]

**VenAI should not deploy an unmodified `create_harness()` with default shell/web/file-write tools into the shared platform.** Use either the SDK directly with exact approved tools, or a Harness configuration where these tools are disabled and tool lists are replaced with policy-resolved VenAI wrappers. Review subprocess execution, filesystem mounts, writable directories, outbound network, secrets and telemetry before allowing any coding-agent-like configuration.

### 7.2 Prompt and context management

Borrow **context compaction/offloading strategies, sliding-window behavior and cache controls**, but treat them as per-profile policy decisions. Evaluate with real VenAI prompts (especially the long IntelliDoc and Resume Insight prompts) for quality, citations, cost, caching benefit and risk of losing instructions. A general-purpose default prompt may conflict with schema-constrained domain extraction; never silently concatenate two contradictory system prompts.

**Pilot design:** baseline monolithic prompt vs versioned prompt + deterministic skill selection vs model-loaded skills, keeping model/tool versions fixed. Report tokens, cached tokens, accuracy, latency, omitted extraction fields and policy violations.

### 7.3 Memory, sessions and resumability

Harness memory and SDK session management may be useful for chat agents, but VenAI should control **tenant-scoped session keys, retention, delete/export, per-workspace encryption and single-writer behavior**. The SDK documents snapshot-style session persistence. Verify compatibility with chosen S3/DynamoDB storage, concurrency, interruption and app lifecycle. [S6]

**Three states must be distinguished:** conversation history (session), agent working memory (context), and durable workflow state (run checkpoint/journal). Do not treat them as interchangeable.

### 7.4 Skills

The SDK `AgentSkills` plugin progressively discloses `SKILL.md` metadata, then full instructions via a tool call; the Harness wires it automatically when configured. The plugin **does not turn skill metadata into a reliable access-control policy**. Referenced scripts/resources are usable only through actual tools available to the agent, and permissions must be enforced there. [S8]

**VenAI skill asset proposal:** `SkillSpec {skill_id, revision, workspace, owner, description, instructions_ref, trigger_rules?, permitted_resource_refs, status, checksum, eval_set_ref}` stored as a versioned management resource. Put large instruction/reference assets in S3 and metadata/grants in DynamoDB. At run compilation, pin the skill revision and freeze the authorized list. Do not allow arbitrary remote URL fetch or script execution merely because a `SKILL.md` lists one.

**Two activation strategies, both valid:**

| Activation | Approach | Best for | Risk / test |
|---|---|---|---|
| Deterministic | VenAI checks document type, flow stage or data field and supplies exact relevant instructions | Contract field extraction, regulated rules, high-repeatability tasks | More rules/metadata; reliably applied |
| Model-selected | SDK `AgentSkills` discovers metadata and calls skill loader when useful | Broad assistants, varied query types | Model may never load needed skill; another call can add latency |

**Small reversible pilot:** decompose `intellidoc_strands/prompt.py` into three to five focused skills (termination dates, reset schedule, business-day adjustment, etc.), plus a short always-on system prompt. Compare (A) today's prompt, (B) model-selected skills, (C) deterministic skill injection, and (D) all skills inlined under the same dataset and caching regime. Add a skill-load-rate evaluator and verify whether expected skills were actually invoked.

### 7.5 Skills vs tools vs subagents vs workflows

| Concept | Does | Does not do | VenAI resource type |
|---|---|---|---|
| Skill | Supplies conditional domain instructions/reference material | Guarantee a tool permission, run a fixed business pipeline | Versioned Skill |
| Tool | Performs a specific capability or API action | Decide overall workflow or safety policy independently | Versioned Tool + grant |
| Subagent | Performs a delegated reasoning task with its own loop/tool context | Automatically inherit correct tenant/budget/policy without wrappers | Agent referenced by another Agent |
| Workflow | Defines deterministic sequence, parallel/conditional routing and review | Automatically require an LLM agent in every node | Flow/Workflow |
| Harness | Preassembles an agent's loop/context/tools | Manage multi-tenant resource lifecycle or distributed workflow checkpoints | Optional internal runtime profile |

### 7.6 Harness adoption hypothesis

Adopting the Harness whole is warranted only if its tested defaults measurably outperform the equivalent SDK-built assistant on *quality, latency, cost, trace fidelity and maintainability*, and all unwanted defaults are demonstrably disabled. Otherwise borrow the successful component or idea without adopting the factory as the VenAI core.

---

## 8. Guardrails, policy, interventions and human review

### 8.1 Enforcement hierarchy

**The server is the security boundary, not the agent author, system prompt, skill or plugin.** Policy must be enforced consistently for direct agent runs, flow nodes, models from guest apps, child agents, MCP tools and remote team-contributed tools.

| Boundary | VenAI required check | SDK or Harness assistance | Authoritative implementation |
|---|---|---|---|
| Compile/publish | Tool/model references, grants, class of data, risk, budget and eval gate | SDK type validation/agent construction | VenAI ResourceRegistry + Cedar |
| Request ingress | Principal, workspace, agent/run grants, rate limit | None | VenAI API auth and access resolver |
| Before model call | Approved inference profile, Bedrock guardrail, PII/prompt policy, cost and region | Model adapter, hook/intervention | VenAI ModelClient / gateway + IAM restrictions |
| Before tool call | Tool registration, schema, grants, data scope, side-effect risk and human approval | Typed interventions and interrupt | VenAI ToolDispatcher + Approval service |
| After tool call | Result schema, untrusted data treatment, redaction and size limits | Hook / intervention / tool result transformation | VenAI result-processing layer |
| Before response | Output schema, sensitive disclosure, confidence/quality requirements | Structured output support | VenAI OutputGate |
| After run | Audit, event completion, budgets, eval sampling | SDK telemetry and eval hooks | VenAI Run service and Eval platform |

Strands SDK **interventions** provide typed decisions (`proceed`, `deny`, `guide`, `confirm`, `transform`) and ordering/error behavior, more explicit than arbitrary hooks. They are a strong extension point for VenAI integration. [S9] In a shared service, however, credentials and actual tool dispatch must also prohibit bypassing them.

### 8.2 Human-in-the-loop architecture

The SDK can raise interrupts / confirmation requests. VenAI must add a **generic Approval record and resume API** that survives process exit, enforces first-valid-decision wins, authenticates the approver, reconciles timeouts and records the exact pending tool call and arguments hash.

**Proposed lifecycle:** `tool.requested -> policy.ask -> run.paused -> approval.pending -> approval.resolved -> run.resumed -> tool.executed -> run.completed`. A rejected request should return an inspectable denial to the agent rather than silently reissuing the same side effect. For long waits, use DynamoDB/S3 and a new worker invocation, not an in-memory blocked Lambda.

**Retry warning:** Resuming an interrupted agent does not guarantee exactly-once external writes. A tool that creates a ticket or sends an email needs a stable `tool_call_id`, idempotency handling and explicit unknown-outcome reconciliation.

---

## 9. Evaluations: what to retain and what to add from Strands Evals

**Keep VenAI as the eval management system.** It already reportedly supports datasets, experiments, evaluator adapters, optimizer suggestions, promotion decisions and HITL workflows. Strands Evals should become an **optional evaluator/runner provider**. The official Strands Evals SDK provides output/trajectory evaluation, failure detectors, red teaming, user/tool simulators and a CLI, and is documented for Python. [S3], [S10]

| Eval dimension | VenAI today (reported) | Candidate from Strands Evals | VenAI integration |
|---|---|---|---|
| Golden datasets | Exists across apps | Case/experiment constructs | Read VenAI dataset; convert to eval cases without duplicating source of truth |
| Field extraction accuracy | Existing domain/DeepEval evaluators | Output evaluator, rubric/judge | Keep deterministic field correctness as primary; judge only suitable non-exact tasks |
| Output schema validity | App-specific validators | Output scoring and failure detection | Enforce structured output + schema evaluator on every release |
| Tool selection/usage | Possible from ad hoc traces | Trajectory/tool-level evaluation | Add expected tool/no-tool calls, forbidden tool usage, argument constraints |
| Safety testing | Guardrails and evaluation datasets | Detectors / red-team tasks | Add attack cases for prompt injection, unsafe tools, cross-tenant access |
| Multi-turn consistency | Varies by app | User and tool simulators | Pilot only on assistant agents; capture state and expectations |
| Latency/cost | Existing cost ledger and metrics | Evaluate run and compare outputs | Preserve authoritative VenAI cost accounting; reconcile evaluator usage |
| Release gate | Existing promotion/optimizer workflow | CLI/CI nonzero exit on failure | Keep VenAI release gate; export status back to PR/CI |
| Production monitoring | Existing metrics and histories | Post-run evaluation of sampled trajectories | Sample bounded production runs with privacy and evaluator-cost limits |
| Reproducibility | Versions vary between inline prompts and records | Cases and scores alone insufficient | Pin agent/prompt/skills/tool/model/guardrail/judge revisions for each eval run |

### 9.1 A useful EvalAdapter seam

```python
# VenAI conceptual adapter, not the public Strands Evals API.
class EvaluatorAdapter(Protocol):
    async def evaluate(self, run_or_trace, cases, evaluator_config) -> list[EvalResult]: ...

# Adapt different backends independently:
#   ExistingDeepEvalAdapter
#   StrandsEvalsAdapter
#   DeterministicContractValidator
#   DomainSpecificScorer
```

**Never allow a new evaluator provider to silently make production side effects.** For a document extraction eval, mock output writers and user-notification tools; record eval-specific `RunContext` and storage namespace. A Copilot screenshot flags possible IntelliDoc eval writes to DynamoDB. Verify before running comparative experiments.

### 9.2 Baseline and gating matrix

| Change | Primary quality check | Safety / reliability gate | Performance checks |
|---|---|---|---|
| Strands SDK upgrade | Same golden extraction and scoring sets | No new permissions, secret leakage or missing audit; rollback demonstrated | p50/p95 latency, tokens, cost, errors |
| Harness assistant pilot | Long-session task success, context retention | Shell/web/file disabled unless explicitly approved; memory isolated | Context/cache hit, total USD, user-perceived latency |
| Agent-as-tool replacement | Same Veera scoring outcomes | Depth limit, propagated tenant grants, child cost rollup | Parallel speedup vs existing threads |
| Skills refactor | Field accuracy, skill-load coverage | No script/external URL execution; correct version pin | Quality per 1k tokens, cache and latency |
| Intervention policy | Disallowed tool and model cases | Fail closed; approval single-resolution, trace complete | Additional latency overhead |
| Trace adapter | Span completeness and event attributes | Redaction, retention and access boundaries | Instrumentation overhead and data volume |
| Flow Graph trial | Correct join, retry, branch and partial-failure behavior | Idempotent recovery with side effects | Memory, concurrency, run duration |

**Use paired evaluations with fixed datasets and reproducible configuration, and repeat stochastic runs.** A small observed improvement in one demonstration is not evidence to migrate the whole platform.

---

## 10. Observability and execution records

**Adopt the Strands SDK's OTEL tracing where it provides complete agent/model/tool spans, but keep VenAI's business run journal, audit trail and cost ledger as independent authoritative records.** A trace is diagnostic telemetry, not sufficient evidence that a side-effecting tool executed exactly once or that a human approved it.

**Canonical proposed event attributes:** `run_id`, `workspace_id`, `agent_revision`, `flow_revision`, `parent_run_id`, `step_id`, `tool_call_id`, `model_profile`, `policy_decision_id`, `eval_run_id`, `trace_id`, `event_type`, `sequence`, `outcome`, `timing`, `cost`, `payload_ref`. Exclude secrets and raw PII by default.

**Operational outputs:** CloudWatch/OTEL exporter, per-agent/run dashboards, run history/status API, trace UI, cost reconciliation, and quality/regression sampling. Keep high-cardinality trace payloads and sampled content in appropriate log/trace/S3 storage, not endlessly in DynamoDB.

---

## 11. DynamoDB and S3 migration implications

Avoid using the Harness's memory/session implementation as a reason to rewrite VenAI's storage. Choose **access patterns first**, and extend existing entities when that preserves export/import, retention and data-scoped models.

| Resource or data | Reported source | Proposed change | Migration / risk |
|---|---|---|---|
| Agent | `StrandsAgentModel` | Add `schema_version`, owner/workspace, `draft/published/current`, runtime profile, versioned refs, limits, tool policy | Dual-read existing inline fields and new refs; publish immutable snapshots |
| Prompt | Inline agent string + `PromptTemplateModel` | Consolidate optional `prompt_ref` and revision, retain inline fallback during migration | Prevent sudden prompt changes due to `latest` resolution |
| Tool | AST allowlist and MCP nested tools | Optional `ToolModel`: ID, rev, schema, owner, annotations, executor type, grants | Preserve allowlist as enforcement; don't treat registry as auto-execute |
| Skill | No runtime `SkillModel` reported | `SkillModel` metadata, revision and S3 instruction/reference pointers, trigger policy | Start only after successful A/B pilot; scripts disallowed by default |
| Guardrail/policy | `GuardRailsModel`, custom policy | Keep Bedrock guardrail; add approved model/tool intervention refs | Avoid duplicating Cedar source-of-truth |
| Flow | `FlowModel` sequential list and UI pattern fields | Stage/spec version, bounded retry/timeout; optional graph semantics with validated join rules | Maintain existing sequential execution for legacy records |
| Run | `ExecutionHistoryModel`, invocation/request-response | Add pinned dependency manifest, status/checkpoint, cost and parent-child relationships | A new Run table or extend history, depending on query patterns |
| Events | Logs, metrics, some OTEL and history | Append-only normalized events or thin indexed journal + S3/trace storage | TTL, write volume, per-run sequencing and idempotent appends |
| Approval | Per-app HITL / external HITL | Generic Approval records, assignee group, status and durable resume token | Coexist with old HITL until parity |
| Session | Per-agent/application state where present | Optional SessionStore with workspace/user scope, TTL and single-writer protocol | Do not create session state for stateless extraction |
| Evaluation | `app/evaluation` records | Add `adapter`, `trajectory_ref`, immutable evaluator/judge/model revisions | Preserve existing datasets and promotion framework |
| Artifact | S3 files and payloads | Namespaced, content-hashed snapshots, tool outputs, skill assets | Encryption, sensitive data retention and per-tenant permissions |

### DynamoDB implementation guardrails

- Resource identity + revision should use **conditional writes**; `current` is a separate environment-scoped pointer and runs pin a snapshot at start.
- A DynamoDB run journal should support **deduplication by event/tool-call ID**, write ordering and status transitions. Use S3 for large state and trace payloads.
- Data scope must be enforced even on `list`, `get`, export/import and background worker paths. Reuse `DataScopedModel` semantics where valid.
- Reconcile old `active` flags and new lifecycle states instead of assuming they are equivalent.
- Set retention and deletion rules for prompts, sessions, run payloads, approvals and skill attachments independently.

---

## 12. Three implementation strategies for VenAI

| Strategy | How it works | Advantages | Disadvantages | Recommendation |
|---|---|---|---|---|
| **A. SDK-first, selectively borrow Harness** | Upgrade Strands SDK behind `AgentRuntime`; add tools, interventions, skills and OTEL individually | Control, least surprise, flexible agent/workflow fit, aligns with server governance | VenAI must maintain composition presets and adapters | **Preferred** |
| **B. Harness for all agents with defaults disabled** | Instantiate `create_harness` for every run, override prompt, tools, memory and policies | May accelerate some agent features and reduce assembly code | Risks unseen defaults, difficult compatibility validation, extra layers for deterministic apps | **Not default** |
| **C. Dual runtime profiles** | SDK-based task agents by default; dedicated Harness-derived assistant profile | Fit-for-purpose, permits direct A/B evaluation | Two matrices of configuration/version behavior to test and operate | **Possible after strategy A stabilizes** |

**Alternative to experiment with:** Use Strands SDK Graph for bounded node orchestration inside a worker, while keeping a custom VenAI run-spec executor for retries, durable checkpoints, approvals and large fan-out. This is often a better mix than trying to make all workflows Graph or making all agent runs Step Functions.

---

## 13. Implementation program with concrete deliverables

### Phase 0: Repository and dependency verification

**Deliverables:** exact lockfile and installed version report; map of agent construction/invocation sites; inventory of where Bedrock guardrails and Cedar run; two sample full traces; baseline golden-set and latency/cost metrics for IntelliDoc and Veera; a reproducible upgrade test branch.

**Must answer before design approval:** What is the current Strands `Agent` API version? Which tools can a tenant influence? Does native `strands_agent` execution work? Can an agent/flow evaluation mutate production state? What IAM permissions are available to a worker process?

### Phase 1: Core runtime ports and enforcement, no user-facing API break

1. Create `AgentRuntime`, `ModelClient`, `ToolDispatcher`, `GuardrailService`, `EventSink` interfaces.
2. Build a `VenAIAgentFactory` for existing `StrandsAgentModel` records, preserving known behavior and enforcing one compiled configuration.
3. Define a canonical server-owned `RunContext`, including tenant/data scope and pinned effective policy.
4. Route model/tool invocation through mandatory security and budget checks, rather than app-specific best-effort hooks.
5. Normalize Strands spans to run/step events. Add golden eval in CI.

**Exit:** At least one IntelliDoc path works unchanged from the user perspective; every model/tool call carries run/tenant correlation and cannot bypass registered policy.

### Phase 2: Controlled Strands SDK upgrade and substitution trials

Run independent spikes for (a) SDK revision upgrade, (b) dynamic agent-as-tool replacement in Veera, (c) interventions/HITL, (d) structured output and model retry, (e) OTEL-native tracing. Each has a canary flag and rollback.

**Exit:** No unapproved tool exposure, no statistically meaningful quality regression, no missing cost/audit records, and a documented performance trade-off. Don't attempt all app migrations at once.

### Phase 3: Agent definitions, registry and self-service foundations

Introduce a versioned `AgentSpec` with prompt/tool/skill/model/policy references, validate/publish semantics, immutable releases, and an independent VenAI client SDK. Keep Strands types out of the public contract. Initial support can be limited to restricted single-agent workloads and existing registry tools.

**Exit:** A second team defines, validates, publishes and runs an agent without modifying the shared VenAI backend code, while central grants/evals are enforced.

### Phase 4: Skills and evaluation modernization

Pilot `AgentSkills` and deterministic skill injection using IntelliDoc prompts. Add optional Strands Evals adapter for trajectory, tool-use and red-team checks. Keep VenAI eval and release gates as the system of record.

**Exit:** An evidence-backed skill adoption decision; version-pinned eval reports, including skill usage/latency/cost; no uncontrolled script execution.

### Phase 5: Advanced agents, workflows and durable operations

Benchmark bounded Graph/team patterns, implement generic approval checkpoints, add run journaling/resume and safe retry policies, preserve Step Functions/K8s for long-lived or high-volume work. Consider a Harness-derived assistant profile after separate session/permission tests.

**Exit:** A multi-agent pilot plus a durable workflow pilot recover cleanly from failed workers without duplicate side effects, with clear cost, approval and audit history.

### Phase 6: Operational hardening and expansion

Add tenant-safe streaming/events, inventory, posture checks, lineage, resource grants, SDK compatibility policy, eventual optional MCP serving, schedules and more language clients based on actual team demand.

---

## 14. Priority proof-of-concept design and success measurements

**The most informative two pilots:**

**Pilot A, IntelliDoc:** existing pinned SDK and prompt vs upgraded SDK + structured output vs optional skills. Focus: extraction accuracy and data isolation with minimal runtime change. Use actual representative document types and golden validations.

**Pilot B, Veera:** existing six-agent thread pool vs SDK agents-as-tools or bounded Graph. Focus: concurrent execution correctness, policy propagation into child agents, tool-call limits, tail latency, cost and trace visibility.

**Optional Pilot C, an internal assistant:** SDK-assembled assistant vs restricted Harness. Focus: session continuity/context, authorized tools, prompt caching, quality and operational overhead. Run only in a sandbox with explicit no-shell/no-unapproved-network settings.

### Weighted scorecard (per candidate, 0–3 each)

| Category | Weight | Hard acceptance constraint |
|---|---:|---|
| Tenant isolation, Cedar, data scope and credential boundaries | 25% | No bypass; fail closed |
| Output quality, schema correctness, evaluation evidence | 20% | Meets current golden set tolerance |
| Runtime/durability fit with Lambda, K8s, Step Functions | 15% | No unhandled crash/retry side effects |
| Trace, cost, audit and approval completeness | 15% | Every call attributable to run and tenant |
| Maintainability, reduced custom code, upgrade stability | 10% | Documented adapter and rollback |
| Latency, token cost, cache behavior, worker overhead | 10% | Within app-specific SLO and cost budget |
| Developer ergonomics, local dev, tests and docs | 5% | Self-service is feasible and safe |

**Do not average away a failed hard constraint.** For example, an improved extraction score cannot justify an unscoped S3 tool or unapproved shell access.

### Suggested test fixture inventory

- Authorized vs unauthorized workspace/model/tool calls and nested child-agent access.
- Tool returns HTML/prompt-injection text; malicious skills metadata; unregistered MCP tools.
- Multiple parallel children under quota, timeout/cancellation and retry chaos.
- Human approve/reject/expire race, duplicate webhook, worker crash after side-effecting tool call.
- Graph fan-in with one fast and one slow branch, failure in one branch, conditional skip and continuation semantics.
- Strands SDK vs Harness agent prompt/context behavior on long documents, token caches and session restore.
- Eval run isolation, evaluator/model revisions, and prevention of production writes.

---

## 15. Decisions and anti-patterns

### Decisions to record as ADRs

1. **Runtime foundation:** SDK-first vs dual profiles; criteria for allowing Harness prebuilt tools.
2. **Hard policy boundary:** exact model/tool/data gates, IAM and secret scope, how interventions map to Cedar/Bedrock.
3. **Agent spec schema:** stable versioned format with revisions, defaults and migration rules.
4. **Tool execution contract:** in-repo typed tools vs remote worker pull/webhook vs MCP tools and approved secrets.
5. **Skill semantics:** on-demand vs deterministic; no script execution, versioning, evaluation.
6. **Agent/run durability:** journal/checkpoint, pause/resume, retry and uncertain side effects.
7. **Graph role:** bounded in-process orchestration vs durable VenAI flow executor vs Step Functions.
8. **Evaluation ownership:** VenAI management and gates vs Strands Evals as a replaceable adapter.
9. **Telemetry:** canonical event business facts vs OTEL traces, cost reconciliation, retention and sensitive payloads.
10. **Upgrade cadence:** SDK/Harness compatibility matrix, dependent-app golden eval gates, rollback.

### Avoid

- Treating the Harness as a turnkey VenAI managed agents server.
- Equating the Strands Harness SDK with the public `venai-sdk` client.
- Enabling default shell, arbitrary filesystem writes, open web access or executable skill scripts in shared runtimes.
- Treating `allowed-tools` in skill YAML as a permission enforcement mechanism.
- Assuming SDK Graph equals a durable Map/Step Functions executor.
- Relying on hook callbacks alone to enforce cross-tenant policy.
- Putting raw secret/PII content in traces to improve debugging.
- Rewriting a mature eval platform simply because Strands Evals exists.
- Resolving mutable agent/model/skill names in the middle of a run.
- Using Graph's default Python OR join for a workflow that requires all branches.
- Claiming current SDK features are present in VenAI's old pinned version without an executable compatibility test.

---

## 16. Final recommended target state

**VenAI remains a governed resource and execution platform.** Other teams create agents using the VenAI UI, YAML or Python client and reuse the platform's approved model profiles, prompts, skills, tools, knowledge and flow primitives. The managed server resolves and pins the effective configuration; builds Strands SDK Agents behind a versioned `AgentRuntime` port; runs workflows on its own bounded/durable orchestration; and enforces data scope, Cedar, guardrails, approvals, cost, evaluation and audit independently of each client.

**Strands Harness SDK is the default agent-loop engine. Strands Harness is an optional provider of tested, convenience defaults where the workload truly benefits. Strands Evals contributes additional scoring engines, not the control plane.** This approach preserves VenAI's strongest assets and supports incremental adoption of new Strands features without letting the framework set enterprise governance requirements.

The first valuable engineering milestone is not a new SDK method. It is **one existing app with the agent factory, model/tool policy, canonical events and eval gates working end to end**, measured and rollback-safe. The client SDK can then expose that well-governed capability consistently to other teams.

---

## 17. Sources, provenance, and verification status

### Internal references

- **[V1]** `VenAI_Technical_Reference_v10.md`, Version 1.0, December 7, 2026. Relevant sections: 1–10 (execution and early Harness/skills assessment); 29–31 (platform capabilities and external SDK designs); 37 (platform modernization and DynamoDB tables); 38–49 (VenAI ideal architecture). **Repository claims are Copilot screenshot reports, not independently executed tests.**
- **[V2]** `VenAI_Ideal_Target_State_and_Implementation_Proposal.md`, Version 1.0, December 7, 2026. Target-state architecture, phases, contracts and risks. This comparison is a **separate** decision-oriented technical document, not a replacement.

### Official external references, verified December 7, 2026

- **[S1] Strands harness overview:** <https://strandsagents.com/docs/user-guide/harness/>. Its current default behaviors and positioning.
- **[S2] Strands Harness SDK overview:** <https://strandsagents.com/docs/user-guide/sdk/>. Underlying `Agent`, tools, model providers, plugins, interventions and multi-agent primitives; current version banner.
- **[S3] Strands Evals:** <https://strandsagents.com/docs/user-guide/evals-sdk/>. Separately installable evaluation features and CLI.
- **[S4] Compose Harness with SDK:** <https://strandsagents.com/docs/user-guide/harness/composing-with-sdk/>. `create_harness()` yields a plain `Agent` and may be replaced with direct SDK composition.
- **[S5] Strands SDK tools:** <https://strandsagents.com/docs/user-guide/sdk/tools/>. Tool security and MCP/custom tool composition.
- **[S6] Session management:** <https://strandsagents.com/docs/user-guide/sdk/agents/session-management/>. Persistence, snapshot and session concurrency semantics.
- **[S7] Graph:** <https://strandsagents.com/docs/user-guide/sdk/multi-agent/graph/>. In-process Graph, conditions, Python OR-style joins and fail-fast behavior.
- **[S8] Agent Skills:** <https://strandsagents.com/docs/user-guide/sdk/plugins/skills/> and <https://strandsagents.com/docs/user-guide/harness/configure/skills/>. Progressive disclosure, `AgentSkills`, sources and optional Harness wiring.
- **[S9] Interventions:** <https://strandsagents.com/docs/user-guide/sdk/agents/interventions/>. Typed `proceed`, `deny`, `guide`, `confirm` and `transform` decisions, error modes.
- **[S10] Evals evaluators:** <https://strandsagents.com/docs/user-guide/evals-sdk/evaluators/>. Output/tool/trajectory and related levels.
- **[S11] OTEL traces:** <https://strandsagents.com/docs/user-guide/sdk/observability-evaluation/traces/>. SDK tracing and exporters.
- **[S12] Harness source and SDK packages:** <https://github.com/strands-agents/harness-sdk>. Source tree shows separate preassembled harness and underlying Python/TypeScript SDK packages.
- **[S13] SDK hooks:** <https://strandsagents.com/docs/user-guide/sdk/agents/hooks/>. Lifecycle instrumentation and typed callbacks.
- **[S14] Strands SDK interruptions:** <https://strandsagents.com/docs/user-guide/sdk/interrupts/>. Pause and resume mechanisms.

### Claims this document does **not** make

- That the VenAI private code has been inspected directly or that its production execution is exactly as described in screenshots.
- That Strands Graph supplies durable multi-hour workflow state, exactly-once external tool side effects or Step Functions Map semantics.
- That installing Harness or Harness SDK automatically enables versioned VenAI agent management, cross-team grants, policy enforcement and billing.
- That a preassembled Harness default is safe in the VenAI shared Lambda/K8s environment.
- That upstream examples will run with VenAI's reported `strands-agents~=1.8.0` without an upgrade and compatibility review.

**Next engineering artifact after this proposal:** A short proof-of-concept ADR and contract-test suite for `VenAIAgentFactory + StrandsRuntime + ModelClient + ToolDispatcher`, based on the exact resolved dependencies in `ven-ai-be`.
