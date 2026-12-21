# DSMEI Echo Contract Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate contracts, not operational certification

## 1. Purpose and responsibility

An echo is a scoped response to an intelligence interaction, not necessarily an answer, a truth assertion, or a successful execution. Per-node echo intelligence performs local admission, interpretation, qualified dispatch, in-situ computation and response construction. The caller independently admits and groups responses against its task contract. The responder owns local execution and disclosure; the caller owns task-level interpretation and integration. Both verify the interaction.

The proposed contracts apply to agents, services, human-supervised workflows and recursively composed FIUs. They support intelligence consumption and the discovery of residuals that may motivate intelligence production. They do not establish autonomous learning or interoperability by themselves.

## 2. Identity and common envelope

Each record inherits version 0.1.0, evidence maturity `PROPOSED`, qualification `NOT_ASSESSED`, lifecycle `CANDIDATE`. IDs `DSMEI-EC-xxx` identify local contract families, not globally allocated UTNs or concrete response instances. Families can be combined; a composite contract requires separate qualification. References below are candidate associations, not executable IDG edges.

| Field | Obligation |
|---|---|
| echo_id, contract_id, contract_version | Instance identity and contract compatibility |
| call_id, parent_call_id, caller, responder | Correlation and party binding |
| subject_id, subject_revision, task_scope | Exact subject and applicability |
| driver_ref, perspective_ref, mapping_version | Directional semantic binding |
| status, payload, unit | Typed response and meaning |
| evidence_roots, derivation_refs, observation_revision | Provenance and freshness |
| qualification_ref, uncertainty, coverage | Scope of validation and unresolved obligations |
| dependency_versions, authority_ref, expiry | Versioned admission and disclosure |
| residual_refs, resource_usage | Follow-up and bounded computation |

These are logical fields, not a frozen wire schema. Authentication, integrity, replay protection and authorization must be enforced by the deployment; a field asserting authority is not a grant.

## 3. Canonical echo statuses

| Status | Meaning |
|---|---|
| POSITIVE | Qualified response satisfying the specified positive condition |
| PARTIAL | Some usable evidence, incomplete requested coverage |
| NEGATIVE | Qualified evidence against the specified condition |
| UNKNOWN | No decisive result under the current contract |
| NOT_UNDERSTOOD | Semantic interpretation or mapping unresolved |
| NOT_AUTHORIZED | Requested operation or disclosure denied |
| DEFERRED | Response postponed within a declared policy |

Silence, timeout and transport failure are local interaction observations, not negative evidence. Admission rejection is distinct from a responder status. POSITIVE is not necessarily overall task PASS; NEGATIVE is not necessarily a global FAIL. A qualified negative witness can decide a conjunction only if it addresses a mandatory condition. PARTIAL may contain such a witness. Conflict is an integration condition, not an eighth wire status. Preserve the original response and its reason when projecting to a decision domain.

## 4. Candidate echo contract records

### DSMEI-EC-001 — Per-Node Response

- **Responsibility:** Bind a local result to the requested responsibility and subject.
- **Output obligations:** Typed result, applicability, local method version and evidence references.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Reject foreign subjects, unsupported semantics and unqualified local methods.
- **Registry associations:** DSMEI-S-006; DSMEI-M-010; DSMEI-P-011; DSMEI-IP-003; DSMEI-CD-001; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-002 — Decision-Only Echo

- **Responsibility:** Return a bounded decision without claiming complete diagnostics.
- **Output obligations:** Decision, decisive witness or unresolved reason, evaluated and skipped obligations.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Compare with full evaluation under the same fixed conjunction; never claim skipped evidence.
- **Registry associations:** DSMEI-S-007; DSMEI-M-012; DSMEI-P-008; DSMEI-IP-003; DSMEI-CD-002; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-003 — Complete-Diagnostics Echo

- **Responsibility:** Return all required diagnostic obligations within the declared scope.
- **Output obligations:** Per-obligation status, evidence and explicit missing fields.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Check coverage against requested obligations; budget exhaustion is incomplete.
- **Registry associations:** DSMEI-S-007; DSMEI-M-012; DSMEI-P-018; DSMEI-IP-003; DSMEI-CD-005; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-004 — Provenance and Evidence Root

