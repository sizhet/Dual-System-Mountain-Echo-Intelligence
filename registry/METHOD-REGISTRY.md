# DSMEI Method Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate method catalog; not operational certification

## 1. Purpose

A method is an independently describable procedure for performing an intelligence responsibility under a specified contract. A structure organizes responsibility; a method performs it. Multiple methods may implement one structure, and one method may support multiple structures, subject to independent applicability and composition qualification. This catalog supports discovery, selection, generation, execution, verification, retention, inheritance and evolution rather than merely indexing algorithms.

The caller owns task-level perspective selection and mapping; translation computation may be delegated. The responder owns its authorized capability projection and local response qualification. Both verify the interaction. Direct calling is preferred when qualified; Mountain-Echo is a bounded discovery option when uncertainty warrants it.

## 2. Record contract

Every record has a stable local `DSMEI-M-xxx` identifier, canonical name, version, structure references, applicability/input, procedure, output obligation and proposed qualification. All records inherit version 0.1.0, evidence maturity PROPOSED, qualification NOT_ASSESSED and lifecycle CANDIDATE. These IDs are local identifiers, not globally allocated UTNs. Structure references resolve to [INTELLIGENCE-STRUCTURE-REGISTRY.md](INTELLIGENCE-STRUCTURE-REGISTRY.md); they are candidate responsibility mappings, not runtime dependency edges.

A deployable instance additionally requires implementation digest, exact input/output schemas, semantic versions, dependency bindings, resource budget, owner, authority grants, evidence references, failure semantics and qualification scope. No record here grants execution permission. Output obligations include correlation, scope, provenance and residuals where applicable; an absent output is not a negative result.

## 3. Method families

| Family | IDs | Count |
|---|---|---:|
| Interaction and localization | M-001–M-009 | 9 |
| Evidence and adaptive computation | M-010–M-015 | 6 |
| Hybrid learning and protocol | M-016–M-021 | 6 |
| Cooperation and structural evolution | M-022–M-027 | 6 |
| Method learning and governance | M-028–M-035 | 8 |

## 4. Candidate method records

### DSMEI-M-001 — Qualified Direct Calling

- **Structure references:** DSMEI-S-001, DSMEI-S-005.
- **Applicability and input:** Qualified mapping, fresh IHP, seed and budget.
- **Candidate procedure and output:** Dispatch directly through the admitted driver; return correlated echo.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Reject stale mapping or denied authority; compare typed RPC.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-002 — Bounded Mountain-Echo Discovery

- **Structure references:** DSMEI-S-001, DSMEI-S-005, DSMEI-S-008.
- **Applicability and input:** Seed, candidate perspectives, budget.
- **Candidate procedure and output:** Localize candidate groups, call selectively, group echoes and stop at budget.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Measure recall and total work against indexed search; silence is not negative.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-003 — Versioned IHP Exchange

- **Structure references:** DSMEI-S-002, DSMEI-S-013.
- **Applicability and input:** Authorized capability projection and known version.
- **Candidate procedure and output:** Exchange full profile or delta; validate scope and freshness.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Reject unauthorized fields and incompatible versions.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-004 — Caller-Side Perspective Selection

- **Structure references:** DSMEI-S-003, DSMEI-S-008.
- **Applicability and input:** Task semantics and target profile.
- **Candidate procedure and output:** Filter target perspectives by applicability; rank remaining candidates.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test semantic ambiguity and held-out task families.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-005 — Explicit Differential Dispatch

- **Structure references:** DSMEI-S-003, DSMEI-S-008.
- **Applicability and input:** Qualified features and differential partitions.
- **Candidate procedure and output:** Traverse qualified partitions; include boundary candidates where required.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare exhaustive and indexed search; measure false exclusions.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-006 — Directional Driver Translation

