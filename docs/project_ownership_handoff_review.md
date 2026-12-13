# Project Ownership Handoff Review

Record: `howlfutureworks/review_project_ownership_handoff`

## Scope

- Repository: `howl-future-works` (HowlFutureWorks).
- As-of commit: `f95876a` (the base of the branch carrying this review).
- Question: after project-level planning moved to HowlProject, do the organization and decision records keep their original owner and stay discoverable, and which project-level planning still sits in this repository?
- HowlProject side (read only, not changed): the workspace `/run/media/system/tallgeese/dev/howl-workspace`. `workspace.json` (schema `howlproject.workspace/v1`) lists `howlfutureworks` among its projects. `projects/howlfutureworks/project.json` has `"id": "howlfutureworks"` and `plan.json` has milestone `organization_contract` and task `review_project_ownership_handoff`, whose acceptance text is the question above.
- Commits that matter:
  - `a6470c0` (2026-10-21, `feat: version the organizational handoff`) is an ancestor of `f95876a`. It versioned the position-to-position handoff schema. It touched only `CHANGELOG.md`, `schemas/handoff.schema.json`, `schemas/examples/handoff.json` and `tests/test_handoff_schema.py`. It is the baseline for this review, but it is not the move to HowlProject.
  - `ae6160d` (2026-12-11, `chore(planning): identify canonical HowlFutureWorks placement`, merged as PR 24) is the commit that points planning at HowlProject. It touched `.howlproject`, `README.md`, `CHANGELOG.md` and `.github/workflows/validate.yml`.
- How "original owner" is judged: an owner statement counts as kept when it exists and is unchanged. The test is a comparison of `a6470c0^` against `f95876a` (`git diff`, plus `git log --follow` on each record). Across that range, `ORG.md`, `CHARTER.md`, `AGENTS.md`, `organization.yaml`, `bots/`, `roles/`, `policies/`, `adr/`, `workforce/`, `routing/` and `schemas/decision.schema.json` have no changes at all. The only edit to a record that states ownership is a new "Project planning" section in `README.md` (`ae6160d`, `README.md:9-13`). The `git log --follow` histories of these files stop at the v0.4.0 publish commit `3d0e1d8` (2026-09-20) or at later feature commits that predate `a6470c0`. So the handoff did not change any recorded owner. A record with no owner statement before the handoff cannot be said to have kept one.
- "Declared owner" means an owner named in the file itself.

## Table A: Organization and decision records

"Changed" means the record's owner statement differs between `a6470c0^` and `f95876a`.