- **Responsibility:** Preserve evidence origin and derivation for grouping.
- **Output obligations:** Root identity, source, observation version, derivation links and integrity reference.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Deduplicate repeated root observations; distinct roots do not prove independence.
- **Registry associations:** DSMEI-S-007; DSMEI-M-011; DSMEI-P-013; DSMEI-IP-004; DSMEI-CD-011; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-005 — Semantic Qualification

- **Responsibility:** Verify the meaning and applicability of a response.
- **Output obligations:** Perspective, mapping version, unit, scope and qualification reference.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Reject device mass substituted for travel mass even with identical units.
- **Registry associations:** DSMEI-S-003; DSMEI-M-018; DSMEI-P-012; DSMEI-IP-008; DSMEI-CD-006; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-006 — Uncertainty and Conflict

- **Responsibility:** Represent uncertainty and incompatible observations without forced consensus.
- **Output obligations:** Uncertainty type, assumptions, interval or distribution if justified, conflict references.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Retain incompatible same-version observations; reject unsupported probabilities.
- **Registry associations:** DSMEI-S-009; DSMEI-M-013; DSMEI-P-015; DSMEI-IP-004; DSMEI-CD-011; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-007 — Directional CCC Evidence

- **Responsibility:** Separate common and directional residual evidence.
- **Output obligations:** Typed operands, comparison direction, commonality and residual references.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Test direction reversal and missing operands; commonality is not covariance.
- **Registry associations:** DSMEI-S-007; DSMEI-M-014; DSMEI-P-006; DSMEI-IP-004; DSMEI-CD-002; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-008 — Scoring Tree Evidence

- **Responsibility:** Support scoped aggregation with explicit dependence assumptions.
- **Output obligations:** Leaf references, aggregation rule, weights, uncertainty and hard gates.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Compare against reference aggregation; scores cannot compensate for denied authority.
- **Registry associations:** DSMEI-S-009; DSMEI-M-013; DSMEI-P-015; DSMEI-IP-004; DSMEI-CD-011; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-009 — Residual and Adaptive Recall

- **Responsibility:** Expose unresolved obligations and bounded follow-up requests.
- **Output obligations:** Residual ID, reason, affected obligation, prior call and recall budget.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Recall only relevant obligations; preserve unresolved status when no admissible probe exists.
- **Registry associations:** DSMEI-S-010; DSMEI-M-015; DSMEI-P-018; DSMEI-IP-006; DSMEI-CD-005; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-010 — Delta and Freshness

- **Responsibility:** Update affected evidence without silently changing semantics.
- **Output obligations:** Base revision, new revision, change type and dependency references.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Reject wrong base; compare incremental and full results; requalify semantic changes.
- **Registry associations:** DSMEI-S-017; DSMEI-M-025; DSMEI-P-017; DSMEI-IP-003; DSMEI-CD-004; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-011 — Composite Echo

- **Responsibility:** Expose a qualified external result from recursive cooperation.
- **Output obligations:** Joint contract, member contribution references, coverage, residuals and resource accounting.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Check joint qualification, duplicate resource use and cycles; member success alone is insufficient.
- **Registry associations:** DSMEI-S-016; DSMEI-M-024; DSMEI-P-024; DSMEI-IP-004; DSMEI-CD-013; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

### DSMEI-EC-012 — Authority and Disclosure

- **Responsibility:** Enforce response disclosure independently of execution and retention.
- **Output obligations:** Authorized projection, operation scope, expiry and revocation reference.
- **Admission:** Verify correlation, subject, contract, applicable semantics, freshness and disclosure scope before use.
- **Proposed qualification:** Reject unauthorized fields and stale grants; do not infer permission to train or retain.
- **Registry associations:** DSMEI-S-021; DSMEI-M-034; DSMEI-P-028; DSMEI-IP-010; DSMEI-CD-009; DSMEI-IHP-006.
- **Evolution boundary:** Preserve the declared responsibility and coverage semantics; requalify changed meaning, authority or dependencies.

