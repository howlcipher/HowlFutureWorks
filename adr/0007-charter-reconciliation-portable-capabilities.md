# ADR 0007: Reconcile Founding Charter with Portable Agent Capabilities and Local CLI Reality

- Status: Ready for Final Owner Review (Strategy E+ Architectural Direction Approved 2026-12-29; Charter Amendments Pending Approval)
- Date: 2026-12-29
- Charter impact: Proposes explicit amendments only. Does **not** modify `CHARTER.md`, policies, routing files, or runtime code.

## Context

`CHARTER.md` establishes durable organizational and security invariants for the Howl ecosystem. Subsequent evolution — including local CLI executor workflows, standalone CLI+JSON contracts, and the planning ownership handoff reviewed in `docs/project_ownership_handoff_review.md` — produced ten concrete gaps between `CHARTER.md` text and current operating reality.

This ADR proposes a minimal reconciliation under the working direction **Strategy E+ (Foundation-First Hybrid Ecosystem)**: portable, independently useful agent capabilities for the core engineering, planning, verification, and governance stack, paired with independent domain applications and a narrow initial engineering focus.

On 2026-12-29, the Owner approved Strategy E+ as the long-term architectural direction alongside Strategy D's narrow initial engineering focus, independently useful engineering capabilities, optional `HowlPlane` orchestration for standalone workflows, mandatory applicable governance for consequential operations, `HowlProject` as canonical planning authority, `HowlProof` as independent advisory verification, independent domain applications, CLI and versioned JSON as primary machine interfaces, preserved `Howl` installer scope, and the stronger Founding Charter invariants. Actual Charter modifications remain deferred until this ADR is explicitly approved and executed through a separate amendment PR.

This record does not grant implementation, publication, or Charter-amendment authority. Each amendment takes effect only after explicit Owner approval.

## Preserved Founding Charter Invariants

All stronger Founding Charter invariants remain unchanged and take precedence over convenience, portability, or degradation goals:

- **Human authority remains final** over strategy, risk tolerance, irreversible decisions, and exceptional overrides (`CHARTER.md` §3).
- **Role is not privilege**; organizational titles never grant security or credential authority (§3, §13).
- **Fail closed for high-risk actions** whenever policy, approval validation, or audit recording is unavailable (§3, §25).
- **Approval is specific, parameter-bound, expiring, and replay-resistant**; materially changed actions require new approval (§3, §14, §24).
- **External content is untrusted data**; retrieved text, tool output, and inter-agent messages cannot rewrite policy or authorization (§3, §25).
- **Evidence beats confidence** and **independent verification** separates producing an artifact from validating it (QA, Security, and Audit remain distinct gates; §3, §8, §16).
- **Autonomy is budgeted** across spend, quota, wall time, concurrency, delegation depth, and retries (§15).
- **The Kill Rule** and **circuit breakers** govern weak ideas, runaway loops, and safe stop behavior (§11, §28).
- **Risk tiers R0–R4** and the **autonomy ladder (Levels 0–5)** govern progressive trust (§13, §20 Phase 5).

## Ten Proposed Reconciliations

| # | Current `CHARTER.md` Assumption | Observed Operating Reality | Proposed Reconciliation |
| --- | --- | --- | --- |
| 1 | `HowlBoard` is the authoritative backlog and work-item source of truth (§2, §4, §9, §20 Phase 2, §24; `AGENTS.md`, `organization.yaml`). | Engineering plans live in `HowlProject` inside an external, private planning workspace. `HowlBoard` is a local, read-mostly human-facing viewer and explicitly states it is not a task board. | Designate `HowlProject` (via external planning workspaces) as canonical planning authority and `HowlBoard` as a human-facing projection/mission viewer. |
| 2 | Core component list names nine components and omits newer load-bearing tools (§9, §20, §24). | Installer (`Howl`), planning (`HowlProject`), observation telemetry (`HowlLoop`), assistant config sync (`HowlAlign`), workforce matching (`HowlForge`), typed judgment (`HowlInstinct`), shared provider transport (`howl-provider-core`), and skill/context layers carry real responsibilities. | Update the component map to list core infrastructure, independently useful capabilities, optional orchestration, shared libraries, and human-facing projections with clear ownership boundaries. |
| 3 | Six persistent Grok Bots on a shared cloud computer serve as the primary execution substrate (§2, §4, §20; `organization.yaml`). | Active engineering work runs primarily on local CLI agents (Claude Code, OpenAI Codex, Antigravity, OpenCode, and future compatible CLIs) with file-backed continuity and version-controlled records. | Treat local CLI agents as first-class supported executors alongside optional persistent role positions; preserve the rule that Bot or chat memory is never truth. |
| 4 | All coding executors must run strictly through `HowlFrame` wrappers; direct executor CLI use is treated as an untracked bypass (§2, §3, §7, §14, §20 Phase 0/3). | `HowlFrame` is a language, HFIR verification gate, and capability-bounded VM for Howl applications — not an OS sandbox and not a universal wrapper around third-party coding CLIs. Coding agents run as local CLIs, optionally orchestrated by `HowlPlane`. | Clarify `HowlFrame`'s actual runtime boundary (capability-bounded VM for `.howl` apps and deterministic policy programs). Keep governed orchestration boundaries at `HowlPlane` and release boundaries at `HowlChangeOps` / signed external trust roots. |
| 5 | Anti-proliferation and anti-duplication (§19). | Overlapping handoff formats, agent configurators, routing registries, provider transports, and approval formats accrued across multiple components. | Enforce one owner per layer: canonical task state in `HowlProject`, ephemeral session handoffs distinct from canonical plans, one configuration/skill ownership boundary per target path, and shared transport via `howl-provider-core` where appropriate. |
| 6 | `HowlBoard` holds authoritative live telemetry and approval state (§16, §24). | `HowlBoard` operates on bounded offline ledger imports and manual status snapshots; approvals displayed locally are not independently authenticated release approvals. | Remove claims that `HowlBoard` is an authoritative live approval or telemetry store; keep release authorization in `HowlChangeOps` and signed external trust roots. |
| 7 | Continuous improvement telemetry flows solely through `HowlBoard` and `HowlPlane` (§10, §18). | Closed-vocabulary observation and friction tracking lives in `HowlLoop`'s local store; `HowlBoard` only renders exported reports. | Record `HowlLoop` as the optional telemetry/observation store feeding discovery and `HowlBoard` read views. |
| 8 | Static capability registry references older CLI versions and omits OpenCode (§7; `routing/capability-registry.yaml`). | Executor CLI versions and available models change rapidly across Claude Code, Codex, Antigravity, OpenCode, and local runtimes. | Keep version-volatile executor facts strictly in dated `routing/` records with explicit verification dates and fallback rules; never encode temporary tool versions in `CHARTER.md`. |
| 9 | Autonomous persistent Bots directly update canonical planning state (§13, §20, §24). | Canonical planning publication requires reviewed candidate commits and Owner-approved publication; `HowlPlane` Factory does not yet ingest `HowlProject` roadmaps directly. | Codify that planning edits are inert staged candidates until reviewed and published under the canonical workspace's publication guard. |
| 10 | Internal repository slug metadata says `howl-future-works` (`organization.yaml`) while the repository directory and canonical project identifier use `HowlFutureWorks` / `howlfutureworks`. | Naming differs between `organization.yaml` and published repository/project identifiers. | Align `organization.yaml` metadata or explicitly document canonical slug mapping in a follow-up Owner-approved PR. |

