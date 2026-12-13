# RUN102 — NEBULA EventMem RUN097: All-Repository Integration Plan

**Date:** 2026-12-14  
**Master Repository:** `EkaDo-Ekasit/NEBULA-EventMem-RUN097`  
**Scope:** `all` — connected GitHub repository inventory under `EkaDo-Ekasit`  
**Master Cell:** `NS-TC-000001`  
**Architecture intent:** one logical cell; distributed, domain-owned repositories; append-only evidence; review-before-merge.

## 1. Executive summary

RUN097 is designated as the integration planning and navigation root for the NEBULA EventMem RUN097 workstream. This designation does **not** transfer ownership of domain code, make RUN097 a replacement for other master/control-plane repositories, or imply that repositories are already connected at runtime.

The current RUN097 default branch is `main`. Its inspected Git tree contains only `README.md` (329 bytes; blob SHA `2241000802112f1409325030f8b587152b14e459`). The README is treated as immutable source material for this change. The repository had no open pull requests in the inspected listing at the time of the survey.

The account-wide connected-repository inventory returned 186 unique repository IDs across two pages: 175 private, 11 public, and 0 archived. This is an identity/metadata inventory, **not** a full content, security, dependency, or runtime audit of all 186 repositories.

## 2. Survey record and limits

### Master repository snapshot

| Field | Observed value |
|---|---|
| Repository | `EkaDo-Ekasit/NEBULA-EventMem-RUN097` |
| Repository ID | `1495197038` |
| Visibility | Public |
| Default branch | `main` |
| Archived | No |
| Repository size | 1 KB (GitHub metadata size field) |
| Main commit at survey | `e181a9521dcde2f7fa21d91d780d4d26d1c3b782` |
| Main tree | `e181a9521dcde2f7fa21d91d780d4d26d1c3b782` |
| Tracked files in inspected tree | `README.md` only |
| Open PRs returned | 0 |

### Account-wide inventory

| Measure | Count |
|---|---:|
| Unique connected repositories | 186 |
| Private | 175 |
| Public | 11 |
| Archived | 0 |
| Inventory pages inspected | 2 (100 + 86) |

The prior account inventory snapshot contained 177 repositories (170 private, 7 public). All 177 were still present in this survey, with nine additional repository names observed since that snapshot:

- `NEBULA-Spatial-Oncology`
- `NEBULA-EventMem-RUN097`
- `Nebula-RUN098.1-Spatial-Lab`
- `Token-Supply-XR`
- `Hematopoiesis-Biological-Reference-Plane-NS-TC-000001`
- `Umbrella-cord-`
- `Umbilical-Nexus-Control-Plane`
- `NEBULA-EventMem-Portable-Vesicle`
- `NEBULA-N-001-Global-Registry-Closure`

Counts are point-in-time results from the connected installation search. They do not prove that every repository is accessible for content review or that any runtime integration is active.

## 3. Repository roles and ownership boundaries

The following is a **proposed routing map**, based on the previously recorded RUN094 distributed map and repository naming/context. It is not evidence of live service connectivity. Validate each role against the current repository contents before implementation.

| Concern | Candidate repository | Proposed responsibility | Boundary |
|---|---|---|---|
| RUN097 planning root | `NEBULA-EventMem-RUN097` | Integration plan, navigation, decision/evidence index | Do not absorb domain source code |
| API/control-plane index | `ekadonis-api` | API and master index | Separate runtime/API ownership |
| Orchestration/governance | `Umbilical-Nexus-Control-Plane` | Research routing and governance | No assumed live orchestration |
| Integration adapters/policy | `Update-Hub` | Connector policy and adapter boundaries | Credentials and external writes remain disabled until approved |
| Mitochondrial model | `Era-mitrochondial` | R02/R03 domain model (candidate) | Simulation/specification only |
| Cancer/spatial model | `Era-Cancer`, `NEBULA-Spatial-Oncology` | R01 and spatial-oncology domain (candidate) | No clinical interpretation or biological action |
| Time-cell core | `NS-TC-000001-Unified-Digital-Time-Cell` | R04/R06 time-cell records (candidate) | Preserve canonical identity and event history |
| Portable vesicle | `NEBULA-EventMem-Portable-Vesicle` | Portable packaging/continuity artifacts | Do not fork canonical history |
| RUN098.1 spatial lab | `Nebula-RUN098.1-Spatial-Lab` | Spatial simulation and research iteration | Treat as separate domain source |
| Global registry | `NEBULA-N-001-Global-Registry-Closure` | Registry/closure evidence (candidate) | Validate schema and provenance before linking |

