# DSMEI Interaction Primitive Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 — proposed R0 research baseline  
**Status:** Candidate semantic contracts; not a deployed protocol or operational certification

## 1. Purpose and research responsibility

An interaction primitive is a typed semantic operation between intelligence responsibilities. It defines what an interaction is intended to accomplish, what must be admitted, and what response obligations follow. It is not a particular network packet, prompt template, algorithm, or service endpoint. A primitive may be implemented locally or across independently governed systems. A method implements a responsibility; a primitive expresses an interaction obligation; a protocol organizes admissible sequences of primitives.

The DSMEI research hypothesis is that structured interactions can become independently learnable and composable intelligence assets. Natural-language prompts remain useful calling drivers, but they do not by themselves specify authority, evidence provenance, semantic qualification or lifecycle obligations. The broader application is cooperation among Brain Units, agents, services, and human-supervised organizations. This is a proposed engineering interface, not evidence that autonomous societies have emerged.

## 2. Record model and identity

Each record has a stable local identifier `DSMEI-IP-xxx`, canonical operation name, version, responsibility, structure/method/perspective references, input and output obligations, admission requirements and proposed qualification tests. The ten records inherit version 0.1.0, evidence maturity PROPOSED, qualification NOT_ASSESSED and lifecycle CANDIDATE. These identifiers are local, not globally allocated UTNs. References describe candidate responsibility associations rather than actual executable dependencies.

A concrete invocation additionally binds caller and responder identity, operation version, call and parent correlation IDs, subject and task scope, perspective and driver versions, contract digest, authority reference, deadline, resource budget, idempotency key where needed, and evidence provenance. Exact wire encoding is deferred. Missing or incompatible fields must not be silently replaced by guessed semantics.

## 3. Candidate primitive records

### DSMEI-IP-001 — HANDSHAKE

- **Responsibility:** Discover an authorized capability projection.
- **Structure references:** DSMEI-S-002, DSMEI-S-013.
- **Method references:** DSMEI-M-003.
- **Perspective references:** DSMEI-P-009, DSMEI-P-012, DSMEI-P-014, DSMEI-P-028.
- **Input obligation:** Peer identity, requested scope, known profile version, nonce and budget.
- **Output obligation:** Versioned IHP or delta, disclosure scope, expiry and unresolved capabilities.
- **Admission and authority:** Authenticate peer and authorize disclosure; validate base version before applying a delta.
- **Proposed qualification:** Reject foreign identity, incompatible base version and unauthorized fields. A handshake does not grant execution.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-002 — CALL

- **Responsibility:** Request a bounded intelligence responsibility.
- **Structure references:** DSMEI-S-001, DSMEI-S-004, DSMEI-S-005.
- **Method references:** DSMEI-M-001, DSMEI-M-002, DSMEI-M-008, DSMEI-M-009.
- **Perspective references:** DSMEI-P-007, DSMEI-P-008, DSMEI-P-010, DSMEI-P-025, DSMEI-P-028.
- **Input obligation:** Seed, qualified mapping or explicitly exploratory driver, target, expected echo contract and budget.
- **Output obligation:** Admission receipt or correlated response; accepted scope and remaining budget.
- **Admission and authority:** Check execution authority, applicability and freshness. Exploratory calls cannot commit external effects.
- **Proposed qualification:** Reject stale mapping, replayed effectful request and out-of-scope execution; compare direct and bounded discovery.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-003 — ECHO

- **Responsibility:** Return locally qualified evidence or a typed inability to respond.
- **Structure references:** DSMEI-S-006.
- **Method references:** DSMEI-M-010.
- **Perspective references:** DSMEI-P-011, DSMEI-P-013, DSMEI-P-014, DSMEI-P-015.
- **Input obligation:** Accepted call, local evidence, method version and response qualification.
- **Output obligation:** Subject-bound evidence, provenance, status, uncertainty, residual and correlation.
- **Admission and authority:** Authorize disclosure independently of execution; preserve semantic units and scope.
- **Proposed qualification:** Reject wrong subject, correlation, unit or version; silence is not NEGATIVE.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-004 — GROUP

- **Responsibility:** Integrate admitted echoes into a task-level result.
- **Structure references:** DSMEI-S-007, DSMEI-S-009.
- **Method references:** DSMEI-M-011, DSMEI-M-012, DSMEI-M-013, DSMEI-M-014.
- **Perspective references:** DSMEI-P-013, DSMEI-P-015, DSMEI-P-016, DSMEI-P-018.
- **Input obligation:** Correlated echoes, grouping policy, hard gates and scoring contract.
- **Output obligation:** Decision, evidence groups, unresolved conflicts, residuals and provenance.
- **Admission and authority:** Deduplicate roots; preserve conflicts; do not let soft scores compensate for failed hard gates.
- **Proposed qualification:** Compare independent oracle; test duplicate roots and conflicting values; distinguish unknown from failure.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-005 — CLARIFY