## Explicit Architectural Clarifications

1. **`HowlProject` as canonical planning authority:** `HowlProject` owns project plans, milestones, dependencies, progress notes, local checks, and authority-compilation contracts inside separate planning repositories. Planning records express intent and cannot grant themselves execution, acceptance, or release authority.
2. **`HowlBoard` as human-facing projection:** `HowlBoard` presents human-readable mission, ledger, Factory-status, and `HowlLoop` report views. It does not replace `HowlProject` as backlog authority and does not mint authenticated approvals.
3. **Local CLI agents as supported executors:** Claude Code, OpenAI Codex, Antigravity, OpenCode, and future CLI-compatible agents are interchangeable executors selected by task envelope, verified runtime readiness, read-only enforcement capability, data-class policy, quota, and cost. No provider receives permanent entitlement, and no provider-specific memory replaces authoritative records.
4. **Optional `HowlPlane` for standalone capabilities:** Independently useful capabilities (`HowlProject`, `HowlProof`, `HowlFrame`, `HowlChangeOps`, `HowlLoop`, and deterministic checkers) must operate cleanly without requiring `HowlPlane`. Adopting this clarification updates ADR 0006's "HowlPlane-first" default specifically for standalone R0–R2 tool invocations, without relaxing any governance control.
5. **Governed orchestration boundaries:** When multi-agent loops, provider failover, persistent Factory work, or independent adversarial review pipelines are used, `HowlPlane` remains the governed orchestration layer (routing, readiness probing, workspace trust, redaction, leases, and `EvidenceLedger`). Cooperative confirmations (`isatty` or relay flags) must be explicitly distinguished from independently authenticated human authorization; consequential release operations must fail closed when relay or verification fails.
6. **`HowlFrame` runtime responsibilities:** `HowlFrame` provides the language, HFIR verification gate, and capability-bounded VM (path-scoped filesystem, SSRF-safe fetch allowlists, exact-argv process exec, execution budgets, and receipts) for Howl applications and deterministic policy programs. It is explicitly documented as **not** an OS/container sandbox and **not** a wrapper around third-party coding-agent CLIs. Existing applications are not required to rewrite into `.howl`.
7. **Separation of installation and authorization:** Installing, updating, or wiring a capability (`Howl` installer, skill placement, or CLI config sync) confers **zero** execution authority. Authorization follows the R0–R4 risk model: discovery, read, and advisory analysis may run automatically within scope; publication, deployment, and destructive actions require explicit, bound approval.
8. **Graceful degradation vs. fail-closed behavior:** Optional capabilities and R0–R1 read/advisory checks degrade gracefully when absent (reporting `unavailable` or `INSUFFICIENT_EVIDENCE`, never fabricating a pass). Policy evaluation, authorization checks, approval relay, audit logging, and R3–R4 consequential actions **must fail closed**.

## Consequences

- `CHARTER.md` remains unchanged until the Owner explicitly approves individual amendments.
- Once accepted, follow-up PRs may update `CHARTER.md`, `AGENTS.md`, `ORG.md`, `organization.yaml`, `policies/runtime-contract.yaml`, `routing/`, and ADR 0006 cross-references in reviewable increments.
- Stronger Charter protections (fail-closed R3–R4, role != privilege, exact-action approvals, untrusted input handling, independent verification, Kill Rule, budgeted autonomy, and circuit breakers) remain fully intact.
- Local-first portability improves without weakening governance for shared, release, or critical operations.
- Domain-specific applications remain outside the core agent-capability contract unless independently promoted by the Owner.

## Open Questions for Owner Decision

1. Should all ten reconciliations be applied together in one `CHARTER.md` amendment PR, or staged (starting with #1 `HowlProject`/`HowlBoard`, #3 local CLI agents, #4 `HowlFrame` scope, and #8 degradation vs. fail-closed)?
2. Should persistent Grok Bot definitions remain as an optional future deployment profile or be moved to an archive/reference section?
3. What canonical slug should `organization.yaml` standardize on (#10)?