- **Structure references:** DSMEI-S-003, DSMEI-S-004.
- **Applicability and input:** Source driver and mapping contract.
- **Candidate procedure and output:** Translate semantics, units and constraints; retain uncertainty and provenance.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Distinguish device mass from travel mass; reject unsupported equivalence.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-007 — Learned Translation Proposal

- **Structure references:** DSMEI-S-003, DSMEI-S-011.
- **Applicability and input:** Training-authorized histories and new task.
- **Candidate procedure and output:** Propose mappings using ANN or Transformer; submit to independent qualification.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Use grouped held-out tasks; compare explicit dispatch; no automatic activation.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-008 — Generalized Driver Construction

- **Structure references:** DSMEI-S-004.
- **Applicability and input:** Seed, target perspective, contract.
- **Candidate procedure and output:** Construct typed language, CCC, SQL, residual or method-reference driver.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Validate schema, scope and semantic preservation.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-009 — Adaptive Calling Dispatch

- **Structure references:** DSMEI-S-005, DSMEI-S-010.
- **Applicability and input:** Candidate drivers, cost, uncertainty, authority.
- **Candidate procedure and output:** Choose qualified direct call or bounded discovery; preserve stop reason.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare fixed policy with equal budgets and evidence requirements.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-010 — Per-Node Echo Qualification

- **Structure references:** DSMEI-S-006.
- **Applicability and input:** Correlated call, local evidence and contract.
- **Candidate procedure and output:** Admit, interpret, execute locally and qualify response; encode status.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test missing, denied, stale, conflicting and negative evidence separately.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-011 — Provenance-Aware Echo Grouping

- **Structure references:** DSMEI-S-007.
- **Applicability and input:** Admitted echoes and evidence roots.
- **Candidate procedure and output:** Group by subject and perspective; deduplicate roots; preserve conflicts.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Reject foreign correlation and conflicting same-version records.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-012 — Three-Valued Decision Integration

- **Structure references:** DSMEI-S-007, DSMEI-S-009.
- **Applicability and input:** PASS, FAIL, UNKNOWN leaves.
- **Candidate procedure and output:** Apply declared conjunction or other qualified rule; distinguish skipped and blocked.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Exhaust truth table; test decisive failure and unknown preservation.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-013 — Uncertainty-Aware Scoring

- **Structure references:** DSMEI-S-009.
- **Applicability and input:** Comparable scores, weights and uncertainty model.
- **Candidate procedure and output:** Apply hard gates before soft ranking; propagate uncertainty under stated assumptions.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Check calibration, sensitivity and correlated evidence; compare flat scoring.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-014 — Two-Ways CCC Evidence Differentiation

- **Structure references:** DSMEI-S-007, DSMEI-S-009.
- **Applicability and input:** Comparable evidence sets and qualified CCC perspective.
- **Candidate procedure and output:** Identify common and directional residual components; preserve provenance.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Check set reconstruction; commonality does not establish covariance.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-015 — Residual-Driven Adaptive Recall

- **Structure references:** DSMEI-S-010, DSMEI-S-017.
- **Applicability and input:** Residual and versioned dependency information.
- **Candidate procedure and output:** Recall affected leaves only when decision contract permits; integrate fresh echoes.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare full recomputation and incremental cache; check unaffected results.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-016 — Explicit-to-Implicit Distillation

- **Structure references:** DSMEI-S-011, DSMEI-S-020.
- **Applicability and input:** Authorized qualified examples and model.
- **Candidate procedure and output:** Train candidate model on outcome-linked experience.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare held-out generalization and training cost; prevent leakage.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-017 — Implicit-to-Explicit Extraction

- **Structure references:** DSMEI-S-011, DSMEI-S-020.
- **Applicability and input:** Model behavior and discriminating probes.
- **Candidate procedure and output:** Extract candidate rules or methods; record scope and source lineage.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Validate against independent oracle; behavioral agreement is not proof.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-018 — Explicit Qualification of Model Proposals

