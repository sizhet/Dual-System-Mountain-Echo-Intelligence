# SPEC-015 — Hybrid Explicit–Implicit Intelligence and Bidirectional Distillation

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation.  
**Dependencies:** SPEC-005 (Caller-Side Perspective Mapping), SPEC-007 (Adaptive Dispatch), SPEC-009 (Echo Integration), SPEC-010 (Three-Site Growth), SPEC-011 (Intelligence-Ready Assets), SPEC-014 (Growing Interaction Protocol).

## 1. Purpose and scope

This specification generalizes the hybrid intelligence mechanism introduced for the Cross-System Perspective Translation Unit (CPTU) to other DSMEI responsibilities. Explicit intelligence denotes inspectable, executable structures such as differential trees, qualified mappings, rules, scoring trees and calling paths. Implicit intelligence denotes learned representations and functions, including ANN and Transformer models. Neither representation is inherently correct, complete, economical or superior. The objective is qualified cooperation between representations rather than replacement of one by the other.

MUST, SHOULD and MAY express proposed requirements, recommendations and permitted alternatives. The interfaces below are logical contracts, not a frozen wire schema.

## 2. Responsibility separation

| Responsibility | Explicit implementation candidate | Implicit implementation candidate |
|---|---|---|
| Perspective mapping | Differential-tree dispatch | Learned mapping proposal |
| Driver generation | Typed templates and rules | Structured driver generation |
| Adaptive dispatch | Qualified policy tree | Learned ranking or policy proposal |
| Local echo | Registered executable method | Learned local inference |
| Grouping | Dependency-aware grouping rules | Candidate grouping or weighting |
| Protocol evolution | Versioned semantic registry | Candidate semantic extension |
| Calling paths | Qualified dependency graph | Path proposal and ranking |

The owner of each responsibility MUST retain authority over execution, qualification and retention. A learned proposal MUST NOT silently replace a qualified method. A deterministic rule is not automatically a trustworthy verifier: its applicability and evidence must also be qualified.

## 3. Two learning timescales

Fast Local Growth retains verified local changes without waiting for a full model training cycle. Slow Global Learning aggregates authorized, sufficiently representative experience to improve generalization. These are relative timescales, not mandatory deployment locations. Explicit structures may be built offline; implicit models may support controlled online adaptation. Global means broader learning scope, not unrestricted centralization.

An online update SHOULD record its affected dependencies, applicability, provenance and rollback reference. An offline update MUST have a versioned training manifest, evaluation protocol and release decision. Neither update should invalidate unrelated qualified assets without evidence.

## 4. Hybrid reference architecture

```mermaid
flowchart TD
 S[Seed / Delta / Residual] --> C[Hybrid Control Plane]
 C --> E[Explicit methods and differential trees]
 C --> I[ANN / Transformer proposals]
 E --> V[Independent qualification]
 I --> V
 V --> R[Qualified result or directional residual]
 R --> L[Authorized experience ledger]
 L --> E
 L --> T[Offline training and evaluation]
 T --> I
 V --> G[Retention / rollback / retirement]
 G --> C
```

The control plane selects an eligible method or a bounded combination. The qualification plane checks evidence, constraints, uncertainty and applicability. The experience ledger preserves outcome-linked observations, including failures and unknowns, subject to authorization.

## 5. Four intelligence flow paths

| Flow | Direction | Responsibility | Qualification gate |
|---|---|---|---|
| F1 | Explicit → Implicit | Distill qualified methods and outcome-linked examples | Dataset authorization, coverage and held-out evaluation |
| F2 | Implicit → Explicit | Extract candidate rules, mappings, trees or methods | Executability, independent evidence and regression tests |
| F3 | Explicit → Implicit | Assist and qualify implicit proposals | Applicable verifier and evidence checks |
| F4 | Implicit → Explicit | Guide exploration and explicit structural growth | Bounded experiments and independent retention decision |

F1 and F2 are transfer or distillation paths. F3 and F4 are assistance paths; they need not produce a persistent transferred asset. Agreement between a model and the tree that supplied its training labels is not independent corroboration. Distillation is not guaranteed to preserve all intelligence of the source.

## 6. Formal control model

