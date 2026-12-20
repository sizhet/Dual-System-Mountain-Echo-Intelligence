# EX-001 — Minimal Dual-System Mountain-Echo Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed reproducible laboratory exercise; synthetic fixture and reference implementation, not a completed benchmark.

## 1. Purpose

Establish the smallest useful cross-system Calling–Echoing–Grouping loop. Two independently governed systems use different localization perspectives. The caller learns how to activate the responder's existing intelligence rather than requiring the responder to solve the caller's entire problem. The experiment isolates structural interaction from neural model capability.

## 2. Research questions

- Can a published capability projection support caller-side perspective mapping without exposing the responder's internal index?
- Can qualified echoes distinguish contradiction from missing evidence?
- Can a directional residual trigger a narrower subsequent call?
- Under what repeated-task conditions does retaining a qualified mapping reduce discovery cost?

These are testable questions, not established comparative advantages.

## 3. Independent systems and responsibilities

System A is a procurement decision unit. It owns the objective, constraints, mapping selection, evidence integration and final decision. System B is a catalog unit. It owns its catalog, local localization methods, measurement semantics, access policy and echo qualification. Neither system owns the other's private structures.

A uses `budget_usd`, `portable_mass_kg`, and `runtime_hours`. B uses `price_cents`, `mass_g`, and `standard_runtime_min`. Runtime refers to the same stipulated test workload in this synthetic fixture; unit conversion alone would not establish that equivalence in a real deployment.

## 4. Synthetic fixture

| Product | price_cents | mass_g | standard_runtime_min |
|---|---:|---:|---:|
| P1 | 95000 | 1200 | 600 |
| P2 | 80000 | 1700 | 840 |
| P3 | 85000 | 1300 | null |

A seeks products costing at most USD 1000, weighing at most 1.4 kg and operating for at least 9 hours. All constraints are conjunctive. No purchase or external action is authorized.

The expected initial classification is P1 POSITIVE, P2 NEGATIVE, P3 UNKNOWN. Missing runtime is not zero and is not a contradiction. A later synthetic measurement of 660 minutes for P3 is a new evidence version, not an inferred value.

## 5. Intelligence Handshaking Profile (IHP)

```json
{
  "system_id": "B.catalog",
  "profile_version": 1,
  "perspectives": [
    {"id":"price_cents", "unit":"USD_cent", "operators":["le"]},
    {"id":"mass_g", "unit":"g", "operators":["le"]},
    {"id":"standard_runtime_min", "unit":"min", "operators":["ge"], "context":"fixture-workload-v1"}
  ],
  "capabilities":["evaluate_constraints", "lookup_runtime"],
  "permissions":["read_fixture", "return_qualified_echo"],
  "dataset_version":1
}
```

The profile is an interaction-ready projection, not a dump of B's internal intelligence. A must select and qualify mappings against the task; B must validate incoming driver fields and permissions. Physical conversion may be delegated, but task-level mapping responsibility remains with A.

## 6. Seed and qualified calling driver

The seed includes objective, constraints, measurement context and read-only authorization. A constructs a driver only after checking profile compatibility.

```json
{
  "call_id":"call-001", "profile_version":1,
  "method":"evaluate_constraints",
  "constraints":{"price_cents":{"le":100000},"mass_g":{"le":1400},"standard_runtime_min":{"ge":540}},
  "context":"fixture-workload-v1", "max_nodes":3,
  "permission":"read_fixture"
}
```

The driver is a structured activation of B's intelligence, not a copy of A's entire problem. Reject unsupported operators, incompatible measurement context and unauthorized methods before execution.

## 7. Echo semantics and grouping

For each product, evaluate known constraints. A known violation yields NEGATIVE even if another field is missing. If no violation exists but a required field is missing, return UNKNOWN. Otherwise return POSITIVE. Each echo includes product ID, evidence version, failed constraints and missing constraints. A groups by status without counting repeated echoes as independent evidence.

The broader DSMEI protocol also permits PARTIAL, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. This minimal fixture exercises three result statuses and rejects invalid calls explicitly; it does not implement the full protocol.

## 8. Directional residual and adaptive recalling

P3 generates a residual `(P3, standard_runtime_min, missing_evidence)`. A issues a targeted lookup rather than repeating the entire catalog search. If B has no measurement, the result remains UNKNOWN and A stops or defers. For the second fixture state, B receives an externally stipulated measurement of 660 minutes and increments its evidence version. A re-evaluates only P3, preserving unaffected qualified results where their dependencies remain valid.