| # | Record type | Location | Owner as declared in the repo | Changed | Discoverable how | Verdict |
|---|---|---|---|---|---|---|
| A1 | Organization identity | `organization.yaml` | No owner field (whole file checked). Final authority is stated at `AGENTS.md:18`: "Human Owner retains final strategic and critical authority." | no | `README.md:18` (Start here, step 1); `docs/REPO_MAP.md:7`; `AGENTS.md` read order | kept (owner is stated by rule, unchanged) |
| A2 | Organization model | `ORG.md` | No owner field. The hierarchy starts with the Owner at `ORG.md:7`. | no | `docs/REPO_MAP.md:9`; `CHARTER.md:984`. Not listed in the `README.md` repository map. | kept (see F8) |
| A3 | Charter | `CHARTER.md` | Owner at `CHARTER.md:25` ("YOU / Owner") and `CHARTER.md:95` ("## Owner / Director"). No owner field. `CHARTER.md:978` says the Google Doc remains the readable founding document (authorship outside this repo, unverified). | no | `README.md:20` (Start here, step 3); repository index `CHARTER.md:982-999` | kept |
| A4 | Roles | `roles/*.md` | `roles/owner.md:1` ("# Owner / Director"); default risk ceiling `R4` at `roles/owner.md:17`. Role files have no owner field. | no | `README.md:46`; `docs/REPO_MAP.md` (People and organization section) | kept |
| A5 | Persistent position catalog | `bots/manifest.yaml` | `staffing_authority: owner` for engineering-manager (`:12`) and auditor (`:57`). Other positions use `engineering-manager` (`:21`, `:30`, `:39`, `:48`). | no | `README.md:47`; `bots/README.md:5` | kept |
| A6 | Policies | `policies/*.yaml` | No policy file has an `owner:` key. Owner authority is a rule, for example `policies/change-control.yaml:3`. | no | `README.md:50` | kept (owner is stated by rule, unchanged) |
| A7 | Architecture decision records | `adr/0001` to `adr/0006` | No ADR has an owner field, and none ever did (`git log -S owner -- adr` is empty). The ADRs carry Status and Date only. `CHARTER.md:137` says the Software Architect "Owns ... ADRs" (role heading at `CHARTER.md:135`). `CHARTER.md:885` lists the Architect as an invoked specialist role, and `bots/manifest.yaml` has no architect position. | no | `README.md:60`; `docs/REPO_MAP.md:35`. `adr/` has no index file. | gap: owner never recorded per record, so none was lost or kept (F1, F2) |
| A8 | Decision record schema | `schemas/decision.schema.json` | Requires `owner` (`:10`, property at `:29`). The example uses `"owner": "owner"` (`schemas/examples/decision.json:5`). | no | `README.md:52` (schemas/ in general) | gap: the schema is checked only against its own example (F1, F3) |
| A9 | Routing decision records | `routing/decision-records/` (`README.md:15` gives the location rule; `TEMPLATE.md`) | Template, `HOWL-007.md` and `HOWL-008.md` have no owner field. Records are for significant delegated executor choices (`routing/decision-records/README.md:3-4`). | no | `routing/decision-records/README.md`; `tests/test_executor_routing.py:49-50` checks that the README and template exist; `README.md:51` names only `routing/` | gap: owner never recorded per record (F3) |
| A10 | Organizational handoff contract | `schemas/handoff.schema.json` (`$id` `howlfutureworks.handoff/v1`, line 3) | No owner field. `from` and `to` are required and are role or position ids (schema description). Example: `schemas/examples/handoff.json:2-4`. | added by `a6470c0`, nothing existing altered | `CHANGELOG.md:9`; `tests/test_handoff_schema.py:14`; `README.md:52` (schemas/ in general) only | kept (see F9) |
| A11 | Workforce roster | `workforce/roster.yaml` | No `owner` key. `manager_ref: owner` for the engineering manager (`:13`) and the auditor (`:83`); the other four employees use `manager_ref: bot-engmgr-0001`. Hire-time profiles keep `manager_ref_at_hire: owner` (`workforce/people/bot-engmgr-0001/profile.yaml:9`, `workforce/people/bot-auditor-0001/profile.yaml:9`). This matches `bots/manifest.yaml:12` and `:57`. | no | `workforce/README.md` ("Current-state source"); `bots/README.md:5`; `docs/REPO_MAP.md` | kept |

Verdict counts for Table A: kept 8 (A1 to A6, A10, A11). Gap 3 (A7, A8, A9).

## Table B: Project-level planning

| # | Planning item | Location | What the repo says now | Verdict |
|---|---|---|---|---|
| B1 | Product roadmap | `product/roadmap/` (only `.gitkeep`) | `README.md:54`, `docs/REPO_MAP.md:30` and `CHARTER.md:989` still say `product/` holds roadmaps. No pointer to HowlProject. | still local (F5) |
| B2 | Discovery, opportunities, product decisions | `product/discovery/`, `product/opportunities/`, `product/decisions/` (only `.gitkeep`); `product/README.md:1-5` | These are product inputs and decisions, not project plans as defined for this review. | not applicable (F5 notes the stale roadmap wording in the same folder) |
| B3 | Backlog and priority ownership | `CHARTER.md:107` and `:251` (Product role); `roles/product.md:5`; `CHARTER.md:436`, `:891` and `:1013` and `AGENTS.md:52` (HowlBoard) | Backlog and priority are assigned to the Product role and to HowlBoard. HowlProject is not mentioned. | still local, boundary with HowlProject unstated (F6) |
| B4 | Work item definitions | `reports/work-items/HOWL-002` to `HOWL-011` (per-item `.json` files and directories, for example `reports/work-items/HOWL-007/product-definition.md` and `reports/work-items/HOWL-011.json:39`, an acceptance criterion) | Per-item problem statements and acceptance criteria remain in this repo. Treating them as backlog items is a judgement. | still local (F7) |
| B5 | Root project marker | `.howlproject:1` (`howlfutureworks`); `README.md:9-13` | The value matches the HowlProject id (`project.json` and `plan.json`, `"id": "howlfutureworks"`). The README says the marker "identifies the canonical engineering plan" and that governance, workforce state and operational records "stay with HowlFutureWorks", but names no location. | handed off (pointer only, see F4) |
| B6 | Placement guard | `.github/workflows/validate.yml:23-26` | CI checks that `.howlproject` equals `howlfutureworks` and that `ROADMAP.md` does not exist. `ROADMAP.md` is absent in this worktree. This is a control, not a plan. | not applicable |
| B7 | HowlProject plan | `/run/media/system/tallgeese/dev/howl-workspace/projects/howlfutureworks/plan.json` (external, read only) | Holds milestone `organization_contract` and task `review_project_ownership_handoff`. It is the destination, outside this repo. | handed off (destination) |

