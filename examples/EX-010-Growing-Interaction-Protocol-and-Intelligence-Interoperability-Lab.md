# EX-010 — Growing Interaction Protocol and Intelligence Interoperability Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Deterministic reference experiment; not a production protocol or evidence of autonomous protocol evolution.  
**Dependencies:** SPEC-004, SPEC-005, SPEC-012, SPEC-013, SPEC-014, SPEC-018; EX-008 and EX-009; DISC-008.

## 1. Research objective

An interaction protocol is not merely a transport convention. It may expose qualified intelligence responsibilities, semantic mappings, calling primitives, and reusable cooperation methods. This lab isolates how such contracts can be proposed, tested, retained, revised, and revoked while two systems preserve independent authority.

The central hypothesis is that qualified protocol growth can increase the range of reusable intelligence interactions without requiring identical internal representations. The experiment tests a finite mechanism, not the general hypothesis of open-ended evolution.

## 2. Six-layer architecture

| Layer | Responsibility | Example |
|---|---|---|
| L0 | Transport | Delivery of a serialized message |
| L1 | Envelope | Identity, correlation, version, scope |
| L2 | Interaction primitives | HANDSHAKE, CALL, ECHO, CLARIFY, QUALIFY, RETAIN, REVOKE |
| L3 | Semantics | Quantity, unit, measurement conditions |
| L4 | Cooperation methods | Qualified eligibility evaluation |
| L5 | Cross-layer governance | Authorization, budgets, qualification, lifecycle |

L5 constrains all other layers; it is not merely the final processing step. L0–L2 remain stable in this lab. L3–L4 evolve under explicit L5 gates. The implementation simulates message delivery and does not implement a network stack.

## 3. Independent systems and bootstrap contract

System A requests measured light-office runtime of at least nine hours. System B stores minutes and publishes an authorized Intelligence Handshaking Profile (IHP). A owns task-level perspective mapping; B owns local method execution and evidence qualification. Neither must disclose its private intelligence tree.

The bootstrap contract defines identity, request correlation, primitive names, version identifiers and a bounded clarification channel. This is not communication without prior conventions. Exploratory interaction may discover task semantics only within authorized capabilities.

## 4. Synthetic evidence and oracle

| Subject | Measured office minutes | Advertised minutes | Expected decision |
|---|---:|---:|---|
| P1 | 600 | 720 | PASS |
| P2 | 480 | 900 | FAIL |
| P3 | missing | 660 | UNKNOWN |
| H1 | 540 | 480 | PASS |
| H2 | 539 | 720 | FAIL |
| H3 | missing | 900 | UNKNOWN |

P1–P3 form the discovery set. H1–H3 are held out from candidate selection. The oracle labels are stipulated independently of the candidate implementation. They are synthetic, not externally measured evidence. The threshold is inclusive. Missing evidence must never be replaced by advertised runtime.

## 5. Three interoperability modes

- Direct: a current, qualified semantic and method contract already matches the caller's representation.
- Translated: a qualified caller-side mapping converts hours to minutes while preserving measurement conditions and the comparison operator.
- Exploratory: no qualified mapping exists. A may issue bounded CLARIFY requests and propose candidates, but may not treat their output as an operational decision before qualification.

DEFER or STOP when the budget, authorization, or evidence is insufficient. Transport compatibility does not imply semantic compatibility; semantic compatibility does not imply method qualification.

## 6. Protocol delta and compatibility

Start with protocol v1, which exposes advertised runtime only. Propose v2, adding measured office runtime and an eligibility method. An additive change can preserve old advertised-runtime requests but cannot retroactively qualify them for measured-runtime tasks.

Propose v3, changing the measured perspective to heavy-workload runtime. This is a breaking semantic change for the light-office task even if the wire format and units remain unchanged. Suspend the dependent mapping and cooperation method. Preserve unrelated qualified price contracts. Reject stale calls rather than silently interpreting them under the new definition.

A delta record should contain base version, target version, changed semantic and method identifiers, affected dependencies, compatibility classification, evidence references, authorization, and rollback conditions. A full production implementation would also authenticate these records.

## 7. Candidate generation and qualification

The caller generates two candidate mappings: advertised runtime and measured office runtime. Discovery tests reject the former. The latter proceeds to isolated holdout verification. Qualification requires all mandatory checks: semantic identity, unit conversion, boundary behavior, missing evidence handling, current version and authorization. A score cannot compensate for a failed mandatory gate.

The verifier is logically separated from candidate generation and execution. In this lab its labels are manually supplied; it is not an independent external service. Candidate execution is read-only and isolated from operational retention.

## 8. Lifecycle and rollback

CANDIDATE → ISOLATED → QUALIFIED → ACTIVE → SUSPENDED or RETIRED.

A failed candidate is rejected. Qualification alone does not authorize retention. Revocation disables reuse even when historical tests passed. Rollback to v2 requires B to explicitly re-expose the old semantics, fresh authorization and requalification; changing a version label alone is insufficient. Rollback does not undo external side effects. This lab has none.

## 9. Three-site intelligence growth

