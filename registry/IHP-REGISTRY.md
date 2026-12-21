# DSMEI Intelligence Handshaking Profile Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate profile contracts; not a deployed discovery protocol

## 1. Purpose and research responsibility

An Intelligence Handshaking Profile (IHP) is a versioned, authorized projection of an independent system's interaction-ready intelligence. It describes what responsibilities a peer may request, under which perspectives and contracts, with which evidence and resource limitations. It is not a copy of the peer's private intelligence structure, a universal ontology, or an authorization token.

The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction. Publication itself requires disclosure authority. A claim of qualification in a profile is not necessarily independently verified by the caller. The caller owns task-level perspective selection and mapping qualification, although translation computation may be delegated. The responder owns local admission, execution and response qualification. Neither side can grant rights belonging to the other.

This division supports direct calling when qualified and bounded Mountain-Echo discovery when uncertain. Handshaking should reduce unnecessary blind calling, not eliminate exploration or force disclosure of private differential trees. A system may participate with a read-only profile and no learning capability.

## 2. Identity and registry model

The following twelve `DSMEI-IHP-xxx` identifiers designate candidate profile component contracts, not actual peers or deployed profile instances. Each inherits version 0.1.0, evidence maturity `PROPOSED`, qualification `NOT_ASSESSED`, and lifecycle `CANDIDATE`. The numbering is local to DSMEI; no global UTN allocation is claimed.

A profile instance binds publisher identity, profile identity, revision, schema version, audience, issue and expiry times, component versions, content digest and disclosure policy. Authentication and integrity verification are separate from semantic qualification. A digest alone does not establish identity or truth. A profile can contain qualified capability records while the profile transport or a caller's mapping remains unqualified.

Related registry interfaces: DSMEI-S-002 (handshaking), DSMEI-S-003 (CPTU), DSMEI-S-013 (protocol), DSMEI-M-003 (profile exchange), DSMEI-M-004 (perspective selection), DSMEI-IP-001 (HANDSHAKE), DSMEI-IP-005 (CLARIFY). These references are responsibility associations, not deployed dependency edges.

## 3. Candidate profile component records

### DSMEI-IHP-001 — System Identity and Namespace

- **Responsibility:** Identify the publisher and the scope of its local names.
- **Projection:** System ID, namespace, profile ID, issuer, identity verification reference, supported schema versions.
- **Boundary:** Names and UTN candidates do not prove semantic equivalence or legal identity.
- **Qualification:** Reject foreign issuer, namespace collision and unsupported schema; verify identity through a separately trusted mechanism.
- **References:** DSMEI-S-002; DSMEI-P-001; DSMEI-IP-001.

### DSMEI-IHP-002 — Intelligence Responsibility Projection

- **Responsibility:** Describe responsibilities the system offers to external callers.
- **Projection:** Responsibility ID, subject domain, applicability, exclusions, input/output obligations, read-only or effectful classification.
- **Boundary:** Advertised responsibility is not a promise of current capacity or successful execution.
- **Qualification:** Test positive, negative and out-of-domain cases against the stated contract.
- **References:** DSMEI-S-002; DSMEI-P-022; DSMEI-M-003.

### DSMEI-IHP-003 — Capability and Method Projection

- **Responsibility:** Expose authorized callable capability references and method compatibility.
- **Projection:** Capability ID, responsibility reference, method/version where disclosable, supported operation, applicability and qualification reference.
- **Boundary:** Internal implementation, weights and private data need not be exposed. A method reference is not a transferable executable asset.
- **Qualification:** Check capability claims against representative executions and explicit limitations.
- **References:** DSMEI-S-002; DSMEI-P-009; DSMEI-P-025.

### DSMEI-IHP-004 — Perspective and Semantic Projection

- **Responsibility:** Publish interaction-relevant semantic views for caller-side localization.
- **Projection:** Perspective ID/version, subject binding, field meaning, unit, measurement procedure, missing-value semantics, comparison operators and scope.
- **Boundary:** Equal names or units do not imply equivalent perspectives. A directional mapping requires its own qualification.
- **Qualification:** Use discriminating examples, boundary cases and missing evidence; reject unit-only equivalence when meaning differs.
- **References:** DSMEI-S-003; DSMEI-P-012; DSMEI-M-004; DSMEI-M-006.

### DSMEI-IHP-005 — Calling Driver Compatibility

- **Responsibility:** Describe admissible calling representations and their constraints.
- **Projection:** Driver family, schema/version, required fields, supported operators, size limits, exploratory mode and effect classification.
- **Boundary:** Syntactic acceptance is not semantic understanding or execution authority.
- **Qualification:** Reject incompatible driver versions and ambiguous scope; test equivalent qualified drivers where applicable.
- **References:** DSMEI-S-004; DSMEI-P-010; DSMEI-M-008; DSMEI-IP-002.