- **Structure references:** DSMEI-S-011, DSMEI-S-021.
- **Applicability and input:** Model proposal and independent contract.
- **Candidate procedure and output:** Apply semantic, authority, regression and evidence gates.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Reject wrong or stale proposals; compare independent verifier.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-019 — Implicit-Guided Explicit Growth

- **Structure references:** DSMEI-S-011, DSMEI-S-018.
- **Applicability and input:** Residuals and learned proposal generator.
- **Candidate procedure and output:** Propose branch, feature or structure changes; isolate and qualify.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare manual and rule-based proposals under equal budgets.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-020 — Dynamic Calling Path Discovery

- **Structure references:** DSMEI-S-012, DSMEI-S-005.
- **Applicability and input:** Task graph, partner profiles and budget.
- **Candidate procedure and output:** Discover qualified node and edge sequences; check composite obligations.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare typed workflow; node qualification does not imply path qualification.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-021 — Protocol Semantic Growth

- **Structure references:** DSMEI-S-013, DSMEI-S-003.
- **Applicability and input:** Ambiguous symbols and interaction residuals.
- **Candidate procedure and output:** Generate candidate meanings and discriminating probes; retain authorized mappings.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Preserve ambiguity when probes cannot distinguish candidates.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-022 — Bidirectional Mutual Matching

- **Structure references:** DSMEI-S-014.
- **Applicability and input:** Two independent requirement and capability projections.
- **Candidate procedure and output:** Evaluate both directions and group pairwise results.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test asymmetric constraints; mutual pass does not imply consent.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-023 — Global Resource Allocation

- **Structure references:** DSMEI-S-015, DSMEI-S-016.
- **Applicability and input:** Qualified edges, capacities and objective.
- **Candidate procedure and output:** Solve constrained allocation; separate feasibility from ranking and commitment.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare constraint solver; test shared capacity and revoked consent.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-024 — Recursive Composite Calling

- **Structure references:** DSMEI-S-016, DSMEI-S-012.
- **Applicability and input:** Composite IHP, member contracts and budget.
- **Candidate procedure and output:** Expand qualified paths with canonical identities, cycle guards and bounded delegation.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test shared resource identity, depth limits and nontransitive authority.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-025 — Dependency Delta Localization

- **Structure references:** DSMEI-S-017.
- **Applicability and input:** Changed asset version and typed dependency graph.
- **Candidate procedure and output:** Traverse relevant reverse dependencies; mark impact candidates.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare full scan; distinguish lineage from dependency and evidence from semantic delta.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-026 — Intelligence Responsibility Discovery

- **Structure references:** DSMEI-S-018.
- **Applicability and input:** Repeated residuals, cost and ownership records.
- **Candidate procedure and output:** Identify unowned or duplicated responsibility; propose repair, reuse or extraction.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare manual refactoring; verify ownership and lifecycle cost.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-027 — Legacy Algorithm Refactoring

- **Structure references:** DSMEI-S-019.
- **Applicability and input:** Existing algorithm, regression oracle and target contract.
- **Candidate procedure and output:** Wrap or extract minimal necessary responsibility; preserve qualified behavior.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare original algorithm; test external effects and rollback limits.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-028 — Cross-System Method Generation

- **Structure references:** DSMEI-S-020, DSMEI-S-018.
- **Applicability and input:** Task residuals and authorized experience.
- **Candidate procedure and output:** Generate candidate cooperation method with applicability and dependency declarations.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare templates and learned proposals; separate generator and verifier.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-029 — Isolated Method Execution

- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Applicability and input:** Candidate method, fixtures and execution grant.
- **Candidate procedure and output:** Run bounded isolated trial; capture failures, outputs and costs.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Check isolation, reproducibility and no unauthorized external effects.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-030 — Independent Method Verification

- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Applicability and input:** Candidate outputs, frozen contract and independent evidence.
- **Candidate procedure and output:** Evaluate hard gates and held-out tests; return PASS, FAIL or INCONCLUSIVE.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test leakage, role collision and conflicting evidence.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-031 — Conditional Mother–Child Inheritance

- **Structure references:** DSMEI-S-020, DSMEI-S-017.
- **Applicability and input:** Mother asset, child scope and changed dependencies.
- **Candidate procedure and output:** Inherit qualified components conditionally; requalify changed obligations.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test scope changes and selective invalidation; lineage is not dependency.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-032 — Authorized Method Retention

- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Applicability and input:** Scoped qualification, retention grant and cost model.
- **Candidate procedure and output:** Register versioned candidate or qualified asset; activate only after all gates.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Reject denied retention, stale evidence and insufficient benefit where required.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-033 — MTE Intervention Selection

- **Structure references:** DSMEI-S-018, DSMEI-S-021.
- **Applicability and input:** Residual, qualified interventions, improvement threshold.
- **Candidate procedure and output:** Choose smallest justified intervention meeting threshold; otherwise defer.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare benefit maximization and no change; test repair, reuse, simplification.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-034 — Suspension and Retirement

- **Structure references:** DSMEI-S-021, DSMEI-S-017.
- **Applicability and input:** Revocation, drift, dependency delta or retirement decision.
- **Candidate procedure and output:** Block affected execution; preserve audit and lineage; requalify or retire.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Test revocation and unaffected assets; rollback does not undo external effects.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

### DSMEI-M-035 — Registry Localization and Maintenance

- **Structure references:** DSMEI-S-021, DSMEI-S-008.
- **Applicability and input:** Versioned records, query and delta.
- **Candidate procedure and output:** Resolve stable IDs, filter scope and evidence; maintain indexes incrementally.
- **Dependency requirements:** Versioned semantics and contracts for the referenced responsibilities; bind concrete assets before execution.
- **Proposed qualification:** Compare service catalog and full scan; reject dangling references.
- **Evolution boundary:** Preserve the declared responsibility and output contract; requalify changes to applicability, semantics or executable dependencies.

## 5. Structure-to-method dispatch

The many-to-many mapping is a discovery index, not an execution plan. The Control Plane first filters by task scope, semantic compatibility, qualification freshness, authority and resource constraints. It then ranks eligible methods by expected quality, uncertainty and lifecycle cost. A high score cannot compensate for a failed mandatory gate. If no eligible method exists, bounded exploration may produce candidates, or the system must defer with a residual. Candidate exploration itself requires authorization.

## 6. MET and independent qualification

Method Evolution and Transfer (MET) separates generation, execution and verification. M-028 proposes; M-029 executes in isolation; M-030 verifies against a frozen contract. Distinct role identifiers alone do not establish evidence independence. Record training provenance, shared evidence roots and verifier independence. A successful trial is not a reusable qualification. PASS is scoped to an exact method version, contract, environment and evidence set. FAIL and INCONCLUSIVE must remain visible. Activation is a separate decision.

## 7. Lineage, inheritance and dependency

Mother–child lineage describes origin, not executable dependence. A child can reuse a qualified analysis component while replacing a public verifier with a restricted verifier. A public-verifier semantic delta then affects the mother, not necessarily the child; a shared-analysis delta may affect both. Inherited evidence must be assessed for applicability, freshness and permission. Weak evidence may guide candidate discovery but cannot bypass a hard gate. Transfer, retention, training, disclosure and execution grants are distinct.

The future IDG binds actual versioned assets and typed dependencies. Concept relationships, candidate structure mappings and lineage must not be automatically converted into executable edges. Evidence updates may require recomputation without semantic requalification; contract changes may require both.

## 8. Lifecycle and evolution