## 5. Grouping, decision and uncertainty

Group admitted observations by subject, obligation, semantic scope and evidence root. Identical repeats do not increase evidence count. A conflicting payload under the same immutable echo identity is an integrity error. For a root with comparable observation revisions, use the newest admissible revision and retain history; incomparable revisions require explicit conflict handling. Conflicting observations at the same revision remain unresolved rather than being averaged away. Distinct roots can still share upstream evidence.

For a fixed conjunction of mandatory predicates, FAIL dominates UNKNOWN, PASS requires every predicate to pass, and otherwise the result is UNKNOWN. This rule applies only to qualified predicate decisions; authorization failures and unresolved semantic mappings are separately recorded. Decision-only short circuiting is sound for this rule, but cannot satisfy a complete-diagnostics contract. Other aggregation rules require their own qualification.

Two-Ways CCC can organize common evidence and directional residuals. It does not establish statistical independence. For a fixed linear score with comparable random variables X and fixed weights w, variance is w^T Sigma w when the covariance matrix Sigma exists. For two equal-weight variables each with variance 4, correlations 0, 0.75 and 1 yield score variances 2, 3.5 and 4 respectively. These are analytical illustrations, not estimated market risks or calibrated truth probabilities. Nonlinear scores and adaptive weights require additional analysis. Hard semantic, authority and applicability gates cannot be offset by a high score.

Echo Count != Independent Evidence Count. Echo Score != Truth Probability. Consensus != Proof. Stopping != Resolution.

## 6. Residual-driven growth and dependency maintenance

A residual record identifies an unresolved obligation, reason, evidence references, semantic scope, candidate intervention and remaining budget. Recall may request a missing observation, a discriminating semantic probe, or an independent verification. It must not retry denied operations without new authority. A repeated call is not new independent evidence by default.

Evidence deltas may update a leaf without changing its mapping. Semantic deltas can invalidate a mapping and dependent decisions. Authority deltas block affected future operations and reuse according to policy; they do not magically undo external effects. IDG records must bind actual assets and versions. Lineage and registry associations are not dependency edges. Retention, training and transfer require separate grants. MET separates generation, execution and verification; MTE (Minimal Threshold Evolution) selects a justified bounded intervention meeting qualification and improvement thresholds, including deferral when appropriate.

## 7. Executable reference lab

The following standard-library Python fixture illustrates admission, root deduplication, conflict preservation and targeted recall. It assumes trusted version and authority flags, a fixed travel-mass predicate, and integer grams. It is not a network protocol or independent verifier.

```python
from dataclasses import dataclass, replace
from itertools import product

@dataclass(frozen=True)
class Echo:
    id: str
    root: str
    rev: int
    value: int | None
    call: str = "c1"
    subject: str = "P1"
    perspective: str = "travel_mass"
    semantic: int = 1
    authorized: bool = True
    qualified: bool = True

def admit(e):
    return (e.call == "c1" and e.subject == "P1"
            and e.perspective == "travel_mass" and e.semantic == 1
            and e.authorized and e.qualified)

def group(echoes):
    ids, roots = {}, {}
    for e in filter(admit, echoes):
        if e.id in ids and ids[e.id] != e:
            raise ValueError("conflicting echo identity")
        ids[e.id] = e
        if e.root not in roots or e.rev > roots[e.root][0]:
            roots[e.root] = (e.rev, {e.value})
        elif e.rev == roots[e.root][0]:
            roots[e.root][1].add(e.value)
    return roots

def decide(roots):
    values = set().union(*(v for _, v in roots.values()))
    if len(values) != 1 or None in values:
        return "UNKNOWN"
    return "PASS" if next(iter(values)) <= 1400 else "FAIL"

def conjunction(xs):
    return "FAIL" if "FAIL" in xs else ("PASS" if all(x == "PASS" for x in xs) else "UNKNOWN")

def short(xs):
    unknown = False
    for x in xs:
        if x == "FAIL": return "FAIL"
        unknown |= x == "UNKNOWN"
    return "UNKNOWN" if unknown else "PASS"

a = Echo("e1", "r1", 1, 1200)
b = replace(a, id="e2")
c = Echo("e3", "r2", 1, 1700)
assert len(group([a,b])) == 1
assert decide(group([a,b])) == "PASS"
assert decide(group([a,b,c])) == "UNKNOWN"
assert decide(group([a,replace(c,rev=2,value=1200)])) == "PASS"
assert decide(group([replace(a,value=None)])) == "UNKNOWN"
assert decide(group([c])) == "FAIL"
assert not group([replace(a,call="foreign"),replace(a,subject="P2")])
assert not group([replace(a,semantic=2),replace(a,perspective="device_mass")])
assert not group([replace(a,authorized=False),replace(a,qualified=False)])
assert decide(group([a,replace(b,value=1700)])) == "UNKNOWN"
try:
    group([a,replace(a,value=1700)])
except ValueError:
    pass
else:
    raise AssertionError("identity conflict accepted")
for xs in product(("PASS","FAIL","UNKNOWN"), repeat=3):
    assert conjunction(xs) == short(xs)
# Targeted recall: one changed leaf in a retained three-leaf decision.
leaves = {"price":"PASS", "mass":"PASS", "runtime":"UNKNOWN"}
assert conjunction(leaves.values()) == "UNKNOWN"
leaves["runtime"] = "PASS"
assert conjunction(leaves.values()) == "PASS"
print("All reference assertions passed; 27 conjunction cases checked.")
```