For a responsibility r, context x, versioned assets E and I, define eligible actions A(x,r) as those satisfying authorization, applicability and resource constraints. The controller may select an action maximizing estimated task utility minus weighted cost and risk:

$$a^* \in \arg\max_{a\in A(x,r)} [\widehat U(a,x)-\lambda \widehat C(a,x)-\mu \widehat R(a,x)].$$

The estimates need not be probabilities and MUST be labeled with their semantics. Hard constraints cannot be traded away by a higher score. If no action is eligible, return an explicit residual or defer. An MVP may use deterministic priority rules instead of this optimization.

## 7. Explicit intelligence lifecycle

A differential tree or other explicit asset SHOULD support versioned dispatch, qualified leaf methods, dependency indexing, boundary checks and local repair. A new branch begins as a candidate. Retention requires evidence of improvement or a justified new responsibility, with regression checks against existing qualified behavior. Merge, prune or retire redundant branches when appropriate. Tree depth and node count are not intelligence metrics by themselves; no logarithmic search guarantee is assumed.

## 8. Implicit intelligence lifecycle

Training examples MUST preserve context, target semantics, outcome status and provenance. Include counterexamples, ambiguous cases and abstentions; do not treat missing evidence as a negative label. Split evaluation by relevant time, subject or source groups to reduce leakage. Compare against the current explicit method and a non-hybrid learned baseline. Evaluate distribution shift, uncertainty and resource cost. Deploy a new model first in shadow or bounded trial mode where consequential errors are possible. Record model, dataset and evaluator versions.

## 9. Distillation and qualification contract

A transfer request MUST identify source and target representations, responsibility, intended applicability, allowed data, validation method and budget. Transfer results are candidates until accepted by the target owner. F2 extraction may use symbolic induction, model-generated code or rule proposals, but executable artifacts require isolation and tests. F1 may use supervised learning, ranking or representation learning; training targets must distinguish verified outcomes from historical decisions.

```json
{
  "transfer_id": "synthetic-transfer-015",
  "flow": "F2",
  "responsibility": "perspective_mapping",
  "source": {"asset": "mapping-model", "version": "0.2"},
  "target": {"asset": "mapping-tree", "base_version": "0.1"},
  "candidate": {"kind": "rule", "ref": "candidate-17"},
  "scope": "portable-computer-battery-evidence",
  "authorization_ref": "synthetic-policy-1",
  "evidence_refs": ["synthetic-observation-3"],
  "qualification": {"status": "CANDIDATE", "test_plan": "held-out-unit-and-scope-tests"},
  "budget": {"max_trials": 20},
  "rollback_ref": "mapping-tree@0.1"
}
```

All identifiers and values in this example are synthetic. The contract does not grant permission merely by naming an authorization reference.

## 10. Hybrid dispatch and residuals

Use direct explicit dispatch when an applicable qualified method exists and is economical. When applicability is uncertain, a learned model MAY propose candidates or rank an authorized search space. Use bounded Mountain-Echo discovery when neither representation can resolve the task. Preserve unknown, not-understood, not-authorized and deferred outcomes rather than forcing a positive or negative answer. A residual SHOULD identify the missing responsibility, relevant perspective, evidence gap, direction of next inquiry and remaining budget. Recalling MUST respect loop and fan-out limits.

## 11. Three-site growth and governance

Site A owns caller-side mapping, driver generation, dispatch and integration learning. Site B owns local method and echo qualification learning. Site X is a logical location for authorized shared mappings, semantic contracts and cooperation methods. Sharing a qualified mapping does not imply sharing private trees, model weights or training records. Each site MUST enforce its own access and retention policy, record asset lineage and propagate authorized revocation or invalidation notices. Cross-site distillation requires explicit scope and consent from relevant owners. Prefer moving intelligence requests before moving intelligence assets when this is qualified and economical.

## 12. Delta-aware maintenance and rollback

Profile, semantic, method and model changes MUST identify base and target versions. Use dependency indexes to locate affected mappings, examples, evaluators and calling paths. A version mismatch requires reconciliation or authorized full refresh, not silent patching. Retain immutable evaluation records and a last-qualified deployment reference. Rollback restores eligible prior behavior but cannot restore revoked authorization. Requalification is required when the previous asset is no longer applicable.

