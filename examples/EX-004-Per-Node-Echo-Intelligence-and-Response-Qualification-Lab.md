# EX-004 — Per-Node Echo Intelligence and Response Qualification Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Executable synthetic reference experiment; not a production implementation  
**Dependencies:** SPEC-004, SPEC-006, SPEC-007, SPEC-008, SPEC-018; EX-001 through EX-003.

## 1. Purpose

Isolate the responder-side intelligence responsibilities from caller-side driver generation and caller-side echo integration. A node is not merely a record returned by a query. It may possess local methods, evidence, applicability boundaries and independent authority to accept or reject a request.

The experiment tests whether explicit response qualification preserves distinctions between negative evidence, missing evidence, semantic incompatibility, permission denial and deferred computation. It does not establish superiority over conventional typed service interfaces.

## 2. Responsibility boundary

The caller owns task-level perspective selection and mapping, following DISC-008. The responder publishes an authorized Intelligence Handshaking Profile (IHP), checks the received contract and selects its own qualified local method. The responder is not required to reconstruct the caller's entire objective or disclose its private intelligence structures.

The caller subsequently integrates echoes and makes task-level decisions. A locally qualified echo is not automatically a globally qualified conclusion.

## 3. Minimal scenario

System A requests evidence that a laptop satisfies three hard constraints: purchase price at most 100,000 cents, travel mass at most 1,400 grams, and measured light-office runtime at least 540 minutes. System B contains independent subject nodes with different local evidence and capabilities. All values are synthetic.

| Node | Price (cents) | Travel mass (g) | Runtime (min) | Special condition |
|---|---:|---:|---:|---|
| P1 | 95000 | 1200 | 600 | All evidence qualified |
| P2 | 80000 | 1700 | 840 | Mass fails |
| P3 | 85000 | 1300 | missing | Runtime method available, no measurement |
| P4 | 90000 | 1250 | 660 | Runtime evidence not authorized for this caller |
| P5 | 92000 | 1350 | 660 | Advertised runtime only |
| P6 | 97000 | 1350 | 570 | Local computation temporarily unavailable |
| P7 | 88000 | 1300 | 600 | Runtime evidence unqualified |

## 4. Six-stage responder pipeline

```mermaid
flowchart TD
 A[Calling Driver] --> B[Admission and Authorization]
 B --> C[Local Perspective Qualification]
 C --> D[Local Method Dispatch]
 D --> E[In-Situ Execution]
 E --> F[Response Qualification]
 F --> G[Echo Construction]
 B --> H[Typed Non-Execution Echo]
 C --> H
 D --> H
 H --> I[Caller Integration]
 G --> I
 F --> J[Local Residual and Candidate Learning]
```

Each stage has a distinct failure boundary. A rejection before execution must not be represented as a negative measurement. An execution result must not become qualified evidence solely because a method returned a value.

## 5. Seven echo statuses

| Status | Meaning in this lab |
|---|---|
| POSITIVE | Every requested hard predicate is supported and true |
| NEGATIVE | At least one qualified hard predicate is false |
| PARTIAL | Some qualified predicate results are available, but no decisive failure and at least one result remains unqualified |
| UNKNOWN | No qualified result for the requested evaluation scope |
| NOT_UNDERSTOOD | The requested perspective or contract cannot be interpreted safely |
| NOT_AUTHORIZED | The requested operation or disclosure is denied |
| DEFERRED | An otherwise admissible operation cannot currently execute |

For a conjunction, a qualified false predicate is decisive even if another predicate is unknown. This rule is not generally valid for arbitrary scoring or disjunctive objectives. Silence and transport failure are outside these seven responder statuses and must be represented separately by the caller.

## 6. Calling and echo contracts

The minimal request contains a correlation identifier, profile version, perspective identifier, authorized caller identity and predicate scope. A production contract must also carry authentication, expiry, budget, units, method version and provenance requirements. The reference program fixes the latter values locally to keep the experiment small.

```json
{"call_id":"c1","caller":"A","profile_version":1,"perspective":"office_runtime","scope":["price","mass","runtime"]}
```

A response includes the correlation identifier, subject, status, qualified predicate outcomes, evidence references, residual fields and computation count. Denied responses disclose no private evidence. The fixture uses trusted in-memory identities, not real authentication.

## 7. Local method dispatch

The node may choose a direct evidence lookup when a compatible qualified measurement exists. If the requested evidence is absent, a measurement method may be proposed but must not be invented as an observed result. Advertised runtime cannot substitute for measured runtime. The reference implementation uses a single deterministic lookup method and explicit semantic gates; alternative method generation is a later experiment.