## 9. Reference flow

```mermaid
flowchart TD
 A[System A seed] --> H[Read B capability profile]
 H --> M[Caller-side mapping qualification]
 M --> D[Structured calling driver]
 D --> B[System B local evaluation]
 B --> E[Qualified echoes]
 E --> G[System A grouping]
 G --> R{Actionable residual?}
 R -->|Yes and budget remains| T[Targeted recall]
 T --> B
 R -->|No or exhausted| S[Stop with explicit status]
 G --> Q[Qualify reusable mapping]
```

## 10. Executable reference implementation

Save the following as `lab.py` and run `python3 lab.py`. Python 3 standard library only. This is a deliberately small in-process simulation, not a network service or a differential-tree implementation.

```python
from copy import deepcopy
from decimal import Decimal

PROFILE = {"version": 1, "context": "fixture-workload-v1",
           "fields": {"price_cents": "le", "mass_g": "le",
                      "standard_runtime_min": "ge"}}
ROWS = {"P1": [95000, 1200, 600], "P2": [80000, 1700, 840],
        "P3": [85000, 1300, None]}
FIELDS = tuple(PROFILE["fields"])
SEED = {"budget_usd": "1000", "portable_mass_kg": "1.4",
        "runtime_hours": "9", "context": "fixture-workload-v1"}


def map_seed(seed, profile):
    if seed["context"] != profile["context"]:
        raise ValueError("NOT_UNDERSTOOD: context mismatch")
    if profile["fields"] != PROFILE["fields"]:
        raise ValueError("NOT_UNDERSTOOD: incompatible profile")
    values = [Decimal(seed["budget_usd"]) * 100,
              Decimal(seed["portable_mass_kg"]) * 1000,
              Decimal(seed["runtime_hours"]) * 60]
    return {"profile_version": profile["version"],
            "context": seed["context"], "permission": "read_fixture",
            "limits": dict(zip(FIELDS, values))}


class Catalog:
    def __init__(self):
        self.rows = deepcopy(ROWS)
        self.versions = dict.fromkeys(self.rows, 1)
        self.calls = self.checks = 0

    def evaluate(self, driver, ids=None):
        if driver.get("permission") != "read_fixture":
            raise PermissionError("NOT_AUTHORIZED")
        if (driver["profile_version"] != PROFILE["version"] or
                driver["context"] != PROFILE["context"] or
                set(driver["limits"]) != set(FIELDS)):
            raise ValueError("NOT_UNDERSTOOD")
        ids = list(self.rows if ids is None else ids)
        if len(ids) > 3 or len(set(ids)) != len(ids):
            raise ValueError("node budget or duplicate IDs")
        self.calls += 1
        echoes = []
        for pid in ids:
            failed, missing = [], []
            for field, value in zip(FIELDS, self.rows[pid]):
                self.checks += 1
                limit = driver["limits"][field]
                if value is None:
                    missing.append(field)
                elif (value > limit if PROFILE["fields"][field] == "le"
                      else value < limit):
                    failed.append(field)
            status = "NEGATIVE" if failed else ("UNKNOWN" if missing else "POSITIVE")
            echoes.append(dict(id=pid, status=status, failed=failed,
                               missing=missing, version=self.versions[pid]))
        return echoes

    def publish_measurement(self, pid, minutes):
        # Synthetic fixture event, not an inference or a caller write.
        self.rows[pid][2] = minutes
        self.versions[pid] += 1


def group(echoes):
    return {s: sorted(e["id"] for e in echoes if e["status"] == s)
            for s in ("POSITIVE", "NEGATIVE", "UNKNOWN")}


if __name__ == "__main__":
    b = Catalog()
    driver = map_seed(SEED, PROFILE)
    initial = b.evaluate(driver)
    assert group(initial) == {"POSITIVE": ["P1"], "NEGATIVE": ["P2"],
                              "UNKNOWN": ["P3"]}
    print("Initial:", group(initial))
    residual = [e["id"] for e in initial if e["status"] == "UNKNOWN"]
    assert residual == ["P3"]
    b.publish_measurement("P3", 660)
    updated = {e["id"]: e for e in initial}
    for e in b.evaluate(driver, residual):
        updated[e["id"]] = e
    assert group(updated.values()) == {"POSITIVE": ["P1", "P3"],
                                       "NEGATIVE": ["P2"], "UNKNOWN": []}
    assert updated["P3"]["version"] == 2
    assert (b.calls, b.checks) == (2, 12)
    print("After recall:", group(updated.values()))
    print("Calls:", b.calls, "Predicate checks:", b.checks)
```

