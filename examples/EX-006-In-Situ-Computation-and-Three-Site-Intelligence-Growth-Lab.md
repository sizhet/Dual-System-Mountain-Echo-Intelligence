# EX-006 — In-Situ Computation and Three-Site Intelligence Growth Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Deterministic synthetic reference experiment; not a production implementation or comparative performance benchmark.

## 1. Purpose

This lab separates the placement of computation from the placement of learning. An independent system may execute a qualified method over its local assets without exporting those assets. The resulting interaction may produce caller-side mapping intelligence, responder-side method intelligence, and mutually authorized cooperation intelligence. These are distinct responsibilities, not three mandatory copies of the same knowledge.

The experiment follows SPEC-010 (In-Situ Computation and Three-Site Intelligence Growth), SPEC-004 (Intelligence Handshaking), SPEC-005 (Caller-Side Perspective Mapping), and SPEC-018 (Integrated Validation and Governance). EX-001 through EX-005 supply the conceptual interaction foundation. This lab is self-contained and does not require their implementations.

## 2. Research questions

- When is moving an intelligence request preferable to moving intelligence assets?
- Which experience belongs to the caller, which to the responder, and which may be shared?
- Can a qualified interaction be reused while local systems evolve independently?
- Can dependency changes invalidate only affected assets rather than erase all historical intelligence?
- When should a system retain a simpler local solution rather than introduce cross-system cooperation?

## 3. Independent systems and fixture

System A is a procurement system. It owns the task: total purchase price at most USD 1,000, travel mass at most 1.4 kg, measured office runtime at least 9 hours. System B owns a catalog and a deterministic qualification method. Its local representation uses cents, grams and minutes.

| Subject | Price (cents) | Travel mass (g) | Measured office runtime (min) |
|---|---:|---:|---:|
| P1 | 95000 | 1200 | 600 |
| P2 | 80000 | 1700 | 840 |
| P3 | 85000 | 1300 | unknown |

The fixture is synthetic. A private padding field on each record models additional local information not needed by the task. The padding is not a realistic estimate of catalog size. A later authorized measurement supplies 660 minutes for P3.

## 4. Three-site responsibility model

| Site | Owner | Candidate intelligence asset | Qualification |
|---|---|---|---|
| A | Caller | Perspective mapping and partner applicability | Independent semantic fixture and version check |
| B | Responder | Local predicate method and measurement update | Local regression and evidence qualification |
| X | Authorized cooperation group | Reusable calling contract and shared outcome summary | End-to-end comparison and bilateral retention permission |

X is a logical scope, not necessarily a server or centralized registry. It MUST NOT receive private source records merely because an interaction succeeds. Permission to execute, disclose, learn and retain are separate. Revoking shared retention disables reuse; it does not imply that every independent local asset must be deleted.

## 5. Architecture

```mermaid
flowchart TD
 A[Site A: task and caller mapping] --> D[Qualified request]
 D --> B[Site B: local method and private assets]
 B --> E[Minimal qualified echo]
 E --> V[Independent fixture verification]
 V --> A1[Site A: retain mapping]
 V --> B1[Site B: retain local method]
 V --> G{Bilateral sharing permission?}
 G -->|Yes| X[Site X: retain cooperation contract]
 G -->|No| R[No shared retention]
 B1 --> U[Local evidence delta]
 U --> E
 X --> C[Version and dependency check]
 C --> D
```

The arrows from verification describe logical eligibility, not unrestricted data transfers. The local method and mapping can be retained under local authority even when shared retention is refused.

## 6. Calling and echo contracts

A consumes B's authorized Intelligence Handshaking Profile (IHP) and maps its task into the responder's units. The lab assumes a previously reviewed semantic correspondence for total price, travel mass and measured office runtime. Unit conversion alone is insufficient. The request pins the profile and method versions, correlation ID, predicates and scope. B checks authorization and contract versions before execution.

The echo contains subject identifiers, predicate states and evidence revisions, but not raw private fields. PASS, FAIL and UNKNOWN are leaf states. A decisive FAIL yields NEGATIVE; all PASS yields POSITIVE; mixed PASS and UNKNOWN yields PARTIAL; all UNKNOWN yields UNKNOWN. A contract rejection is not a negative subject result.

## 7. Placement alternatives

Baseline T transfers an authorized full snapshot and evaluates the same predicates at A. It is a hypothetical, explicitly authorized comparison, not a recommendation to export private data. Alternative I executes at B and returns only the qualified echo. Alternative P projects only the three necessary fields before transfer. P is a stronger conventional baseline than full export and should be included in future comparisons.

For a horizon H, compare total costs in common units:

`C(H) = build + execution + communication + verification + maintenance + recovery`.

Byte counts alone cannot determine the preferred placement. Local execution may be expensive, unavailable, unauthorized or difficult to verify. Small projected datasets, repeated offline analytics and poor remote availability can favor authorized transfer. Direct calling is preferred when qualified; bounded exploration is used when uncertain.