The duplicate example has two echoes but one evidence root. Adding a conflicting root leaves the result UNKNOWN. Updating that root to a consistent observation resolves this particular fixture, without proving independence. The recall example changes one retained leaf instead of requesting three fresh observations; the code still recomputes the small conjunction. A conventional versioned cache can achieve the same leaf reuse. No wall-clock speedup is claimed.

## 8. Testable hypotheses and baselines

| Hypothesis | Strong baseline | Falsification condition |
|---|---|---|
| Provenance-aware grouping reduces duplicate evidence inflation | Provenance DAG with deduplication | No improvement in duplicate-induced errors at comparable cost |
| Qualified semantic admission reduces false decisions | Typed schema adapter | Equal or worse held-out semantic error rate |
| Residual recall reduces repeated work | Incremental query engine | No net lifecycle saving at equal correctness and coverage |
| Uncertainty-aware scoring improves calibration | Calibrated statistical ensemble | Worse held-out calibration or decision loss |
| Composite echo contracts improve safe reuse | Typed workflow engine | No improvement in reuse cost or contract violations |

Measure false acceptance, false exclusion, unresolved coverage, provenance integrity, predicate and communication counts, verification cost and maintenance cost. Compare identical task contracts and budgets. Separate synthetic fixtures from held-out cross-system experiments. Include failures, denied requests and timeouts rather than reporting only successful echoes.

## 9. Integration and open residuals

The Calling Driver Registry specifies request families; this registry specifies response obligations. IHP advertises authorized echo contracts, not proof of current availability. The Interaction Primitive Registry defines ECHO, GROUP and RECALL operations. The Method Registry organizes candidate implementations. The forthcoming IDG Registry should distinguish semantic, evidence, resource and authority dependencies; the Qualification and Evidence Registry should record actual scoped test results. SISL remains the primary research home for secondary structure organization; BUSI for growing partner and organization intelligence. No external IDs are allocated here.

Open work includes authenticated distributed envelopes, persistent replay protection, independent qualification, uncertainty calibration under shared evidence, partial-order versioning, bounded recursive integration, and atomic resource commitments. A first MVP should implement two read-only independent processes with typed request and echo contracts, then add persistent dependency tracking, learned mapping proposals and recursive cooperation in separate qualified stages.

## 10. Release boundary

All twelve contract families remain candidates. The reference fixture tests selected local logic only; it does not qualify the full registry or demonstrate autonomous learning, real authentication, distributed execution, CCC implementation, statistical calibration or full IDG propagation. Cross-registry reference existence is checked separately from semantic consistency. Future changes must preserve stable identities, version changed contracts, record evidence and retain explicit unresolved obligations. Registration is not qualification; qualification is not operational authorization.