Verdict counts for Table B: handed off 2 (B5, B7). Still local 3 (B1, B3, B4). Not applicable 2 (B2, B6).

## Findings

- F1. Ownership of ADRs was never recorded per record, so the handoff neither kept nor lost it. `adr/0001` to `adr/0006` declare no owner and never did. `CHARTER.md:137` gives ADR ownership to the Software Architect role, which has no position in `bots/manifest.yaml`. `schemas/decision.schema.json:10` requires an `owner`, and its example uses the value `owner` (`schemas/examples/decision.json:5`). The two statements are not reconciled. No change is proposed here.
- F2. `adr/` has no index file. The records are findable only through `README.md:60`, `docs/REPO_MAP.md:35` and a directory listing.
- F3. `schemas/decision.schema.json` does not apply to any decision record in this repo today. `tools/orgctl.py:1151-1155` and `tests/test_structure.py:107-114` check only that each schema has an example and that the example validates. Nothing validates an ADR or a routing record against it. The shapes also differ: ADRs use Status and Date headings, and routing records use `work_item`, `recorded_at` and `selected_executor` (`routing/decision-records/HOWL-007.md:3-8`), none of which the schema requires or defines. No document says what the schema is for, so its intended scope is still open. `routing/decision-records/TEMPLATE.md` has no owner field, and no test or tool checks for one.
- F4. `README.md:11-13` says the `.howlproject` marker "identifies the canonical engineering plan for this repository", but it does not name HowlProject or the path `projects/howlfutureworks/`. Outside this review, the only mention of HowlProject in this repo is `CHANGELOG.md:5`. A reader of this repo cannot find the plan from here.
- F5. `product/roadmap/` is still declared as the roadmap location (`README.md:54`, `docs/REPO_MAP.md:30`, `CHARTER.md:989`). The directory is empty, and nothing points to HowlProject.
- F6. Backlog and priority are assigned to the Product role and to HowlBoard (`CHARTER.md:107`, `:251`, `:436`, `:891`, `:1013`; `roles/product.md:5`; `AGENTS.md:52` says "HowlBoard = authoritative work state"). HowlProject is not mentioned in any of them. In the workspace, HowlBoard and HowlProject are separate registered projects (`workspace.json` lists both; `projects/howlboard/` and `projects/howlproject/` are separate directories). HowlBoard's own roadmap was itself migrated into a HowlProject plan (`projects/howlboard/migration.json`, `plan.json`, milestones `operations`, `canonical_docs`, `integrations`), so the workspace holds canonical plan records for both. That supports the wording "HowlProject holds the canonical plan; HowlBoard is a separate project". It does not show that HowlBoard's role as the live work-state and priority view is stale: that is a plausible view-layer role next to a plan held in HowlProject. This repo does not say where the boundary sits, so a reader cannot tell which one wins when a priority differs.
- F7. The work-item definitions under `reports/work-items/` (HOWL-002 to HOWL-011) still hold problem statements and acceptance criteria in this repo, with no pointer to HowlProject.
- F8. `ORG.md` is not in the `README.md` repository map or Start here list. It is reachable through `docs/REPO_MAP.md:9` and `CHARTER.md:984`.
- F9. The handoff schema from `a6470c0` is named only in `CHANGELOG.md:9`. `README.md:52` mentions `schemas/` in general. Note that this schema is the position-to-position handoff. It is not the move of planning to HowlProject.
- F10. There is no active code owners file. `.github/` contains only `CODEOWNERS.example`, whose lines 2-6 use the placeholder `@OWNER` for `CHARTER.md`, `policies/`, `bots/`, `SECURITY.md` and `RISK.md`. The Owner is therefore not machine-declared as reviewer for these records.
- F11. `CHARTER.md:978` says the Google Doc is the readable founding document. Its authorship and any owner recorded there are outside this repo (unverified).

## Unverified

- The original author of the charter in the Google Doc (F11).
- What `schemas/decision.schema.json` is meant to cover. The evidence shows it covers nothing today (F3), but the intent is not written down.
- Where the boundary between HowlBoard work state and HowlProject plans should sit (F6). Only the separate registration is established.