## 8. Reproducible reference implementation

Save the following block as `ex006.py` and run `python3 ex006.py` (Python 3.9+, standard library only). All data and authorization flags are synthetic. The independent expected-result fixture is authored separately from the predicate evaluator; it is not an external measurement authority.

```python
import json
from copy import deepcopy


def wire(obj):
    return len(json.dumps(obj, sort_keys=True, separators=(',', ':'),
                          ensure_ascii=True).encode('utf-8'))


rows = {
    'P1': dict(price=95000, mass=1200, runtime=600, rev=1),
    'P2': dict(price=80000, mass=1700, runtime=840, rev=1),
    'P3': dict(price=85000, mass=1300, runtime=None, rev=1),
}
for row in rows.values():
    row['private'] = 'x' * 1024

profile = dict(version=1, method=1, semantics='office-v1')
request = dict(id='call-1', profile=1, method=1,
               limits=dict(price=100000, mass=1400, runtime=540))
keys = ('price', 'mass', 'runtime')


def leaf(row, key, limit):
    v = row[key]
    if v is None:
        return 'UNKNOWN'
    ok = v >= limit if key == 'runtime' else v <= limit
    return 'PASS' if ok else 'FAIL'


def status(leaves):
    values = list(leaves.values())
    if 'FAIL' in values:
        return 'NEGATIVE'
    if all(v == 'PASS' for v in values):
        return 'POSITIVE'
    return 'PARTIAL' if 'PASS' in values else 'UNKNOWN'


def evaluate(data, req):
    return {s: dict(leaves={k: leaf(r, k, req['limits'][k])
                            for k in keys}, rev=r['rev'])
            for s, r in data.items()}


def respond(req, allowed=True):
    if not allowed:
        return dict(id=req['id'], state='NOT_AUTHORIZED')
    if (req['profile'], req['method']) != (profile['version'],
                                           profile['method']):
        return dict(id=req['id'], state='NOT_UNDERSTOOD')
    return dict(id=req['id'], state='OK', results=evaluate(rows, req))


def decisions(results):
    return {s: status(r['leaves']) for s, r in results.items()}


expected = {'P1': 'POSITIVE', 'P2': 'NEGATIVE', 'P3': 'PARTIAL'}
echo = respond(request)
assert decisions(echo['results']) == expected
assert decisions(evaluate(deepcopy(rows), request)) == expected
projection = {s: {k: r[k] for k in (*keys, 'rev')}
              for s, r in rows.items()}
assert evaluate(projection, request) == echo['results']
assert 'private' not in json.dumps(echo)
assert respond(request, False)['state'] == 'NOT_AUTHORIZED'

# Payload accounting: one handshake, one request and one response.
# Transfer baselines also include the same handshake and request.
common = wire(profile) + wire(request)
full_bytes = common + wire(rows)
projected_bytes = common + wire(projection)
in_situ_bytes = common + wire(echo)
assert in_situ_bytes < full_bytes

# Separate stores and explicitly scoped retention.
A = {'mapping': dict(profile=1, semantics='office-v1')}
B = {'method': dict(version=1, fixture='local-regression-v1')}
X = {}


def retain_shared(caller_ok, responder_ok, verified):
    if caller_ok and responder_ok and verified:
        X['contract'] = dict(profile=1, method=1,
                             semantics='office-v1', scope='predicates')
        return True
    return False


assert not retain_shared(True, False, True) and not X
assert not retain_shared(True, True, False) and not X
assert retain_shared(True, True, True)
assert 'private' not in json.dumps(X)

# A local evidence delta does not change the semantic contract.
old = deepcopy(echo['results'])
rows['P3']['runtime'] = 660
rows['P3']['rev'] += 1
updated = deepcopy(old)
updated['P3']['leaves']['runtime'] = leaf(rows['P3'], 'runtime', 540)
updated['P3']['rev'] = rows['P3']['rev']
assert updated == evaluate(rows, request)
assert decisions(updated) == dict(P1='POSITIVE', P2='NEGATIVE', P3='POSITIVE')
assert updated['P1'] == old['P1'] and updated['P2'] == old['P2']
assert X['contract']['profile'] == profile['version']

# Semantic profile change invalidates dependent A and X assets.
profile.update(version=2, semantics='heavy-workload-v2')
assert respond(request)['state'] == 'NOT_UNDERSTOOD'
if A['mapping']['profile'] != profile['version']:
    A['mapping']['state'] = 'STALE'
if X['contract']['profile'] != profile['version']:
    X['contract']['state'] = 'STALE'
assert A['mapping']['state'] == X['contract']['state'] == 'STALE'
assert B['method']['version'] == 1  # unchanged local method asset

# Revocation disables shared reuse; local stores remain distinct.
X.clear()
assert not X and A and B
print('Full snapshot bytes:', full_bytes)
print('Projected snapshot bytes:', projected_bytes)
print('In-situ echo bytes:', in_situ_bytes)
print('Initial decisions:', expected)
print('Updated decisions:', decisions(updated))
print('EX-006: all assertions passed')
```

