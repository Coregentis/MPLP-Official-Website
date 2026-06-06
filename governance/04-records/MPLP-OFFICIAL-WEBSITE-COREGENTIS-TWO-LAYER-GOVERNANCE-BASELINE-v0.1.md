---
entry_surface: repository
entry_model_class: website_surface
doc_type: governance
status: final
authority: repository
doc_id: "MPLP-OFFICIAL-WEBSITE-COREGENTIS-TWO-LAYER-GOVERNANCE-BASELINE-v0.1"
surface_role: website_surface_governance
record_state: final
title: "MPLP Official Website Coregentis Two-Layer Governance Baseline v0.1"
---

# MPLP Official Website Coregentis Two-Layer Governance Baseline v0.1

## Purpose

This record closes the Coregentis two-layer governance baseline for
`MPLP-Official-Website` as the MPLP website/publication surface repo.

The Coregentis canonical workspace root is
`/Users/jasonwang/Documents/AI_Dev/Coregentis`.

## Repository Role

| Field | Value |
|:---|:---|
| Repo | `/Users/jasonwang/Documents/AI_Dev/Coregentis/MPLP-Official-Website` |
| Role | `WEBSITE_SURFACE` |
| Authoritative upstream | `/Users/jasonwang/Documents/AI_Dev/Coregentis/MPLP-Protocol-Dev` and public OSS projection where applicable |
| Remote authority | `origin` after inspection, task branches only unless explicitly authorized |
| Not authority for | MPLP protocol truth, package truth, package publication, certification authority, release authority |

## Two-Layer Governance

Layer A: Repository Governance defines website source surfaces, public copy,
metadata, JSON-LD, generated/site artifacts, publication boundaries, remote
authority, and claim boundaries.

Layer B: Codex Agentic Harness requires
`.agents/skills/agentic-harness-goal-preflight/SKILL.md` and
`governance/codex-goals/CODEX-GOAL-TEMPLATE.md` for every non-trivial Goal.
Goals must execute `SCTM`, `GLFB`, `ITCM`, `RBCT`, `VIM`, and `PRM`.

Repository methods `DIV`, `TSV`, `XCV`, `SCV`, `SUC`, and `EVC` apply only when
the Goal touches their relevant repository surfaces.

## SOT Boundary

| Layer | Boundary |
|:---|:---|
| `L0 Protocol Truth` | MPLP-Protocol-Dev only |
| `L1 Projection Source` | Website source and copy traced to upstream protocol/public projection truth |
| `L2 Generated Artifact` | Generated site artifacts only with provenance |
| `L3 Verification Evidence` | Website checks are evidence, not protocol or release authority |
| `L4 Publication Surface` | Website is a publication surface and requires claim-boundary review |
| `L5 Downstream Runtime/Product` | Downstream examples must not redefine protocol truth |
| `L6 Codex Execution Governance` | `AGENTS.md`, `.codex/config.toml`, `.agents/skills`, `.codex/skills`, Goal Template |

## Public Claim Boundary

Website copy may project governed MPLP protocol/public OSS truth. It must not
claim certification authority, endorsement authority, official-standard status,
regulator approval, legal-compliance proof, vendor ranking, package release
readiness, or registry authority without explicit owner authorization and
source evidence.

## Forbidden Authority Misuse

This repo must not be used as MPLP protocol truth, package truth, package
publication root, npm publish root, PyPI upload root, registry mutation
authority, tag authority, seal authority, PR merge authority, or L0 schema
mutation authority without explicit owner approval.

V1.0_release is frozen as migration/evidence source only and must not be
treated as global MPLP SOT.

## Cross-Repo Rules

Dev -> Website projection requires an explicit messaging/projection goal.
Website -> Dev feedback requires explicit candidate/evidence intake scope. No
cross-repo sync, copy, cherry-pick, source restoration, or dist restoration is
authorized by this baseline.

## Blocking Verdicts

Relevant blockers include:

- `BLOCKED_WORKSTREAM_AUTHORITY_MISMATCH`
- `BLOCKED_LOCAL_REPO_AUTHORITY_MISMATCH`
- `BLOCKED_REMOTE_AUTHORITY_MISMATCH`
- `BLOCKED_CROSS_REPO_SYNC_NOT_AUTHORIZED`
- `BLOCKED_OWNER_AUTHORIZATION_REQUIRED`
- `BLOCKED_PUBLIC_PROJECTION_AUTHORIZATION_REQUIRED`
- `BLOCKED_V1_USED_AS_GLOBAL_MPLP_SOT`
- `BLOCKED_DEV_TRUTH_REQUIRED`
- `BLOCKED_DOWNSTREAM_REPO_USED_AS_PROTOCOL_TRUTH`
- `BLOCKED_SCHEMA_TRUTH_SOURCE_MISSING`
- `BLOCKED_L0_MUTATION_WITHOUT_SCHEMA_INTAKE`
- `BLOCKED_WEBSITE_USED_AS_PROTOCOL_TRUTH`

## Forbidden Action Compliance

No npm publish. No PyPI upload. No tag. No seal. No merge. No registry
mutation. No package version change. No L0 schema mutation. No package artifact
generation. No source/dist restoration. No public projection push is authorized
by this baseline.

## Final Verdict

`WEBSITE_SURFACE_TWO_LAYER_GOVERNANCE_BASELINE_RECORDED`