CANDIDATE → ISOLATED → QUALIFIED → ACTIVE is a conditional progression, not an automatic pipeline. REJECTED, SUSPENDED and RETIRED are additional states. Preserve immutable history and qualification scope. Revoke or suspend stale or unauthorized execution; requalification requires new evidence where relevant. Retiring a method does not delete its lineage. External effects require their own commitment and compensation contracts.

Minimal Threshold Evolution (MTE) is distinct from MET. A proposed MTE policy selects a sufficiently beneficial, qualified and authorized intervention with minimal justified disruption. Repair, reuse, reallocation, extraction, merge, simplification and retirement are all candidates. The policy is not a universal optimization theorem. A conventional algorithm should remain in place when adequate.

## 9. Computational economy and evaluation

For comparable task contracts, let d be repeated discovery and execution cost, h retained-method invocation, verification and execution cost, B build cost and M maintenance cost. Retention has modeled net benefit N(d-h)-B-M over N uses. Include communication, failure recovery and qualification costs consistently. Positive modeled benefit does not establish correctness or authority. Compare against indexed search, typed adapters, versioned caches, workflow engines, constraint solvers and ordinary component libraries rather than only naive exhaustive baselines.

Proposed metrics include qualified task coverage, false acceptance and rejection, unresolved residuals, discovery attempts, predicate evaluations, end-to-end latency, total lifecycle cost, invalidation precision and held-out transfer performance. Separate synthetic illustrations from measured experiments. Record failures and negative results.

## 10. Illustrative dispatch and inheritance check

The following reference example checks a small, manually specified eligibility policy. It is not a distributed execution engine or a learning experiment.

```python
from dataclasses import dataclass
@dataclass(frozen=True)
class Method:
    name: str
    scope: str
    deps: tuple
    qualified: bool = True
    authorized: bool = True

mother = Method('mother', 'public', (('analysis', 1), ('public_verify', 1)))
child = Method('child', 'restricted', (('analysis', 1), ('restricted_verify', 1)))
versions = dict(analysis=1, public_verify=1, restricted_verify=1)
def eligible(m, scope, versions):
    return (m.scope == scope and m.qualified and m.authorized
            and all(versions.get(k) == v for k, v in m.deps))
assert eligible(mother, 'public', versions)
assert eligible(child, 'restricted', versions)
assert not eligible(mother, 'restricted', versions)
versions['public_verify'] = 2
assert not eligible(mother, 'public', versions)
assert eligible(child, 'restricted', versions)
versions['analysis'] = 2
assert not eligible(child, 'restricted', versions)
from dataclasses import replace
versions['analysis'] = 1
assert not eligible(replace(child, authorized=False), 'restricted', versions)
assert not eligible(replace(child, qualified=False), 'restricted', versions)
print('Method eligibility: all 8 assertions passed')
```

This example checks direct version bindings, not transitive invalidation, actual authentication, independent verification or autonomous inheritance. Its scope and qualification flags are supplied fixtures. A versioned component catalog can implement the same checks.

## 11. Registry maintenance and research interfaces

R0 records are human-readable candidate contracts. R1 adds persistent versioned implementations and query interfaces. R2 binds actual IDG edges and incremental qualification maintenance. R3 exchanges authorized projections across independent systems. R4 investigates learned method generation and registry evolution under bounded governance.

DSMEI is the primary research home for qualified cross-system interaction. MET owns method-learning research; SISL owns secondary-structure responsibility separation; NCII owns conditional intelligence inheritance; FIU owns recursive flow encapsulation; EFI owns open-ended evolution; BUSI owns partner and collective organization learning. These are research interfaces, not verified interoperability claims. One Primary Research Home, Multiple Qualified Research Links.

The next registry, [PERSPECTIVE-REGISTRY.md](PERSPECTIVE-REGISTRY.md), will define candidate observation, comparison and localization perspectives. Subsequent IHP, driver, echo, dependency and evidence registries will refine the contracts. Machine-readable export should preserve these IDs, scope and conservative status defaults. No unverified experiment should be promoted to an operational qualification.
