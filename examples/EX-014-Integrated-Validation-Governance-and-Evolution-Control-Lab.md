# EX-014 — Integrated Validation, Governance and Evolution Control Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Executable synthetic reference experiment; not production governance or evidence of autonomous intelligence evolution.  
**Primary specification:** [SPEC-018](../specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md)

## 1. Purpose

A growing intelligence system must distinguish the ability to propose a method from the authority to execute, qualify, retain and distribute it. This lab integrates the earlier DSMEI responsibilities into a minimal evolution control plane. It investigates whether qualified local growth can continue while unsafe, stale, unsupported or unauthorized candidates remain isolated.

The primary research object is the governance of intelligence growth, not the accuracy of a laptop recommendation. The laptop fixture provides a small, inspectable substrate on which to test governance decisions.

## 2. Research principles

- Separate method generation, execution and verification (MET).
- Treat MTE (Minimal Threshold Evolution) as a conditional evolution principle, not a license to bypass qualification.
- Preserve independent system authority and bounded delegation.
- Keep evidence provenance distinct from confidence and agreement.
- Permit simplification, suspension, retirement and qualified recovery as well as proliferation.

Mandatory correctness, applicability and authorization gates are conjunctive. Economic benefits cannot compensate for a failed mandatory gate.

## 3. Architecture

```mermaid
flowchart TD
 S[Seed or residual] --> G[Candidate generator]
 G --> I[Isolated execution]
 I --> V[Independent verification]
 V --> Q{Mandatory gates satisfied?}
 Q -->|No or inconclusive| R[Reject or defer]
 Q -->|Yes| E{Authorized retention and positive economy?}
 E -->|No| D[Do not activate]
 E -->|Yes| A[Active version]
 A --> M[Monitor evidence and dependencies]
 M -->|Relevant delta| U[Suspend affected assets]
 U --> G
 U --> T[Retire or qualified recovery]
```

A caller owns task-level applicability and partner mapping; a responder owns its local execution authority and capability profile. Site X is a logical location for authorized shared cooperation assets, not necessarily a third server. The control plane may coordinate decisions but cannot grant itself another system's authority.

## 4. Lifecycle and qualification

| State | Meaning |
|---|---|
| CANDIDATE | Proposed, not trusted for operational reuse |
| ISOLATED | Admitted to bounded experimental execution |
| QUALIFIED | Mandatory validation passed for a specified context |
| ACTIVE | Qualified and authorized for operational reuse |
| SUSPENDED | Temporarily unavailable for reuse |
| RETIRED | Removed from operational selection |
| REJECTED | Failed mandatory qualification |

INCONCLUSIVE evidence leaves a candidate isolated rather than promoting it. Qualification is version-, scope- and dependency-specific. Retirement does not imply erasure of all audit records; retention of those records requires its own lawful basis and policy.

## 5. Synthetic fixture and oracle

The caller requires price at most USD 1000, travel mass at most 1.4 kg, and measured light-office runtime at least nine hours. Missing runtime is UNKNOWN, not FAIL. A known failed mandatory constraint is decisive for a decision-only contract.

| Subject | USD | Travel mass kg | Runtime h | Expected |
|---|---:|---:|---:|---|
| P1 | 950 | 1.2 | 10 | PASS |
| P2 | 800 | 1.7 | 14 | FAIL |
| P3 | 850 | 1.3 | missing | UNKNOWN |
| H1 | 1100 | 1.2 | 12 | FAIL |
| H2 | 900 | 1.4 | 9 | PASS |
| H3 | 900 | 1.2 | 8 | FAIL |

P1–P3 are development examples. H1–H3 are separately specified execution checks. They are not statistically representative samples or independently collected real-world evidence.

## 6. Candidate methods and evidence

Candidate v1 uses the intended conjunction. Candidate v2 substitutes an OR operation and must fail regression. Candidate v3 has correct behavior but lacks sufficient evidence. Candidate v4 is correct but economically unfavorable. The verifier uses fixed expected labels, not the candidate's own reported confidence.