## 11. Expected trace

```text
Initial: {'POSITIVE': ['P1'], 'NEGATIVE': ['P2'], 'UNKNOWN': ['P3']}
After recall: {'POSITIVE': ['P1', 'P3'], 'NEGATIVE': ['P2'], 'UNKNOWN': []}
Calls: 2 Predicate checks: 12
```

The targeted recall evaluates three predicates on one product instead of nine on the entire catalog. These are deterministic operation counts, not measured latency or evidence of general scalability.

## 12. Baselines and computational economy

| Strategy | Initial checks | Update checks | Total |
|---|---:|---:|---:|
| Full scan + full rescan | 9 | 9 | 18 |
| Full scan + targeted recall | 9 | 3 | 12 |

Both strategies must return the same final classification. This comparison excludes profile discovery, mapping qualification, network and maintenance costs. A fairer benchmark should include a conventional indexed incremental baseline, which may achieve the same savings. No unique DSMEI advantage follows from this toy comparison.

For repeated compatible tasks compare cold discovery against direct reuse of a retained mapping. Let D be discovery and qualification cost, R the per-use mapping reuse cost, M maintenance cost and N the number of uses. Compare N*D against D + N*R + M under identical quality constraints. Measure these costs separately; do not assume reuse wins for small N. The reference code does not implement a persistent mapping cache.

## 13. Three-site intelligence growth

- **A:** retain a candidate mapping and a task-scoped residual-recall method after independent qualification.
- **B:** retain its local measurement evidence and qualified lookup capability under its own policy.
- **X:** optionally retain an authorized shared mapping contract and cooperation trace; X is a logical site, not a required centralized server.

The fixture demonstrates where growth could occur. Persistent learning, shared registries and automated promotion are deliberately outside the reference code.

## 14. Acceptance tests

| ID | Test | Expected outcome |
|---|---|---|
| AT-01 | Initial fixture | P1 positive, P2 negative, P3 unknown |
| AT-02 | Exact threshold values | Inclusive operators accept equality |
| AT-03 | Missing runtime plus known violation | NEGATIVE with missing field preserved |
| AT-04 | Incompatible workload | Reject mapping |
| AT-05 | Unsupported profile field | Reject mapping |
| AT-06 | Unauthorized driver | Reject before evaluation |
| AT-07 | Stale profile version | Reject driver |
| AT-08 | Duplicate or excessive node IDs | Reject call |
| AT-09 | No new runtime evidence | P3 remains UNKNOWN |
| AT-10 | New P3 measurement | P3 positive, evidence version increments |
| AT-11 | Targeted versus full rescan | Equal final classifications |
| AT-12 | Cost instrumentation | 12 versus 18 predicate checks |
| AT-13 | Repeated echo | No additional independent evidence |
| AT-14 | Mapping dependency changes | Invalidate retained mapping before reuse |
| AT-15 | Recall budget exhausted | Stop with unresolved residual |

AT-13–15 require additional harness or persistence logic. All tests beyond the embedded assertions are proposed extensions; record actual results separately.

## 15. Controlled extensions

Introduce a small differential tree over B's localization perspectives; compare against linear scan and conventional indexes. Add an alternative catalog with different semantics, a profile delta, and a qualified caller-side mapping cache. Then test whether adaptive dispatch can choose direct calling when qualified and bounded Mountain-Echo when uncertain. Separate method generation, execution and verification. Preserve a held-out fixture to test transfer rather than memorization.

## 16. Specification alignment and boundaries

This lab exercises the reference architecture, independent system model, seed/driver distinction, IHP, caller-side mapping, echo qualification, grouping and residual localization. It illustrates the three-site growth and integrated validation principles without implementing their full lifecycle. SPEC-001 through SPEC-010 and SPEC-018 provide the relevant proposed contracts. DISC-008 supplies the caller-side responsibility amendment.

No claim is made that this exercise establishes autonomous method learning, emergent language, production interoperability or asymptotic search advantages. Authentication, concurrency, durable audit, real authorization and distributed failure handling require additional engineering.

## 17. Relay direction

Proceed to a focused caller-side perspective mapping and intelligence handshaking lab. Introduce non-isomorphic perspectives, semantic incompatibility, profile version changes and explicit mapping qualification. Keep the same small fixture where possible to isolate the effect of each structural extension.

**Principle:** Direct Calling When Qualified; Mountain-Echo When Uncertain; Stop or Defer When Further Calling Is Not Justified.
