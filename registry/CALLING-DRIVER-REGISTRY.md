# DSMEI Calling Driver Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate driver contracts, not deployed executable capabilities

## 1. Purpose and responsibility

A Calling Driver is a scoped representation of an intended intelligence interaction. It binds a task seed to a target responsibility, perspective, payload, qualification requirements and expected echo. Natural language is one representation, not the universal execution contract. The driver is neither the original seed nor the method that generates it, and a driver is not an entire calling path.

The caller owns task-level perspective selection and driver qualification; computation may be delegated. The responder publishes an authorized IHP projection and controls local admission, execution and echo qualification. Both sides verify the interaction. Direct calling is preferred when qualified and economical; bounded Mountain-Echo discovery is appropriate when uncertainty remains. Neither mode bypasses authority or resource limits.

## 2. Common record and envelope

Each family below has a stable local identifier `DSMEI-CD-xxx`, version 0.1.0, evidence maturity `PROPOSED`, qualification `NOT_ASSESSED`, and lifecycle `CANDIDATE`. Families are not mutually exclusive: a composite can contain SQL, residual and method-reference drivers. A family identifier is not an instance identifier or a global UTN allocation.

A driver instance should bind the following logical fields. These are proposed contracts rather than a frozen wire schema.

| Field | Responsibility |
|---|---|
| driver_id, family_id, schema_version | Identity and representation compatibility |
| seed_ref, task_ref, correlation_id | Task provenance and response binding |
| caller, target, responsibility_ref | Explicit parties and requested responsibility |
| perspective_ref, mapping_ref | Directional semantics and mapping qualification |
| payload, applicability, mode | Typed request and direct/exploratory intent |
| dependency_versions, profile_ref | Freshness and semantic dependencies |
| authority_ref, effect_class | Separate operation permissions and effect limits |
| budget, deadline, depth_limit | Bounded execution and discovery |
| echo_contract_ref | Response status, evidence and completeness obligations |
| provenance, parent_call | Traceability and recursive organization |

Authority references are not self-issued grants. Admission must verify identity, integrity, freshness, scope, operation permission, applicability and available budget. Resource projection is not reservation. A driver that cannot be understood must not silently be reinterpreted as a different qualified request.

## 3. Candidate driver family records

### DSMEI-CD-001 — Language-Based Calling Driver

- **Payload and responsibility:** Natural-language request with explicit task, scope and response obligations.
- **Primary failure boundary:** Ambiguous intent or ungrounded interpretation.
- **Proposed qualification:** Clarify ambiguous terms; compare with a typed reference request.
- **Registry associations:** DSMEI-S-004; DSMEI-M-008; DSMEI-P-012; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-002 — CCC-Based Calling Driver

- **Payload and responsibility:** Typed CCC expression with operands, direction, comparison contract and thresholds.
- **Primary failure boundary:** Reversing direction or treating commonality as independence.
- **Proposed qualification:** Test asymmetric comparisons, boundary cases and missing operands.
- **Registry associations:** DSMEI-S-008; DSMEI-M-014; DSMEI-P-006; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-003 — SQL-Based Calling Driver

- **Payload and responsibility:** Parameterized read-only query or typed relational expression with schema version.
- **Primary failure boundary:** Unauthorized columns, injection, or incorrect joins.
- **Proposed qualification:** Validate allowed operations, schema, row scope and reference results.
- **Registry associations:** DSMEI-S-004; DSMEI-M-008; DSMEI-P-010; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-004 — Delta-Based Calling Driver

- **Payload and responsibility:** Changed asset or subject, base revision, new revision and change type.
- **Primary failure boundary:** Applying a delta to the wrong base or confusing evidence and semantic changes.
- **Proposed qualification:** Reject stale base; compare incremental result with full recomputation.
- **Registry associations:** DSMEI-S-010; DSMEI-M-025; DSMEI-P-017; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-005 — Residual-Based Calling Driver

- **Payload and responsibility:** Unresolved obligation, prior correlation, evidence gap and remaining budget.
- **Primary failure boundary:** Repeating resolved work or treating unknown as negative.
- **Proposed qualification:** Verify targeted recall and preservation of unaffected results.
- **Registry associations:** DSMEI-S-010; DSMEI-M-015; DSMEI-P-018; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-006 — UTN-Based Calling Driver

- **Payload and responsibility:** Namespaced type/name reference, semantic version and requested responsibility.
- **Primary failure boundary:** Assuming identical names imply semantic equivalence.
- **Proposed qualification:** Check namespace, version and independently qualified mapping.
- **Registry associations:** DSMEI-S-003; DSMEI-M-006; DSMEI-P-001; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-007 — Event Sequence Calling Driver