### DSMEI-IHP-006 — Echo Contract Projection

- **Responsibility:** Describe the evidence and status obligations of a response.
- **Projection:** Echo contract ID/version, subject and correlation binding, status vocabulary, evidence roots, units, freshness, uncertainty and disclosure limits.
- **Boundary:** POSITIVE is scoped to a contract; silence is not NEGATIVE; an echo score is not a truth probability.
- **Qualification:** Reject foreign correlation, stale evidence and incompatible units; preserve UNKNOWN and conflict.
- **References:** DSMEI-S-006; DSMEI-P-011; DSMEI-M-010; DSMEI-IP-003.

### DSMEI-IHP-007 — Qualification and Evidence Projection

- **Responsibility:** Expose permitted evidence about capability qualification.
- **Projection:** Claim ID, qualification scope, outcome, verifier reference, evidence digest, tested versions, expiry and known residuals.
- **Boundary:** Self-reported qualification and independently assessed evidence are distinct; multiple reports may share one evidence root.
- **Qualification:** Check scope, provenance, freshness and verifier trust; preserve inconclusive outcomes.
- **References:** DSMEI-P-013; DSMEI-P-014; DSMEI-M-030; DSMEI-IP-008.

### DSMEI-IHP-008 — Resource and Availability Projection

- **Responsibility:** Describe bounded resource expectations and admission constraints.
- **Projection:** Cost model, quota, concurrency limit, deadline policy, capacity observation time and reservation requirements.
- **Boundary:** Advertised capacity is not a reservation; pairwise feasibility is not global allocation feasibility.
- **Qualification:** Test capacity changes, stale observations, concurrent contention and budget rejection.
- **References:** DSMEI-S-015; DSMEI-P-021; DSMEI-P-029; DSMEI-M-023.

### DSMEI-IHP-009 — Authority and Disclosure Projection

- **Responsibility:** Describe permitted operations and how authorization is checked.
- **Projection:** Audience, scope, policy reference, expiry, delegation limits, revocation reference and separate execution/disclosure/retention/training/transfer permissions.
- **Boundary:** A published policy is not a grant; permission to call does not imply permission to retain or delegate.
- **Qualification:** Test denied, expired, revoked and out-of-scope requests; enforce local policy at execution time.
- **References:** DSMEI-P-028; DSMEI-IP-007; DSMEI-IP-009; DSMEI-IP-010.

### DSMEI-IHP-010 — Version, Delta and Freshness

- **Responsibility:** Maintain a consistent authorized projection over time.
- **Projection:** Base and target revision, changed component IDs, change type, tombstones, expiry and integrity reference.
- **Boundary:** A profile revision is not necessarily a semantic change. Evidence, capacity, semantics and authority deltas have different consequences.
- **Qualification:** Reject wrong base, replay and unauthorized field changes; apply updates atomically or request a full authorized snapshot.
- **References:** DSMEI-S-017; DSMEI-P-017; DSMEI-P-027; DSMEI-M-025.

### DSMEI-IHP-011 — Caller-Side Partner Intelligence Interface

- **Responsibility:** Connect published capability descriptions to caller-owned learned mappings and cooperation experience.
- **Projection:** Profile reference, directional mapping reference, task scope, observed outcomes, residuals and qualification dependencies.
- **Boundary:** This is a caller-local companion record, not a mandatory field disclosed by the responder. Observed reliability is not a permanent peer attribute.
- **Qualification:** Compare mappings against discriminating held-out tasks; invalidate only affected dependencies; enforce retention authority.
- **References:** DSMEI-S-003; DSMEI-P-012; DSMEI-M-004; DSMEI-M-015.

### DSMEI-IHP-012 — Recursive Composite IHP

- **Responsibility:** Describe a composite system's externally callable responsibilities without requiring disclosure of its internal topology.
- **Projection:** Composite identity, joint contract, external capability projection, delegated authority bounds, resource envelope and qualification reference.
- **Boundary:** Member qualification does not imply edge or composite qualification. Delegation is not automatically transitive; shared resources must not be double counted.
- **Qualification:** Test joint obligations, member replacement, shared capacity, revocation, bounded recursion and failure propagation.
- **References:** DSMEI-S-016; DSMEI-P-024; DSMEI-M-024; DSMEI-IP-007.

## 4. Profile instance and exchange contract

Illustrative logical JSON, not a frozen wire schema or actual service advertisement:

```json
{
  "profile_id": "demo:B:procurement",
  "publisher": "demo:B",
  "audience": "demo:A",
  "revision": 1,
  "schema_version": "0.1.0",
  "capabilities": [{
    "id": "mass-components",
    "responsibility": "report measured device and charger mass",
    "perspective": "mass-components-v1",
    "unit": "g",
    "missing": "UNKNOWN",
    "driver_family": "typed-field-request",
    "echo_contract": "mass-echo-v1",
    "qualification": "NOT_ASSESSED",
    "effect": "READ_ONLY"
  }],
  "policy_ref": "demo:policy:read",
  "status": "CANDIDATE"
}
```

Production exchange requires authenticated issuer, freshness, integrity, audience validation, explicit disclosure authorization and a supported schema. The example omits transport-specific signatures and timestamps deliberately. It cannot be admitted as a production profile.

A HANDSHAKE request may supply the caller's known revision and requested responsibility scope. The responder returns a permitted snapshot, a compatible delta, or a typed refusal. The caller validates and stores only authorized fields, localizes candidate capabilities, constructs a directional mapping, and qualifies it before direct calling. If no mapping is qualified, bounded CLARIFY or exploratory CALL may be appropriate. The responder independently admits every CALL.

## 5. CPTU and growing partner intelligence

For a caller task perspective p and a responder profile H, CPTU proposes candidate tuples (target perspective, translated driver, scope, uncertainty, qualification reference). Selection, translation and localization-method generation are distinct learning responsibilities. The caller owns the task-level choice; the responder may supply an adapter or execute delegated translation under a bounded contract.

A profile is not a mapping. For example, device mass and travel mass both use grams, but the latter includes the charger in the stated procurement contract. If charger mass is unavailable, the mapping cannot silently substitute zero. A known device mass above the travel limit may establish failure if nonnegative charger mass is guaranteed; otherwise missing evidence remains unresolved. Such inference requires a qualified semantic constraint.

The caller's partner intelligence combines authorized profile descriptions with qualified interaction experience. It may learn which capability is useful, which driver is economical and which residual deserves clarification. This record must preserve task scope, provenance and version dependencies. It must not turn an isolated success into a universal reputation score.

## 6. Delta classification and three-site growth

| Delta class | Example | Candidate response |
|---|---|---|
| Evidence | New measured mass | Refresh affected evidence and decisions |
| Semantic | Travel mass definition changes | Suspend dependent mapping pending requalification |
| Capability | Method removed | Re-localize affected calling paths |
| Resource | Capacity decreases | Recheck feasibility and reservations |
| Authority | Retention permission revoked | Block affected use and follow retention policy |
| Metadata | Display label corrected | Preserve qualified dependencies if semantics unchanged |

Responder-side growth updates the authorized projection. Caller-side growth updates mapping and partner experience. Cross-system growth retains shared contracts or cooperation methods only with appropriate authority. These are logical ownership sites, not mandatory physical deployments.

Actual IDG edges bind concrete assets, versions and dependency types. Concept associations and method lineage are not executable dependencies. A semantic delta should locate affected mappings and composites through the IDG; a resource delta should not automatically invalidate an unrelated semantic mapping. Revocation may require action beyond cache invalidation, including deletion or restricted retention according to the applicable policy. No automatic reversal of external effects is implied.

## 7. Recursive profile composition

A composite can publish an external IHP while retaining private member profiles. Its external responsibility must be independently qualified against joint obligations. The composite owns internal dispatch within delegated authority; the caller owns task-level selection of the composite. Recursive calls require correlation, depth and work budgets, cycle detection and canonical resource identities. A shared member appearing through two nested composites remains one resource for allocation purposes.

Composite profile changes may arise from internal member changes even when the external semantic contract remains stable. Whether requalification is necessary depends on actual dependencies and the qualification scope. A replacement member cannot inherit authority merely by inheriting a role name.

## 8. Executable reference illustration

The following standard-library Python example models versioned profile updates and caller-local mapping admission. It deliberately uses trusted in-memory records and simulated permission flags, not actual authentication or network communication.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Profile:
    issuer: str = 'B'
    audience: str = 'A'
    revision: int = 1
    mass_semantics: int = 1
    price_semantics: int = 1
    capacity: int = 4

@dataclass(frozen=True)
class Mapping:
    field: str
    semantic_version: int
    qualified: bool = True

def apply_delta(p, issuer, audience, base, target, changes, disclose):
    allowed = {'mass_semantics', 'price_semantics', 'capacity'}
    if (not disclose or issuer != p.issuer or audience != p.audience
            or base != p.revision or target != base + 1
            or not set(changes) <= allowed):
        raise ValueError('delta rejected')
    if any(type(v) is not int or v < 0 for v in changes.values()):
        raise ValueError('invalid value')
    for key in ('mass_semantics', 'price_semantics'):
        if key in changes and changes[key] <= getattr(p, key):
            raise ValueError('semantic version must advance')
    return replace(p, revision=target, **changes)