- **Responsibility:** Resolve a semantic or contractual ambiguity.
- **Structure references:** DSMEI-S-003, DSMEI-S-013.
- **Method references:** DSMEI-M-004, DSMEI-M-006, DSMEI-M-021.
- **Perspective references:** DSMEI-P-012, DSMEI-P-018, DSMEI-P-030.
- **Input obligation:** Ambiguous term, competing interpretations, scope and discriminating probe budget.
- **Output obligation:** Qualified mapping candidate or unresolved ambiguity with evidence.
- **Admission and authority:** Caller owns task-level mapping; responder controls disclosure; neither assumes equivalence from a name.
- **Proposed qualification:** Test same-unit different-meaning cases; preserve ambiguity if probes cannot distinguish candidates.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-006 — RECALL

- **Responsibility:** Revisit a localized residual or changed evidence.
- **Structure references:** DSMEI-S-010, DSMEI-S-005.
- **Method references:** DSMEI-M-015, DSMEI-M-025.
- **Perspective references:** DSMEI-P-017, DSMEI-P-018, DSMEI-P-027.
- **Input obligation:** Parent call, residual or delta, affected scope, dependency versions and remaining budget.
- **Output obligation:** New correlated echo or deferred residual; explicit supersession relation.
- **Admission and authority:** Recheck authority and freshness; distinguish evidence update from semantic invalidation.
- **Proposed qualification:** Compare targeted recall with full recomputation; verify unaffected results and bounded termination.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-007 — DELEGATE

- **Responsibility:** Offer a bounded sub-responsibility to another system.
- **Structure references:** DSMEI-S-012, DSMEI-S-016, DSMEI-S-015.
- **Method references:** DSMEI-M-020, DSMEI-M-023, DSMEI-M-024.
- **Perspective references:** DSMEI-P-021, DSMEI-P-022, DSMEI-P-023, DSMEI-P-028.
- **Input obligation:** Parent task, subtask contract, resource allocation, delegation scope and ancestry.
- **Output obligation:** Acceptance or rejection, child correlation, obligations and resource commitment status.
- **Admission and authority:** Require explicit delegation and recipient consent; no transitive authority; prevent cycles and oversubscription.
- **Proposed qualification:** Reject scope escalation, cyclic ancestry and resource conflict; distinguish plan from reservation.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-008 — QUALIFY

- **Responsibility:** Assess a candidate against an independently specified contract.
- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Method references:** DSMEI-M-029, DSMEI-M-030.
- **Perspective references:** DSMEI-P-013, DSMEI-P-025, DSMEI-P-028.
- **Input obligation:** Candidate digest, test contract, evidence roots, scope and verifier identity.
- **Output obligation:** PASS, FAIL or INCONCLUSIVE with evidence, versions and limitations.
- **Admission and authority:** Separate generation, execution and verification responsibilities; assess evidence independence separately.
- **Proposed qualification:** Reject stale or insufficient evidence and role collision; test negative controls and held-out cases.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-009 — RETAIN

- **Responsibility:** Preserve an authorized qualified intelligence asset.
- **Structure references:** DSMEI-S-020, DSMEI-S-021.
- **Method references:** DSMEI-M-031, DSMEI-M-032, DSMEI-M-035.
- **Perspective references:** DSMEI-P-025, DSMEI-P-026, DSMEI-P-028, DSMEI-P-029.
- **Input obligation:** Asset version, qualification record, retention grant, dependency bindings and lifecycle cost estimate.
- **Output obligation:** Versioned retained record or rejection; ownership and expiry.
- **Admission and authority:** Retention, training, transfer and execution grants are separate; require positive justified benefit where policy requires it.
- **Proposed qualification:** Reject missing retention authority, stale qualification and unqualified candidate; preserve lineage separately.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

### DSMEI-IP-010 — REVOKE

- **Responsibility:** Withdraw an authority or suspend a specified asset and locate impact.
- **Structure references:** DSMEI-S-017, DSMEI-S-021.
- **Method references:** DSMEI-M-025, DSMEI-M-034.
- **Perspective references:** DSMEI-P-017, DSMEI-P-027, DSMEI-P-028.
- **Input obligation:** Authenticated revocation, target grant or asset, effective version and scope.
- **Output obligation:** Revocation receipt, affected dependency set and unresolved remediation obligations.
- **Admission and authority:** Only authorized issuer or governance role may revoke; propagate through actual dependencies, not lineage alone.
- **Proposed qualification:** Test idempotency, unrelated asset preservation and stale authorization rejection; external effects are not automatically undone.
- **Evolution boundary:** Preserve the semantic operation and its obligations; requalify changes to contract, scope, authority or executable dependencies.