| Site | Retained asset | Authority |
|---|---|---|
| A | Qualified mapping, applicability, partner experience | A |
| B | Local method, evidence, capability profile | B |
| X | Shared versioned interaction contract and qualification reference | Both parties under explicit permission |

X is a logical shared responsibility, not a mandatory third server. Execution, disclosure, retention, training and transfer permissions are distinct. The lab models execution and retention gates; other permissions remain outside implementation scope.

## 10. Reproducible Python reference

Save the following block as `ex010.py` and run `python3 ex010.py` using Python 3.10 or later. No dependencies or external data are required.

```python
from dataclasses import dataclass
from fractions import Fraction

D = [(600,720), (480,900), (None,660)]
H = [(540,480), (539,720), (None,900)]
OD = ['PASS','FAIL','UNKNOWN']
OH = ['PASS','FAIL','UNKNOWN']

@dataclass(frozen=True)
class Profile:
    version: int
    measured_semantics: str
    allowed: bool = True

@dataclass(frozen=True)
class Contract:
    version: int
    field: int
    semantics: str
    qualified: bool

v1 = Profile(1, 'unavailable')
v2 = Profile(2, 'light-office')
v3 = Profile(3, 'heavy-workload')

def evaluate(row, field, hours=9):
    value = row[field]
    if value is None:
        return 'UNKNOWN'
    return 'PASS' if value >= Fraction(hours)*60 else 'FAIL'

def isolated_trial(field, rows):
    return [evaluate(row, field) for row in rows]

def discover(profile, budget):
    if not profile.allowed or profile.measured_semantics != 'light-office':
        return None, 0
    attempts = 0
    for field in (1, 0):
        if budget - attempts < len(D):
            return None, attempts
        results = isolated_trial(field, D)
        attempts += len(D)
        if results == OD and field == 0:
            return Contract(profile.version, field, 'light-office', False), attempts
    return None, attempts

def verify(candidate, profile):
    if (candidate is None or not profile.allowed or
        candidate.version != profile.version or candidate.field != 0 or
        candidate.semantics != profile.measured_semantics or
        candidate.semantics != 'light-office'):
        return None
    if isolated_trial(candidate.field, H) != OH:
        return None
    return Contract(candidate.version, candidate.field, candidate.semantics, True)

class Registry:
    def __init__(self):
        self.active = None
        self.price_contract = 'ACTIVE'
        self.history = []
    def retain(self, contract, profile, permission):
        if not permission or not contract or not contract.qualified:
            return False
        if (not profile.allowed or contract.version != profile.version or
            contract.semantics != profile.measured_semantics or
            contract.semantics != 'light-office' or contract.field != 0):
            return False
        self.active = contract
        return True
    def update(self, profile):
        if self.active and (self.active.version != profile.version or
                           self.active.semantics != profile.measured_semantics or
                           not profile.allowed):
            self.history.append(('SUSPENDED', self.active.version))
            self.active = None
    def revoke(self):
        if self.active:
            self.history.append(('REVOKED', self.active.version))
        self.active = None
    def call(self, profile, row, unit='hours', value=9):
        if not profile.allowed:
            return 'NOT_AUTHORIZED', None
        c = self.active
        if (not c or c.version != profile.version or
            c.semantics != profile.measured_semantics):
            return 'EXPLORATORY', None
        if unit == 'hours':
            return 'TRANSLATED', evaluate(row, c.field, value)
        if unit == 'minutes':
            return 'DIRECT', evaluate(row, c.field, Fraction(value,60))
        return 'NOT_UNDERSTOOD', None

r = Registry()
assert r.call(v1,D[0]) == ('EXPLORATORY',None)
assert discover(v1,6) == (None,0)
assert isolated_trial(1,D) != OD
assert discover(v2,3) == (None,3)
candidate, attempts = discover(v2,6)
assert attempts == 6 and not candidate.qualified
assert not r.retain(candidate,v2,True)
qualified = verify(candidate,v2)
assert qualified and qualified.qualified
assert not r.retain(qualified,v2,False)
assert r.retain(qualified,v2,True)
assert [r.call(v2,row)[1] for row in D] == OD
assert [r.call(v2,row)[1] for row in H] == OH
assert r.call(v2,H[0],'minutes',540) == ('DIRECT','PASS')
assert r.call(v2,H[1],'minutes',540) == ('DIRECT','FAIL')
assert r.call(v2,H[2]) == ('TRANSLATED','UNKNOWN')
assert r.call(v2,H[0],'days') == ('NOT_UNDERSTOOD',None)
assert r.call(Profile(2,'light-office',False),H[0]) == ('NOT_AUTHORIZED',None)
assert r.call(v3,H[0]) == ('EXPLORATORY',None)
r.update(v3)
assert r.active is None and r.price_contract == 'ACTIVE'
assert not r.retain(qualified,v3,True)
assert verify(candidate,v3) is None
# Simulated explicit restoration under a fresh version, not a stale replay.
v4 = Profile(4,'light-office')
c4,_ = discover(v4,6)
q4 = verify(c4,v4)
assert r.retain(q4,v4,True)
assert r.call(v4,H[0]) == ('TRANSLATED','PASS')
r.revoke()
assert r.call(v4,H[0]) == ('EXPLORATORY',None)
print('Discovery evaluations:', attempts)
print('Holdout evaluations for accepted candidate:', len(H))
print('Discovery and holdout decisions:', OD, OH)
print('Lifecycle history:', r.history)
print('EX-010: all assertions passed')
```