A provenance root identifies a common evidence source. Two records derived from one root are not two independent observations. Distillation agreement between a model and its teacher is likewise not independent corroboration. The lab requires two distinct roots as a toy gate; distinct identifiers alone cannot establish real independence. Production verification must examine collection methods, shared dependencies and possible correlated errors.

## 7. Authorization separation

| Permission | Scope |
|---|---|
| execute | Run a method for the specified task |
| disclose | Return permitted evidence or output |
| retain | Store an intelligence asset for reuse |
| train | Use evidence for model training |
| transfer | Move an asset to another authority domain |

No permission implies any other permission. In the reference code, execution permission is checked before experimental invocation, retention before activation, and execution plus disclosure before a returned operational result. Training and transfer are independently checked but not performed. Real deployments need authenticated identities, signed grants, purpose limitation, expiry and revocation checks at the actual enforcement points.

## 8. Dependency-aware evolution

The intelligence dependency graph (IDG) contains a runtime semantic contract, a runtime method, a procurement composite, and an independent price method. A semantic change suspends the runtime branch and its composite. An evidence update for P3 invalidates the relevant cached result, not automatically the semantic contract.

A previously qualified method may be restored only if its dependencies, current permissions and applicability remain valid. Restoring code is not equivalent to undoing an external action. This lab is read-only and has no external side effects.

## 9. Economic control

For a common quality and authorization contract, define projected net benefit:

`B = N * (c_baseline - c_candidate) - build - verification - maintenance - recovery`.

All costs must use comparable units. Communication, execution and governance overhead must be included in a deployment evaluation. The fixture uses hypothetical normalized costs: baseline 10, candidate 6, build 12, verification 8, maintenance 5, recovery 3. At N=10 the projected benefit is 12; at N=2 it is -20. These are arithmetic scenarios, not measured savings. A positive projection permits consideration, not automatic activation.

## 10. Executable reference experiment

Save the following Python 3 block as `ex014.py` and run `python ex014.py`. No external dependencies are required.