Names and role labels above are candidate mappings, not verified source-code facts. Where role ownership is ambiguous, record an open question rather than moving files or declaring a canonical source.

## 4. Integration principles

1. **Preserve originals:** no deletion, overwrite, mass rename, or repository consolidation as part of this plan.
2. **Append-only evidence:** add manifests, references, audit records, and decisions without rewriting historical records.
3. **One logical cell, distributed implementation:** retain `CELL_ID=NS-TC-000001` and `CELL_COUNT=1` as logical identity metadata; repository count is not cell count.
4. **No fabricated provenance:** do not invent hashes, timestamps, measurements, repository roles, test results, or live readings.
5. **Source ownership:** each domain repository remains the owner of its source and domain-specific schemas until explicitly changed through reviewed PRs.
6. **PR-only changes:** all proposed repository changes must be isolated on branches and submitted as pull requests. No direct `main` writes or automatic merges.
7. **Least privilege:** do not copy secrets, tokens, private keys, credentials, or personal data into manifests or logs.
8. **Simulation boundary:** EventMem, mitochondrial, spatial, oncology, and synthetic-cell components are computational models only; no wet-lab, clinical, treatment, or biological actions are authorized.
9. **External integrations are proposals:** no Gmail/Outlook/Slack/Spotify/Apple Music/Binance/Skyscanner/Booking/Trip/Calendar/Supabase/Vercel/Canva synchronization, deployment, token operation, or external write is implied by this plan.

## 5. Proposed integration architecture

### 5.1 Control and data separation

- **Control plane:** repository registry, policy, approvals, routing, and audit metadata.
- **Domain plane:** EventMem engine, time-cell model, spatial simulation, mitochondrial model, and other domain-owned artifacts.
- **Adapter plane:** provider-specific connectors behind explicit interfaces; credentials isolated from source and logs.
- **Evidence plane:** append-only event references, source commit identifiers, schema versions, checksums computed from actual bytes, and review outcomes.
- **Presentation plane:** RUN097 dashboard/navigation can reference source artifacts but must not silently become a second source of truth.

### 5.2 Event envelope (proposal; not yet implemented)

A future cross-repository event contract should define, at minimum:

- `event_id` — stable unique identifier;
- `cell_id` — logical cell identifier (`NS-TC-000001`);
- `source_repository` and `source_commit` — provenance;
- `event_type` and `schema_ref` — typed event and schema reference;
- `occurred_at` and `recorded_at` — separately defined timestamps with timezone;
- `sequence` — monotonicity scope explicitly defined by the owning subsystem;
- `payload_ref` — immutable payload location/reference;
- `integrity` — algorithm and digest calculated from the actual serialized payload;
- `simulation_only` — explicit safety boundary where applicable.

Do not standardize field semantics or generate digest values until the owning repositories and actual payload formats have been reviewed.

## 6. Staged execution plan

### Stage 0 — Inventory and provenance (current)

- Record the 186-repository identity inventory and its timestamp.
- Record repository visibility, default branch, archive state, and access limitations.
- Preserve this plan and the original README in RUN097.
- Mark content audit status separately from inventory status.

**Exit gate:** inventory snapshot is reproducible and every claim is labeled as observed, inferred, or pending validation.

### Stage 1 — Domain repository discovery

Review the candidate repositories in Section 3, starting with README, default-branch tree, manifests, schemas, CI workflows, branch protection, and open PRs. For each repository, capture:
- repository ID and default branch;
- current commit SHA;
- source paths and owner;
- tests/workflows and latest status;
- dependencies and licenses;
- existing PRs and unresolved review findings;
- secret, permission, and external-write boundaries.