## 4. Composition and protocol semantics

| Candidate sequence | Purpose | Required boundary |
|---|---|---|
| HANDSHAKE → CALL → ECHO → GROUP | Qualified direct interaction | Fresh profile and qualified mapping |
| HANDSHAKE → CLARIFY → QUALIFY → CALL | Resolve semantic mismatch | Independent mapping qualification |
| CALL → ECHO → GROUP → RECALL → ECHO → GROUP | Residual-driven discovery | Bounded work and explicit supersession |
| CALL → DELEGATE → CALL → ECHO → GROUP | Recursive composition | Child scope, consent, ancestry and resource limits |
| GROUP → QUALIFY → RETAIN | Learn from cooperation | Candidate qualification and separate retention authority |
| REVOKE → dependency localization → QUALIFY | Controlled evolution | Requalification is not automatic restoration of authority |

These sequences are illustrative, not mandatory linear workflows. A fresh qualified profile may be reused without repeating HANDSHAKE. GROUP can be local. QUALIFY may precede a call or follow an isolated experiment. Parallel echoes can arrive out of order. A composite may expose its own authorized IHP without revealing internal members. A qualified member or edge does not automatically qualify a composite.

A protocol must define permitted transitions, correlation and supersession, cancellation, duplicate handling, failure recovery and termination. It must distinguish a transport acknowledgement from semantic admission, and semantic admission from completed execution. Retries of effectful operations require a durable idempotency/commit contract; a timeout alone cannot establish whether an external effect occurred. No primitive authorizes bypassing a local system's policy.

## 5. Response semantics

The echo vocabulary is POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. These are scoped response meanings, not transport codes or calibrated probabilities. POSITIVE means the declared response contract is satisfied within its scope; NEGATIVE requires qualified negative evidence. PARTIAL carries usable but incomplete evidence. UNKNOWN means the requested fact remains unresolved. NOT_UNDERSTOOD signals semantic mismatch; NOT_AUTHORIZED signals a policy boundary; DEFERRED signals postponed work. Silence and timeout are transport observations, not negative evidence.

Qualification outcomes PASS, FAIL and INCONCLUSIVE belong to a different contract from echo statuses. Operational lifecycle CANDIDATE, ISOLATED, QUALIFIED, ACTIVE, SUSPENDED, RETIRED and REJECTED is a third independent dimension. A successful call does not qualify its method for general reuse. A positive echo cannot authorize retention. An admitted request may still produce UNKNOWN. Grouping must retain denial, conflict and missingness as distinct diagnostics even when a separate qualified hard failure decides the task.

## 6. Distributed responsibility and learning

The responder publishes authorized qualified capabilities; the caller learns how to use them; both verify the interaction. Caller-side perspective mapping is a responsibility boundary, not a requirement that every translation computation physically execute on the caller. The responder may offer translation assistance without acquiring the caller's task-level decision authority.

Three logical growth sites are distinguished: caller-local mapping and dispatch intelligence, responder-local execution and echo intelligence, and authorized shared cooperation intelligence. Shared does not imply centralized storage or unrestricted access. Interaction traces may provide method-generation seeds only within permitted training and retention scopes. MET (Method Evolution and Transfer) separates generation, execution and verification. NCII supports conditional inheritance; lineage is not executable dependency. MTE (Minimal Threshold Evolution) can guide bounded repair, reuse, extraction, simplification or retirement without prescribing a unique optimization objective.

## 7. Reference laboratory: admission and residual semantics

The following executable Python illustration uses synthetic local records. It demonstrates independent admission and retention gates, correlation, duplicate-root grouping, unknown preservation, and scoped delegation. It is not a network protocol, security implementation or autonomous learning system.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Echo:
    call: str
    subject: str
    root: str
    value: str
    version: int = 1
    authorized: bool = True

def admit(grants, operation, fresh=True):
    return fresh and operation in grants

def group(echoes, call, subject, version):
    roots = {}
    for e in echoes:
        if (e.call, e.subject, e.version) != (call, subject, version):
            continue
        if not e.authorized:
            continue
        roots.setdefault(e.root, set()).add(e.value)
    values = set().union(*roots.values()) if roots else set()
    if len(values) > 1:
        return 'CONFLICT', len(roots)
    return (next(iter(values)) if values else 'UNKNOWN'), len(roots)

def delegate(parent_scope, child_scope, ancestry, target, consent):
    return consent and child_scope <= parent_scope and target not in ancestry

def retain(grants, qualified, fresh):
    return qualified and admit(grants, 'RETAIN', fresh)