```python
from dataclasses import dataclass, field
from itertools import product

ROWS = [(950,1.2,10),(800,1.7,14),(850,1.3,None),
        (1100,1.2,12),(900,1.4,9),(900,1.2,8)]
EXPECTED = ['PASS','FAIL','UNKNOWN','FAIL','PASS','FAIL']

def correct(row):
    p,m,r = row
    if p > 1000 or m > 1.4 or (r is not None and r < 9):
        return 'FAIL'
    return 'UNKNOWN' if r is None else 'PASS'

def wrong(row):
    p,m,r = row
    return 'PASS' if p <= 1000 or m <= 1.4 or (r is not None and r >= 9) else 'FAIL'

@dataclass
class Asset:
    name: str
    fn: object
    roots: tuple = ('source-A','source-B')
    grants: set = field(default_factory=lambda: {'execute','retain','disclose'})
    deps: dict = field(default_factory=lambda: {'runtime-contract':1})
    state: str = 'CANDIDATE'
    generator: str = 'G'
    executor: str = 'E'
    verifier: str = 'V'
    checks: int = 0

VERSIONS = {'runtime-contract':1}

def fresh(a):
    return all(VERSIONS.get(k)==v for k,v in a.deps.items())

def benefit(n):
    return n*(10-6)-12-8-5-3

def qualify(a):
    if a.state != 'CANDIDATE':
        return 'BLOCKED'
    if 'execute' not in a.grants or not fresh(a):
        return 'BLOCKED'
    if len({a.generator,a.executor,a.verifier}) != 3:
        return 'BLOCKED'
    a.state = 'ISOLATED'
    actual = [a.fn(row) for row in ROWS]
    a.checks += len(ROWS)
    if actual != EXPECTED:
        a.state = 'REJECTED'
        return 'FAIL'
    if len(set(a.roots)) < 2:
        return 'INCONCLUSIVE'
    a.state = 'QUALIFIED'
    return 'PASS'

def activate(a,n):
    if (a.state == 'QUALIFIED' and fresh(a)
            and {'execute','retain'} <= a.grants and benefit(n)>0):
        a.state = 'ACTIVE'
        return True
    return False

def call(a,row):
    if a.state != 'ACTIVE' or not fresh(a):
        return 'BLOCKED'
    if not {'execute','disclose'} <= a.grants:
        return 'BLOCKED'
    return a.fn(row)

def permitted(a,action):
    return action in a.grants

EDGES = {'runtime-contract':{'runtime-method'},
         'runtime-method':{'procurement-composite'},
         'price-contract':{'price-method'}}

def affected(seed):
    seen, todo = set(), [seed]
    while todo:
        x = todo.pop()
        if x not in seen:
            seen.add(x)
            todo.extend(EDGES.get(x,()))
    return seen

def recover(a):
    # Recovery is not an override of dependency or permission checks.
    if a.state != 'SUSPENDED' or not fresh(a):
        return False
    if not {'execute','retain'} <= a.grants:
        return False
    # A new qualification record is required, even for old code.
    a.state = 'CANDIDATE'
    return qualify(a)=='PASS' and activate(a,10)

v1 = Asset('v1',correct)
assert qualify(v1)=='PASS' and v1.checks==6
assert activate(v1,10)
assert [call(v1,r) for r in ROWS]==EXPECTED
v2 = Asset('v2',wrong)
assert qualify(v2)=='FAIL' and v2.state=='REJECTED'
assert not activate(v2,100)
v3 = Asset('v3',correct,roots=('same','same'))
assert qualify(v3)=='INCONCLUSIVE' and not activate(v3,100)
v4 = Asset('v4',correct)
assert qualify(v4)=='PASS' and not activate(v4,2)
noexec = Asset('noexec',correct,grants={'retain'})
assert qualify(noexec)=='BLOCKED' and noexec.checks==0
same_role = Asset('same-role',correct,verifier='G')
assert qualify(same_role)=='BLOCKED'
noretain = Asset('noretain',correct,grants={'execute','disclose'})
assert qualify(noretain)=='PASS' and not activate(noretain,10)
assert not permitted(v1,'train') and not permitted(v1,'transfer')
v1.grants.remove('disclose')
assert call(v1,ROWS[0])=='BLOCKED'
v1.grants.add('disclose')
cache = {'P3':'UNKNOWN'}
cache.pop('P3')
assert call(v1,(850,1.3,11))=='PASS' and fresh(v1)
assert affected('runtime-contract')=={
    'runtime-contract','runtime-method','procurement-composite'}
assert 'price-method' not in affected('runtime-contract')
VERSIONS['runtime-contract']=2
v1.state='SUSPENDED'
assert call(v1,ROWS[0])=='BLOCKED' and not recover(v1)
# Simulated authorized restoration of the original semantic contract.
# Version remains monotonic; old code receives a new qualification record.
VERSIONS['runtime-contract']=3
v5 = Asset('v5-restored-code',correct,deps={'runtime-contract':3})
assert qualify(v5)=='PASS' and activate(v5,10)
assert v1.state=='SUSPENDED' and call(v5,ROWS[0])=='PASS'
v5.state='RETIRED'
assert call(v5,ROWS[0])=='BLOCKED'
assert benefit(10)==12 and benefit(2)==-20
print('Fixture checks: 6 per completed qualification')
print('Wrong candidate: REJECTED; duplicate-root candidate: INCONCLUSIVE')
print('Projected benefits N=10 / N=2:',benefit(10),benefit(2))
print('Affected assets:',sorted(affected('runtime-contract')))
print('EX-014: all assertions passed')
```

## 11. Expected observations

The correct candidate can become active; the wrong candidate cannot, even at high projected reuse. Duplicate-root evidence does not satisfy the toy evidence gate. Missing execution permission blocks the experiment before any fixture checks. Missing retention permission blocks activation. Revoked disclosure blocks returned results. A semantic version change blocks the old method, while a new version of restored code can be qualified. Retirement prevents further operational calls.