Do not treat the current inventory as completion of this stage.

### Stage 2 — Contract and compatibility review

- Compare event schemas, IDs, timestamp semantics, sequence scope, and serialization.
- Identify duplicate or conflicting ownership without deleting either source.
- Define versioned schema compatibility rules independently of the logical cell identity.
- Add a provenance map linking artifacts to repository and commit SHA.
- Document unresolved conflicts as issues/decisions.

### Stage 3 — Read-only integration prototype

- Build a read-only registry/index first.
- Resolve repository references and source commit metadata.
- Validate event envelopes against fixtures from the actual owning repositories.
- Add deterministic tests for duplicate detection, ordering, replay, missing references, and malformed payloads.
- Keep provider credentials and external writes disabled.

### Stage 4 — Controlled adapter enablement (separate approval)

Only after explicit review:
- enable one provider adapter at a time;
- use scoped credentials stored outside the repository;
- require idempotency, retry limits, audit logs, and allowlisted destinations;
- require human approval for outbound writes, deployment, financial operations, or data export;
- provide a disable/rollback procedure that does not erase append-only evidence.

### Stage 5 — Operational readiness

- CI and security checks pass;
- schema and migration review complete;
- access-control and secret-boundary review complete;
- disaster recovery and append-only backup/restore tested;
- owners approve the relevant PRs;
- deployment and external operations receive separate authorization.

## 7. Risk register and review gates

| Risk | Required control / evidence |
|---|---|
| Conflicting source-of-truth files | Domain owner map; no automatic file copying |
| Duplicate events or replay | Idempotency key, replay tests, defined sequence scope |
| False provenance or fabricated hash | Hash only actual serialized bytes; record algorithm and source |
| Cross-repository permission leakage | Least-privilege tokens, explicit allowlists, no secrets in Git |
| Unsafe external writes | Read-only default; per-provider approval and audit |
| Unreviewed database/schema changes | Migration review, backup, RLS/authorization tests |
| CI/dependency supply-chain risk | Pin review, dependency scan, workflow permission review |
| Biological/clinical overreach | Simulation-only labels; no clinical or wet-lab execution |
| Scope mistaken for full audit | Separate inventory completion from content/security audit |

## 8. Pull request and change policy

This document is intended to be added as one new file on a dedicated branch and proposed through a **Draft Pull Request** to `main`.

- No existing file is to be modified in this PR.
- No merge is authorized by creating the PR.
- Reviewers should verify the inventory snapshot, candidate role mapping, and scope limitations.
- Subsequent implementation work should use separate, narrowly scoped PRs in the repository that owns each component.
- If evidence contradicts a proposed role, amend the plan through a follow-up PR; do not silently rewrite history.

## 9. Acceptance checklist

- [ ] RUN097 is used as planning/navigation root, not an unapproved code monorepo.
- [ ] Existing README and historical artifacts remain unchanged.
- [ ] Account inventory is labeled as identity-level only.
- [ ] Candidate repository roles are confirmed by their owners.
- [ ] Event contract is validated against real source fixtures.
- [ ] Read-only prototype passes deterministic tests.
- [ ] Secrets, credentials, and personal data are excluded from Git.
- [ ] External integrations remain disabled until separately approved.
- [ ] Simulation-only boundary is enforced.
- [ ] All implementation changes are reviewed and merged only by authorized maintainers.

## 10. Current execution status

| Item | Status |
|---|---|
| RUN097 repository metadata/tree/README inspection | Complete (limited snapshot) |
| Open PR listing for RUN097 | No open PRs returned |
| Account-wide identity inventory | Complete for 186 returned entries |
| Full source-code audit of 186 repositories | Not performed |
| Candidate role mapping | Proposed; requires validation |
| Integration implementation | Not started |
| External synchronization/deployment | Not authorized |
| This plan | Proposed through Draft PR |

**End of RUN102 plan.**