## 13. Bottom-up engineering example

Consider a synthetic buyer system A and supplier system B. A seeks a laptop under $1,000, at most 1.4 kg and at least nine hours of battery life. B provides a qualified profile describing weight, price and battery test conditions. An explicit mapping tree resolves known unit conversions and dispatches the correct local method. A learned model proposes that a new field named endurance refers to battery duration. This is only a candidate: the field could describe standby time.

F4 guides a clarification call; B returns the test protocol and units. F3 checks the proposal against qualified semantic constraints. If independent tests establish the mapping, F2 retains an explicit conditional rule scoped to that protocol. F1 later contributes authorized positive and counterexample records to offline learning. A missing battery value remains UNKNOWN. A measured eight-hour value under the required protocol is NEGATIVE. The resulting rule is not generalized to unrelated battery protocols without validation.

## 14. Computational economy

For a fixed workload and quality threshold, compare total lifecycle cost:

$$C_{hybrid}=C_{dispatch}+C_{execution}+C_{qualification}+C_{training}+C_{maintenance}+C_{transfer}.$$

Costs must use consistent units and include amortization over the same evaluation horizon. Report latency, compute, communication and human review separately when they cannot be defensibly combined. Hybrid adoption is justified only if quality, safety and authorization requirements are met and the measured trade-off is favorable. A simple explicit or implicit method may remain preferable. Measure failed calls, residual resolution and maintenance overhead, not only successful inference speed.

## 15. MVP acceptance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Known qualified mapping | Direct explicit dispatch |
| T02 | Novel field | Implicit candidate, not automatic acceptance |
| T03 | Ambiguous semantics | Clarification residual |
| T04 | Missing evidence | UNKNOWN, not NEGATIVE |
| T05 | F1 authorized transfer | Traceable training manifest |
| T06 | F1 unauthorized transfer | Reject without disclosure |
| T07 | F2 extracted rule | Candidate until independent tests pass |
| T08 | F3 shared training source | No false independent corroboration |
| T09 | F4 exploration | Bounded trials and recorded outcomes |
| T10 | Profile delta | Revalidate affected dependencies |
| T11 | Version mismatch | Reconcile or refresh |
| T12 | Regression failure | Block promotion or rollback |
| T13 | Budget exhaustion | Stop with open residual |
| T14 | Revoked authorization | Block reuse despite cached qualification |
| T15 | Economic comparison | Report quality and lifecycle cost for all baselines |

These tests are proposed, not executed. Start with a small explicit mapping tree, a lightweight learned candidate ranker, an independent test harness and an authorized experience ledger. Extend to other responsibilities only after the initial loop is qualified.

## 16. Research hypotheses and open residuals

H1: Local explicit updates reduce adaptation latency relative to periodic full retraining on suitable sparse-change workloads. H2: Authorized F1 training improves held-out mapping coverage relative to a model without qualified interaction examples. H3: F2/F3 qualification reduces consequential errors relative to unrestricted model proposals. H4: F4 improves useful branch discovery per unit of exploration cost. Test these through explicit-only, implicit-only, hybrid-without-transfer and full-hybrid ablations. Report uncertainty and negative results.

Open residuals include extraction fidelity, correlated verifier errors, catastrophic forgetting, distribution shift, cross-site privacy, heterogeneous cost accounting, and when to simplify or retire learned structures. No general superiority claim is established.

## 17. Guiding principle and research relay

**Grow locally where qualified; learn broadly where authorized; transfer intelligence only with explicit scope; retain changes only after verification.**

The hybrid architecture is a candidate reusable secondary intelligence structure in the sense of SISL, not an already qualified library entry. It supports MET-style separation of method generation, execution and verification, and provides an interaction-level foundation for BUSI without assuming centralized collective learning. MTE (Minimal Threshold Evolution) motivates bounded incremental changes; it is distinct from MET (Method Evolution and Transfer).

The next proposed specification addresses recursive multi-system composition, preserving independent responsibilities, qualification boundaries and bounded orchestration as DSMEI scales beyond a pair of systems.