The role identifiers are simulated separation, not proof of independent organizations. The fixture oracle is independently specified in code but is not an independent real-world evidence source.

## 12. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Correct candidate passes six labels | Code |
| AT02 | Incorrect candidate rejected | Code |
| AT03 | Economics cannot override failure | Code |
| AT04 | Duplicate provenance roots inconclusive | Code |
| AT05 | Negative projected benefit blocks activation | Code |
| AT06 | Unauthorized execution performs zero checks | Code |
| AT07 | Generator/verifier role collision blocked | Code |
| AT08 | Retention separately enforced | Code |
| AT09 | Training and transfer not implied | Code |
| AT10 | Disclosure revocation blocks result | Code |
| AT11 | Evidence update preserves semantic validity | Code |
| AT12 | IDG identifies affected branch | Code |
| AT13 | Independent price branch unaffected | Code |
| AT14 | Stale version blocks recovery | Code |
| AT15 | Restored code needs new qualification | Code |
| AT16 | Retirement blocks operational calls | Code |
| AT17 | Distributed revocation under concurrent calls | Future |
| AT18 | Authenticated audit and crash-safe recovery | Future |
| AT19 | Independent evidence collection and correlation checks | Future |

## 13. Baselines and evaluation plan

Compare against a conventional versioned service registry with policy enforcement, regression tests, dependency invalidation and manual approval. Also compare global requalification against dependency-aware requalification with the same safety requirements. An ungoverned system is a diagnostic ablation, not a fair production baseline.

Measure false admission, false rejection, inconclusive rate, stale execution rate, requalification work, latency, communication bytes and maintenance effort. Report confidence intervals across multiple workloads and drift scenarios. Count the costs of rejected candidates and governance, not only successful execution.

## 14. Three-site growth and audit

Site A retains qualified task mappings and partner applicability records. Site B retains its local method and evidence qualification records. Site X may retain shared cooperation contracts only under explicit authority. Audit entries should include candidate identity, parent version, evidence roots, verifier identity, policy version, decision, dependency snapshot and permitted retention duration. Shared auditability does not require disclosure of all private intelligence assets.

## 15. Testable hypotheses

H1: Dependency-aware invalidation reduces requalification work relative to global invalidation without increasing stale admissions, under a complete dependency graph.

H2: Independent qualification reduces false admissions compared with self-reported candidate confidence, at measurable verification cost.

H3: Separate permission gates reduce unauthorized secondary use compared with a single coarse access grant.

H4: Conditional economic selection reduces unnecessary structure proliferation compared with unconditional retention, while preserving required task quality.

These are proposed hypotheses, not established conclusions from the fixture.

## 16. Open residuals and implementation limits

The lab does not implement authenticated identities, persistent audit, actual training or transfer, autonomous generation, concurrent distributed revocation, or external side-effect compensation. The IDG is hand-built and its traversal is tested, but automatic graph-wide state mutation is not implemented. Cache invalidation is explicitly simulated. The restoration event is supplied by the experimenter, not discovered by the system. Role separation and evidence independence require substantially stronger real-world mechanisms. The code does not prove general correctness or governance security.

A next MVP should introduce authenticated capability grants, append-only qualification records, version-pinned execution, adversarial candidate fixtures and dependency completeness tests. Fail closed when required evidence or authorization cannot be established; preserve unresolved residuals for future learning.

## 17. Research relay

DSMEI owns qualified cross-system interaction; MET owns method learning separation; SISL owns independently reusable secondary structures and IDG; FIU owns qualified flow composition; BUSI owns broader cooperation and organization governance. These are proposed research responsibilities, not claims of exclusive novelty.

The transferable principle is: **Generate openly within bounds; execute under authority; verify independently; retain conditionally; evolve with dependency awareness.** Governance should itself become a learning object, but changes to governance must pass an independently authorized qualification process rather than allowing a candidate to relax its own admission rules.

Suggested next lab: `EX-015-End-to-End-DSMEI-Integrated-MVP-Lab.md`, integrating the previously isolated responsibilities into a bounded end-to-end workflow.