- **Payload and responsibility:** Ordered event vocabulary, time basis, gap rules and matching scope.
- **Primary failure boundary:** Confusing event order, missing events or temporal alignment.
- **Proposed qualification:** Compare with exhaustive sequence oracle including gaps and ties.
- **Registry associations:** DSMEI-S-008; DSMEI-M-005; DSMEI-P-003; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-008 — Structural Pattern Calling Driver

- **Payload and responsibility:** Typed nodes, links, constraints and structural matching semantics.
- **Primary failure boundary:** Unqualified pruning or mismatched graph semantics.
- **Proposed qualification:** Test boundary candidates and compare with exhaustive structural matching.
- **Registry associations:** DSMEI-S-008; DSMEI-M-005; DSMEI-P-004; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-009 — Method Reference Calling Driver

- **Payload and responsibility:** Method identity, version, input binding and applicability contract.
- **Primary failure boundary:** Invoking stale or unauthorized method or transferring execution rights.
- **Proposed qualification:** Check exact version, scope, qualification and execution grant.
- **Registry associations:** DSMEI-S-005; DSMEI-M-001; DSMEI-P-025; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-010 — Method Candidate Calling Driver

- **Payload and responsibility:** Candidate procedure or artifact reference, test contract and isolation budget.
- **Primary failure boundary:** Executing unverified proposals in production.
- **Proposed qualification:** Isolate execution and require independent verification before activation.
- **Registry associations:** DSMEI-S-020; DSMEI-M-028; DSMEI-P-025; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-011 — Scoring Tree Calling Driver

- **Payload and responsibility:** Evidence leaves, aggregation rules, hard gates and uncertainty model.
- **Primary failure boundary:** Double counting roots or allowing scores to override hard gates.
- **Proposed qualification:** Test correlated evidence, missing leaves and noncompensatory gates.
- **Registry associations:** DSMEI-S-009; DSMEI-M-013; DSMEI-P-015; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-012 — FIU Reference Calling Driver

- **Payload and responsibility:** Versioned flow reference, input/output contract and resource bounds.
- **Primary failure boundary:** Assuming component qualification proves flow qualification.
- **Proposed qualification:** Verify composition, dependencies, authority and effect boundaries.
- **Registry associations:** DSMEI-S-012; DSMEI-M-020; DSMEI-P-023; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

### DSMEI-CD-013 — Composite Calling Driver

- **Payload and responsibility:** Typed child drivers, dependency order, join rules and shared budget.
- **Primary failure boundary:** Cycles, duplicate effects, transitive authority or resource overcommitment.
- **Proposed qualification:** Check joint qualification, canonical resources and bounded recursion.
- **Registry associations:** DSMEI-S-016; DSMEI-M-024; DSMEI-P-024; DSMEI-IHP-005; DSMEI-IP-002.
- **Evolution boundary:** Preserve the requested responsibility and echo obligations when changing representation; requalify changed semantics, applicability or dependencies.

## 4. Driver generation and selection

Calling Driver Intelligence (DSMEI-S-004) converts a seed and task context into candidate drivers using the caller's partner intelligence, target IHP and CPTU mappings. DSMEI-M-008 describes generalized driver construction; DSMEI-M-009 describes adaptive dispatch. A learned proposal is not a qualified driver merely because it is fluent or syntactically valid.

A candidate selection procedure is:

1. Localize target responsibilities and authorized profile projections.
2. Select a task perspective and check directional mapping qualification.
3. Generate compatible driver candidates, including direct method references where available.
4. Apply noncompensatory admission gates; rank only admissible candidates by expected cost, evidence completeness and uncertainty.
5. Dispatch within a shared budget; integrate echoes and localize residuals.
6. Retain successful generation methods only after independent qualification and explicit retention authority.

Exploratory drivers may use an explicitly authorized clarification contract without a fully qualified task mapping. Their responses remain exploratory evidence until qualified. A direct production call requires a qualified mapping and applicable method contract. No score can compensate for missing authority.

## 5. Composition and adaptive recall

A composite driver is a representation of coordinated obligations, not proof of a qualified organization. Its child calls bind parent correlation, canonical resource identities and individual permissions. Joint contracts specify ordering, joins, completeness, termination and failure handling. Cycles must be rejected or handled by an explicitly qualified bounded recurrence. Shared resources require global feasibility checks and, where effects are involved, appropriate commitment semantics.

A decision-only echo contract may permit short-circuiting after a decisive qualified failure. A complete-diagnostics contract may not. NOT_EVALUATED is a local execution marker, not an echo status or negative evidence. The seven echo statuses remain POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. Silence is not NEGATIVE.

A residual driver should reference the unresolved obligation rather than repeat the original request. Evidence deltas may permit targeted recomputation; semantic deltas may invalidate the mapping itself. The IDG must distinguish actual executable dependencies from family associations and method lineage.

## 6. Reference experiment: representation and semantic admission