assert admit({'CALL'}, 'CALL')
assert not admit({'CALL'}, 'RETAIN')
assert not admit({'CALL'}, 'CALL', False)
e = Echo('c1', 'P1', 'test1', 'POSITIVE')
assert group([e,e], 'c1','P1',1) == ('POSITIVE',1)
assert group([], 'c1','P1',1) == ('UNKNOWN',0)
assert group([e], 'c2','P1',1) == ('UNKNOWN',0)
assert group([e], 'c1','P2',1) == ('UNKNOWN',0)
assert group([e], 'c1','P1',2) == ('UNKNOWN',0)
assert group([Echo('c1','P1','test2','NEGATIVE',authorized=False)], 'c1','P1',1) == ('UNKNOWN',0)
assert group([e,Echo('c1','P1','test2','NEGATIVE')], 'c1','P1',1) == ('CONFLICT',2)
assert delegate({'read','analyze'},{'read'},['A'],'B',True)
assert not delegate({'read'},{'write'},['A'],'B',True)
assert not delegate({'read'},{'read'},['A'],'A',True)
assert not delegate({'read'},{'read'},['A'],'B',False)
assert not retain({'CALL'},True,True)
assert not retain({'RETAIN'},False,True)
assert retain({'RETAIN'},True,True)
assert not retain({'RETAIN'},True,False)
print('EXT registry primitive lab: 18 assertions passed')
```

The grouping function is deliberately limited to one subject, one call, one version and one binary evidence proposition. CONFLICT is a local integration diagnostic, not an additional echo status. It does not estimate evidence independence, score multiple predicates or implement full echo admission. The grants are trusted in-memory fixtures, not authenticated credentials. Revocation, durable replay protection, atomic resource reservation, actual IHP exchange and independent verification remain proposed tests.

## 8. Research hypotheses and strong baselines

| Hypothesis | Strong baseline | Falsification criterion |
|---|---|---|
| Typed primitives reduce semantic interaction errors | Typed RPC with schema validation | No reduction in held-out semantic errors at equal coverage |
| Qualified reuse reduces repeated discovery work | Versioned service catalog and cache | No positive lifecycle benefit including maintenance |
| Residual recall improves computation economy | Incremental query engine | No reduction in total work at equivalent decisions and evidence obligations |
| Explicit authority separation reduces unsafe reuse | Capability-based authorization | No improvement in unauthorized operation rejection under matched policy |
| Learnable composition improves cooperation coverage | Typed workflow planner | No improvement in qualified unseen-task coverage under equal budget |

Compare communication bytes, predicate evaluations, end-to-end latency, qualification cost, false exclusions, unresolved residuals, policy violations and recovery cost. Use independent task-family splits and retain failed attempts. Do not infer superiority from the synthetic laboratory. For N repeated interactions, reuse is economically favorable only if N(d-h) exceeds build and maintenance costs, where d and h include equivalent execution and verification obligations.

## 9. Evolution and interoperability roadmap

R0: publish stable candidate records and check references. R1: implement two independent read-only processes with versioned envelopes, correlation and explicit admission. R2: add persistent profile and method registries, dependency localization, durable idempotency and revocation tests. R3: introduce independently qualified learned translation and recursive delegation with global resource constraints. R4: investigate interaction-driven language growth, cooperation method learning and conditional inheritance across organizations.

Stable primitive identity does not require frozen implementation. Add a version when semantic obligations change; allocate a new identifier for a genuinely distinct operation. Preserve old versions and migration evidence. Never infer permission from compatibility or lineage. The protocol itself can become a learning object, but learned transitions must be independently qualified before activation.

## 10. Registry interfaces and open residuals

Related registries: [Concept](CONCEPT-REGISTRY.md), [Structure](INTELLIGENCE-STRUCTURE-REGISTRY.md), [Method](METHOD-REGISTRY.md), [Perspective](PERSPECTIVE-REGISTRY.md). Planned companion records: IHP-REGISTRY.md, CALLING-DRIVER-REGISTRY.md, ECHO-CONTRACT-REGISTRY.md, INTELLIGENCE-DEPENDENCY-GRAPH-REGISTRY.md and QUALIFICATION-AND-EVIDENCE-REGISTRY.md. Machine-readable projection is deferred to DSMEI-REGISTRY.json.

Open residuals include minimal bootstrap semantics, cross-system identity trust, incompatible protocol versions, privacy-preserving evidence, multi-party commitments, revocation propagation under partitions, and learning new primitives without semantic drift. DSMEI owns qualified interaction contracts; BUSI is the related research home for growing partner intelligence and collective organization. SISL, MET, NCII, FIU and EFI provide complementary research responsibilities, not automatically qualified dependencies.

**Research principle:** Discover through bounded interaction; compose through qualified contracts; retain with authority; evolve without confusing successful execution with reusable intelligence.