## 8. Executable Python reference

Python 3.10+; standard library only. Save the following block as `ex004.py` and execute `python ex004.py`.

```python
from dataclasses import dataclass, replace

LIMITS = {"price": (100000, "le"), "mass": (1400, "le"),
          "runtime": (540, "ge")}

@dataclass(frozen=True)
class Node:
    id: str
    price: int
    mass: int
    runtime: int | None
    authorized: bool = True
    semantic: str = "office_runtime"
    ready: bool = True
    runtime_qualified: bool = True
    version: int = 1

@dataclass(frozen=True)
class Call:
    id: str = "c1"
    caller: str = "A"
    profile: int = 1
    perspective: str = "office_runtime"
    scope: tuple = ("price", "mass", "runtime")
    budget: int = 3

NODES = [Node("P1",95000,1200,600), Node("P2",80000,1700,840),
         Node("P3",85000,1300,None),
         Node("P4",90000,1250,660,authorized=False),
         Node("P5",92000,1350,660,semantic="advertised_runtime"),
         Node("P6",97000,1350,570,ready=False),
         Node("P7",88000,1300,600,runtime_qualified=False)]

def echo(node, call):
    def result(status, outcomes=None, refs=None, residual=(), cost=0):
        return dict(call=call.id, node=node.id, status=status,
                    outcomes=outcomes or {}, evidence=refs or {},
                    residual=list(residual), cost=cost)
    # Admission: fail closed before accessing evidence.
    if call.caller != "A" or not node.authorized:
        return result("NOT_AUTHORIZED")
    if (call.profile != 1 or call.perspective != "office_runtime"
            or not call.scope or len(set(call.scope)) != len(call.scope)
            or any(k not in LIMITS for k in call.scope)):
        return result("NOT_UNDERSTOOD", residual=("contract",))
    # Perspective qualification is scope-aware.
    if "runtime" in call.scope and node.semantic != call.perspective:
        return result("NOT_UNDERSTOOD", residual=("runtime_semantics",))
    # Local method dispatch and budget admission.
    if not node.ready or call.budget < len(call.scope):
        return result("DEFERRED", residual=("execution",))
    outcomes, refs, residual = {}, {}, []
    for key in call.scope:
        value = getattr(node, key)
        # Response qualification: unknown is not false.
        if value is None or (key == "runtime" and not node.runtime_qualified):
            residual.append(key)
            continue
        threshold, op = LIMITS[key]
        outcomes[key] = value <= threshold if op == "le" else value >= threshold
        refs[key] = f"{node.id}:{key}:v{node.version}"
    if any(v is False for v in outcomes.values()):
        status = "NEGATIVE"
    elif not residual:
        status = "POSITIVE"
    elif outcomes:
        status = "PARTIAL"
    else:
        status = "UNKNOWN"
    return result(status, outcomes, refs, residual, len(call.scope))

if __name__ == "__main__":
    initial = [echo(n, Call()) for n in NODES]
    assert [e["status"] for e in initial] == [
        "POSITIVE", "NEGATIVE", "PARTIAL", "NOT_AUTHORIZED",
        "NOT_UNDERSTOOD", "DEFERRED", "PARTIAL"]
    assert sum(e["cost"] for e in initial) == 12
    assert initial[2]["residual"] == ["runtime"]
    assert initial[3]["evidence"] == {} and initial[3]["cost"] == 0
    assert initial[4]["cost"] == initial[5]["cost"] == 0
    assert "runtime" not in initial[6]["evidence"]
    assert echo(NODES[2], Call(scope=("runtime",)))["status"] == "UNKNOWN"
    assert echo(NODES[0], Call(profile=2))["status"] == "NOT_UNDERSTOOD"
    assert echo(NODES[0], Call(budget=2))["status"] == "DEFERRED"
    assert echo(NODES[0], Call(caller="X"))["status"] == "NOT_AUTHORIZED"
    assert echo(replace(NODES[1], runtime=None), Call())["status"] == "NEGATIVE"
    updated = replace(NODES[2], runtime=660, version=2)
    delta = echo(updated, Call(id="c2", scope=("runtime",), budget=1))
    assert delta["status"] == "POSITIVE" and delta["cost"] == 1
    assert delta["evidence"]["runtime"] == "P3:runtime:v2"
    assert echo(updated, Call())["status"] == "POSITIVE"
    for e in initial:
        print(e["node"], e["status"], e["cost"])
    print("EX-004: all assertions passed; initial cost=12; delta cost=1")
```