The following executable illustration uses synthetic laptop records and integer grams. The caller asks for travel mass at most 1400 g; the responder exposes device and charger mass. A language driver and a structured driver share a manually qualified mapping. The example tests admission and semantic equivalence within this narrow fixture, not natural-language understanding or actual remote execution.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Driver:
    family: str
    scope: str = "travel"
    semantic_version: int = 1
    qualified: bool = True
    execute: bool = True
    retain: bool = False
    budget: int = 1

rows = [(1100, 100), (1300, 400), (1200, None), (1400, 0)]

def run(d, row, current=1):
    if not d.execute or not d.qualified or d.semantic_version != current:
        return "BLOCKED"
    if d.budget < 1 or d.scope != "travel":
        return "BLOCKED"
    if d.family not in {"language", "structured"}:
        return "BLOCKED"
    device, charger = row
    if charger is None:
        return "UNKNOWN"
    return "PASS" if device + charger <= 1400 else "FAIL"

language = Driver("language")
structured = Driver("structured")
expected = ["PASS", "FAIL", "UNKNOWN", "PASS"]
assert [run(language, r) for r in rows] == expected
assert [run(structured, r) for r in rows] == expected
assert run(replace(structured, scope="device"), rows[1]) == "BLOCKED"
assert run(structured, rows[0], current=2) == "BLOCKED"
assert run(replace(structured, execute=False), rows[0]) == "BLOCKED"
assert run(replace(structured, qualified=False), rows[0]) == "BLOCKED"
assert run(replace(structured, budget=0), rows[0]) == "BLOCKED"
assert run(replace(structured, family="unsupported"), rows[0]) == "BLOCKED"
assert run(structured, rows[0]) == "PASS" and not structured.retain
assert run(replace(structured, semantic_version=2, qualified=False), rows[0], 2) == "BLOCKED"
print("Driver admission: all 10 assertions passed")
```

BLOCKED is a local admission outcome, not an eighth echo status. The fixture uses a shared evaluator and manually assigned qualification flags; agreement does not demonstrate independent evidence or successful translation. No language parser, SQL executor, differential tree, network, authentication, autonomous driver generation or persistent registry is implemented. The experiment does not qualify any family for deployment.

## 7. Computational economy and learning

For N comparable tasks, let d be repeated discovery plus execution cost, h retained-driver selection, validation and execution cost, B construction and qualification cost, and M maintenance and recovery cost. Retention is economically favorable under these assumptions when N(d-h) > B+M. Costs must include communication, failed proposals, verification and invalidation. A conventional typed adapter or cache may achieve the same savings; measure against it rather than a deliberately weak baseline.

MET separates generation, execution and verification. MTE (Minimal Threshold Evolution) concerns justified bounded evolutionary interventions, not simply choosing the shortest payload. A new driver family is warranted only when responsibility or representation residuals justify it; reuse, simplification and retirement are legitimate alternatives.

## 8. Testable hypotheses

| Hypothesis | Strong baseline | Metric and falsification |
|---|---|---|
| Qualified driver selection reduces discovery cost | Typed service catalog | Total cost at equal coverage; reject if no improvement |
| Directional mapping reduces semantic errors | Handwritten adapter | Held-out false acceptance/rejection; reject if no reduction |
| Residual drivers reduce repeated work | Incremental query engine | Evaluations and lifecycle cost; reject if no advantage |
| Learned driver generation improves coverage | Tuned templates | Qualified yield on unseen task families; reject if no gain at equal budget |
| Composite drivers improve reuse | Typed workflow engine | Qualified reuse and joint feasibility; reject if failures or cost increase |

## 9. Governance and cross-registry interfaces

The family associations above are candidate responsibility links, not executable dependencies. Instance-level bindings must identify exact versions and qualification scope. Driver schema changes require compatibility checks; semantic changes require affected mapping requalification. Retention, training, disclosure, transfer and execution permissions are separate. Revocation must block affected operations without implying automatic reversal of external effects.

See [IHP Registry](IHP-REGISTRY.md), [Method Registry](METHOD-REGISTRY.md), [Perspective Registry](PERSPECTIVE-REGISTRY.md), [Interaction Primitive Registry](INTERACTION-PRIMITIVE-REGISTRY.md), and the planned Echo Contract and IDG registries. DSMEI owns interaction contracts; MET owns method-learning research; SISL owns secondary structure research; FIU owns flow encapsulation; BUSI owns growing partner and organization intelligence. These are research interfaces, not certified interoperability.

## 10. Incremental implementation roadmap

R0 registers candidate families and logical contracts. R1 implements typed read-only drivers and independent admission tests in two processes. R2 adds versioned mappings, residual recall and persistent dependency tracking. R3 introduces learned proposals with held-out semantic qualification. R4 evaluates recursive composite drivers, shared resources and authorized method retention. Each stage requires independent acceptance criteria, negative tests and strong baselines before promotion.

**Stable interaction responsibility, growing driver representations, independently qualified methods.**