## 11. Experimental procedure

1. Establish the bootstrap contract and attempt a measured-runtime request under v1; observe unresolved interoperability.
2. Publish v2 and enumerate the two candidate mappings within a six-evaluation budget.
3. Reject the advertised mapping, isolate the measured mapping, and verify on H1–H3.
4. Deny retention once, then grant it; compare direct and translated calls.
5. Publish v3; check stale-call rejection and selective invalidation of the runtime contract.
6. Restore light-office semantics explicitly under v4 and repeat qualification.
7. Revoke the active contract and verify that subsequent operational reuse is blocked.

## 12. Expected results and interpretation

The discovery phase performs six predicate evaluations and the accepted candidate requires three holdout evaluations. Both qualified direct and translated calls preserve the inclusive threshold and UNKNOWN state. Semantic drift blocks reuse even with identical units. Unrelated price capability remains active in the simulated registry. Revocation blocks the current contract, but is not modeled as a durable deletion or a prohibition on future separately authorized qualification.

## 13. Computational economy

For N interactions requiring the same semantic discovery, let D be discovery cost, V independent qualification cost, H per-use validity checking, M cumulative maintenance, and E common execution cost. Compare equally qualified alternatives:

- Repeated discovery: N(D+V+E).
- Retained contract: D+V+N(H+E)+M.

Reuse is beneficial when `(N-1)(D+V) > NH+M`. The measured D=6 and V=3 count predicate evaluations only; H and M require separately measured or explicitly normalized costs. Do not add bytes, latency and evaluation counts without a justified cost conversion. A conventional versioned adapter registry with the same qualification policy is an essential baseline. This lab does not establish a unique DSMEI advantage.

## 14. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Missing semantic capability blocks direct execution | Code |
| AT02 | Wrong semantic candidate rejected | Code |
| AT03 | Discovery budget enforced | Code |
| AT04 | Candidate cannot be retained before qualification | Code |
| AT05 | Holdout decisions match oracle | Code |
| AT06 | Retention permission required | Code |
| AT07 | Translated threshold correct | Code |
| AT08 | Direct inclusive boundary correct | Code |
| AT09 | Missing evidence preserved | Code |
| AT10 | Unsupported unit rejected | Code |
| AT11 | Execution permission checked | Code |
| AT12 | Stale contract blocked | Code |
| AT13 | Unrelated capability preserved | Simulated state |
| AT14 | Fresh restoration requalified | Code |
| AT15 | Revocation blocks active reuse | Code |
| AT16 | Authenticated envelopes and replay protection | Future |
| AT17 | Distributed atomic upgrade and persistent revocation | Future |
| AT18 | Autonomous protocol candidate generation | Future |

## 15. Method learning and MTE

Separate protocol proposal, isolated execution and verification as in MET. Learn when to add a semantic distinction, when to reuse a mapping, when to introduce a cooperation primitive, and when to retire redundant contracts. Minimal Threshold Evolution (MTE) favors justified changes rather than unrestricted protocol proliferation. The candidate generator here is a finite hand-authored enumeration; it does not learn new protocol rules autonomously.

## 16. Open residuals and stronger baselines

Compare fixed schema negotiation, versioned API adapters, semantic registries and adaptive protocol discovery under matched task quality, permissions and workloads. Test ambiguous mappings, malicious profile claims, concurrent upgrades, partial deployment, replay, dependency graphs and recovery costs. Introduce multi-partner negotiation only after two-system correctness is established. Explore offline ANN/Transformer proposals with explicit qualification, keeping implicit predictions separate from verified contracts.

The simulated registry is trusted and in-memory. It does not authenticate contract objects, enforce a persistent revocation ledger, implement actual message envelopes, or independently verify evidence provenance. Production systems must not trust a caller-supplied qualification Boolean. Selective invalidation here covers only two explicitly separated responsibilities, not a general IDG algorithm.

## 17. Research relay

DSMEI owns qualified cross-system interaction; LMSI owns language-mediated structural intelligence; SISL owns reusable secondary structures; MET owns method learning; FIU owns qualified flow composition; BUSI owns growing cooperation and organization. Protocol intelligence is a candidate secondary structure whose independent reuse and economy remain to be tested.

Next proposed lab: `EX-011-Hybrid-Explicit-Implicit-Intelligence-and-Bidirectional-Distillation-Lab.md`. Study explicit mapping dispatch, offline learned candidate ranking, independent qualification and bidirectional transfer without treating shared training evidence as independent confirmation.

**Closing principle:** Grow interaction capabilities through qualified, authorized and economically justified protocol changes, not through version proliferation alone.