## 9. Expected initial observations

P1 is positive; P2 is negative; P3 and P7 are partial; P4 is not authorized; P5 is not understood; P6 is deferred. A runtime-only request to P3 yields UNKNOWN. This distinction is scope-dependent: a positive runtime-only echo is not a positive whole-subject echo.

## 10. Residual-driven recalling

A new qualified measurement for P3 supplies 660 minutes. The caller issues a runtime-only driver, rather than requesting all three predicates again. The reference code verifies the new scoped echo and separately verifies the full updated subject. The latter is an oracle check, not part of the measured incremental cost.

A real caller may merge the new runtime result with previous price and mass evidence only after checking that those dependencies remain valid. The example uses a coarse node version and does not implement this merge or per-field invalidation. A production implementation should use field-level evidence versions or an explicit unchanged-field proof.

## 11. Computational economy

Seven nodes times three predicates gives a naive upper bound of 21 predicate attempts. Admission, semantic and readiness gates leave four nodes eligible, yielding 12 attempts. These are predicate attempts, including missing evidence checks, not wall-clock measurements. The nine avoided attempts are not evidence of a speedup over a competent authorization-aware baseline.

A targeted update costs one predicate attempt versus three for a full P3 re-evaluation, a reduction of two attempts (66.7%) in this fixture. Include gate checks, communication, evidence validation and dependency maintenance in subsequent benchmarks. Compare against a conventional typed service with identical permissions and incremental caching.

## 12. Per-node intelligence growth

A node may retain authorized local observations about failed semantic contracts, missing measurements, method applicability and repeated residuals. Candidate improvements include a better local method selector, a qualified measurement procedure and a narrower evidence adapter. Method generation, execution and verification remain separate responsibilities. No candidate is promoted solely because it reduces UNKNOWN responses.

## 13. Three-site growth

Site A retains verified partner mapping and task-level integration methods. Site B retains local evidence and qualified response methods. Site X is a logical authorized cooperation site for shared echo contracts and verified mappings. The fixture implements no persistence or shared storage; these are architectural responsibilities, not observed growth results.

## 14. Acceptance tests

| ID | Requirement | Coverage |
|---|---|---|
| AT01 | Complete positive echo | Executable |
| AT02 | Decisive negative echo | Executable |
| AT03 | Partial evidence | Executable |
| AT04 | Scoped unknown | Executable |
| AT05 | Authorization denial without evidence | Executable |
| AT06 | Semantic mismatch | Executable |
| AT07 | Deferred execution | Executable |
| AT08 | Unqualified evidence excluded | Executable |
| AT09 | Stale profile rejected | Executable |
| AT10 | Budget enforced | Executable |
| AT11 | Negative with missing evidence | Executable |
| AT12 | Scoped residual recall | Executable |
| AT13 | Evidence version recorded | Executable |
| AT14 | Field-level dependency-aware merge | Future |
| AT15 | Independent local method learning and regression | Future |

## 15. Research hypotheses and baselines

H1: Typed echo qualification reduces unsupported positive decisions compared with an untyped response interface under missing and incompatible evidence. H2: Scope-aware residual calling reduces repeated predicate work compared with full rescanning. H3: Local method learning reduces recurring unresolved residuals without increasing unsupported decisions. H3 is not tested by this fixture.

Use identical synthetic tasks, evidence, authorization and quality requirements across baselines. Record false acceptance, false rejection, unresolved coverage, cost vector and evidence lineage. Test noisy and changing profiles separately from the deterministic fixture.

## 16. Limitations and relay

No network, cryptographic authentication, concurrency, real measurements, full CCC encoding, differential tree, persistent learning or independent external verifier is implemented. The fixture's qualification flags are stipulated inputs. The coarse authorization policy rejects the entire request rather than returning an authorized subset; finer-grained policies require explicit disclosure rules. The code counts attempts rather than actual resource consumption.

## 17. Next experiment

EX-005 — Echo Integration, Grouping, and Residual Localization Lab should move from locally qualified echoes to caller-side integration. It should distinguish evidence count from echo count, identify shared evidence dependencies, handle conflicting and partial responses, and generate bounded directional recalling without treating confidence as truth.

**Engineering principle:** A node should respond with what it is qualified and authorized to establish, preserve what remains unknown, and grow its response intelligence only through verified changes.