def admitted(p, m, execute, fresh):
    return (execute and fresh and m.qualified
            and m.field in ('mass_semantics', 'price_semantics')
            and getattr(p, m.field) == m.semantic_version)

def travel(device, charger):
    if device is None or charger is None:
        return 'UNKNOWN'
    return 'PASS' if device + charger <= 1400 else 'FAIL'

p = Profile()
mass = Mapping('mass_semantics', 1)
price = Mapping('price_semantics', 1)
assert admitted(p, mass, True, True)
assert not admitted(p, mass, False, True)
assert not admitted(p, mass, True, False)
assert not admitted(p, replace(mass, qualified=False), True, True)
assert travel(1300, 400) == 'FAIL'
assert travel(1400, 0) == 'PASS'
assert travel(1200, None) == 'UNKNOWN'
p2 = apply_delta(p, 'B', 'A', 1, 2, {'capacity': 2}, True)
assert admitted(p2, mass, True, True)
p3 = apply_delta(p2, 'B', 'A', 2, 3, {'mass_semantics': 2}, True)
assert not admitted(p3, mass, True, True)
assert admitted(p3, price, True, True)
# External qualification is simulated, not performed here.
assert admitted(p3, Mapping('mass_semantics', 2), True, True)
for args in [('B','A',1,2,{'capacity':1},True),
             ('X','A',3,4,{'capacity':1},True),
             ('B','X',3,4,{'capacity':1},True),
             ('B','A',3,4,{'capacity':1},False),
             ('B','A',3,4,{'issuer':'X'},True)]:
    try:
        apply_delta(p3, *args)
    except ValueError:
        pass
    else:
        raise AssertionError('invalid delta accepted')
assert p3.revision == 3 and p3.capacity == 2
print('IHP reference checks passed; mass stale, price unaffected')
```

The example tests direct semantic dependencies, not transitive IDG propagation. It assumes nonnegative integer mass measurements in its fixtures; input validation and unit conversion are outside the toy predicate. The simulated fresh flag does not implement expiry. Capacity is updated but no reservation is attempted. No cryptographic authentication, persistent replay protection, independent verifier, actual disclosure filter, or autonomous learning is implemented.

## 9. Research hypotheses and baselines

| Hypothesis | Strong baseline | Metric and falsification |
|---|---|---|
| H1: authorized IHP reduces blind discovery | Service catalog with typed API | End-to-end cost at equal recall; reject if no net benefit |
| H2: caller-side mapping improves semantic qualification | Handwritten schema adapter | Held-out semantic error rate; reject if errors do not decrease |
| H3: component deltas reduce revalidation | Versioned dependency cache | Revalidation cost at equal correctness; reject if stale acceptance rises |
| H4: partner experience improves dispatch | Tuned static routing | Qualified success per resource unit; reject if gains vanish on held-out tasks |
| H5: composite IHP supports reusable cooperation | Typed workflow service | Joint qualification and lifecycle cost; reject if resource or authority violations increase |

Measure profile construction, exchange, mapping qualification, execution, verification and maintenance. If repeated discovery costs d per task, qualified reuse costs h per task, and initial plus maintenance costs B and M, reuse is economical only when N(d-h) > B+M, subject to noncompensatory correctness and authority gates. No measured advantage is claimed.

## 10. Bottom-up validation and registry maintenance

R0 registers component contracts and examples. R1 implements two independent read-only peers with authenticated profile exchange, scope filtering and typed errors. R2 introduces persistent revisions, delta recovery, caller-local mapping records and actual IDG invalidation. R3 evaluates learned mapping proposals against held-out semantic classes and strong adapters. R4 introduces independently qualified composite profiles, concurrent resource admission and controlled cooperation-method retention.

Keep component IDs stable; version semantic changes and retire obsolete contracts without reassigning their IDs. Record evidence maturity separately from qualification and lifecycle. Cross-registry links must resolve to existing records and must not be mistaken for operational qualification. Before release, reconcile the proposed component names with SPEC-004, SPEC-005, the interaction primitive registry and the eventual machine-readable registry. No complete repository-wide semantic audit is asserted here.

DSMEI is the primary research home for qualified cross-system interaction. BUSI owns the broader study of growing partner intelligence and social organization; SISL owns secondary-structure responsibility separation; MET owns method generation, execution and verification. IHP supplies a shared research interface rather than duplicating those research programs.

**Publish only authorized intelligence; learn how to use it locally; qualify the interaction independently; evolve the projection and its dependencies incrementally.**