## 9. Experiment procedure

Run the code without modifications. Record the three payload counts and initial decisions. Inspect the echo to confirm that no private field is returned. Deny shared retention and verify that the local stores remain available. Permit shared retention only after the fixture check. Introduce the P3 measurement delta and compare the targeted result against full recomputation. Finally change the profile semantics, reject the stale request and revoke shared reuse.

The targeted update assumes a single-threaded trusted local fixture and unchanged price and mass evidence. A production implementation must bind evidence revisions at field level and handle concurrent changes atomically.

## 10. Expected outcomes and interpretation

P1 is initially POSITIVE, P2 NEGATIVE, and P3 PARTIAL. The new measurement changes only P3 to POSITIVE. The semantic change invalidates A's mapping and X's cooperation contract without requiring deletion of B's unchanged local method. That method is not thereby qualified for the new workload semantics; a new applicability check is required before use.

The payload comparison may favor in-situ execution over full export while favoring projection over an elaborate echo. Such a result is informative rather than a failure of the hypothesis: placement should be selected conditionally, not by architectural preference.

## 11. Computational economy and accounting boundaries

The initial evaluator attempts nine predicates. The targeted delta attempts one additional predicate, compared with nine for a full rescan. The theoretical operational path therefore uses ten rather than eighteen predicate attempts. The reference program also runs full evaluations for verification; these are not included in that theoretical comparison and must be included in actual benchmark costs.

Serialized payload counts exclude transport headers, authentication, compression, retries, and computation. The full and projected baselines use a common request and handshake envelope for controlled comparison. A production benchmark should measure actual protocol messages, verification overhead and retained-state costs separately.

## 12. Growth versus retention

The three stores demonstrate explicit retention, dependency invalidation and revocation, not autonomous learning. A genuine growing system must generate candidate mappings or methods from residuals, execute them in isolation, independently verify them and retain them only within authorized scope. The next experiment should introduce a second partner with a different semantic profile and test whether previously qualified cooperation can be adapted without unsafe inheritance.

## 13. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Initial decisions match independent fixture | Executable |
| AT02 | Full-transfer decisions agree | Executable |
| AT03 | Projected transfer agrees | Executable |
| AT04 | Private field excluded from echo | Executable |
| AT05 | Unauthorized execution rejected | Executable |
| AT06 | Full snapshot larger than echo for fixture | Executable |
| AT07 | Unilateral sharing permission insufficient | Executable |
| AT08 | Unverified shared contract rejected | Executable |
| AT09 | Bilaterally authorized contract retained | Executable |
| AT10 | Shared contract excludes private field | Executable |
| AT11 | Targeted update equals full recomputation | Executable |
| AT12 | Unaffected results preserved | Executable |
| AT13 | Stale request rejected and dependent assets marked | Executable |
| AT14 | Shared revocation preserves independent local stores | Executable |
| AT15 | Field-level concurrent dependency maintenance | Future |
| AT16 | External evidence verification and durable authorization | Future |
| AT17 | Autonomous candidate generation and qualification | Future |

## 14. Baselines and falsifiable hypotheses

Compare full transfer, projected transfer, remote procedure calls with caching, conventional incremental materialized views and DSMEI-style qualified interaction. Hold task quality, authorization and evidence availability constant. H1: in-situ execution reduces transmitted bytes for sufficiently large private assets and compact echoes. H2: scoped dependency invalidation reduces requalification work relative to global invalidation. H3: retained qualified cooperation reduces repeated discovery cost over stable contracts. Each hypothesis may fail under small data, frequent semantic drift, high verification cost or inexpensive conventional caching.

## 15. Governance and failure modes

Do not infer permission from successful execution. Do not treat missing evidence as a negative result. Do not reuse a stale semantic mapping merely because the unit conversion still works. Do not assume distinct sites provide independent evidence. Revocation must prevent subsequent reuse and trigger retention-policy handling; clearing an in-memory dictionary is only a toy demonstration, not a durable deletion guarantee. A shared contract may leak information through metadata or inference even when raw records are absent.

## 16. Extensions and relay

Introduce a persistent experience ledger, signed IHP deltas, a field-level Intelligence Dependency Graph, authorization expiry, measured network traffic and independent evidence qualification. Compare local repair, reuse and new secondary structure extraction. Explore how explicit local experience can feed authorized offline ANN/Transformer learning without moving private assets by default. Federated learning is a possible alternative, not an assumed component or privacy guarantee.

## 17. Conclusion

Compute where qualified; grow where responsible; generalize where verified; share where authorized. The three-site model is a proposed responsibility architecture for independent and cooperating intelligence systems. This deterministic lab isolates its basic mechanisms, while leaving autonomous method learning, distributed execution, and comparative lifecycle economics open to controlled investigation.
