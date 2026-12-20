# EX-002 — Caller-Side Perspective Mapping and Intelligence Handshaking Lab

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Release:** v0.1.0  
**Status:** Synthetic, deterministic reference experiment; not a production interoperability benchmark.

## 1. Objective

Extend EX-001 from a known conversion contract to the discovery, qualification, retention and invalidation of caller-side mappings. The responder publishes qualified capabilities; the caller learns how to use them; both sides verify the interaction. The caller owns task-level perspective selection even when physical translation is delegated.

The experiment isolates structural intelligence without requiring an LLM, ANN, network service or shared internal database. It distinguishes representation conversion, semantic qualification and method selection.

## 2. Dependencies

- SPEC-004: Intelligence Handshaking Profile (IHP).
- SPEC-005: Caller-side perspective mapping and translation.
- SPEC-006–009: Driver, control plane, echo and integration.
- SPEC-014: Protocol evolution and interoperability.
- SPEC-015: Explicit–implicit co-growth (future extension).
- EX-001: Minimal dual-system Mountain-Echo lab.
- DISC-008: Caller-side perspective mapping and intelligence handshaking.

These are conceptual dependencies; exact repository links should be checked at release integration.

## 3. Independent systems

System A is a procurement caller. Its seed is budget <= USD 1000, travel mass <= 1.4 kg and measured light-office runtime >= 9 hours. Travel mass includes the supplied charger. Runtime is measured under the declared light-office protocol, not a manufacturer's maximum claim.

System B is a catalog responder. Its internal schema uses cents, grams, separate device and charger masses, and two runtime perspectives. B retains its catalog and executes the selected local method. A sees an authorized IHP projection, not B's internal index or full data.

| Subject | cents | device g | charger g | office min | advertised min |
|---|---:|---:|---:|---:|---:|
| P1 | 95000 | 1100 | 100 | 600 | 720 |
| P2 | 80000 | 1300 | 400 | 840 | 900 |
| P3 | 85000 | 1200 | 100 | unknown | 660 |

All values are synthetic. Advertised runtime must not substitute for missing measured runtime. A device-only mass conversion would incorrectly admit P2.

## 4. Handshaking projection

An IHP MUST identify the responder, profile revision, perspective identifiers, semantic definitions, units, applicable methods, evidence contract and authorization scope. The lab uses an in-process dictionary rather than a wire protocol. In production, authenticated identity, integrity, expiry and revocation must be checked independently.

| B perspective | Unit | Meaning |
|---|---|---|
| price | cent | total purchase price in USD cents |
| device_mass | g | device only |
| travel_mass | g | device plus supplied charger |
| office_runtime | min | measured light-office protocol v1 |
| advertised_runtime | min | manufacturer maximum claim |

A MUST NOT infer semantic equivalence from similar names or convertible units. Shared UTN identifiers assist discovery but do not establish equivalence without scope and definition checks.

## 5. Caller-side mapping tree

Use a small sequential differentiation tree, evaluated at A:

```mermaid
flowchart TD
 S[Caller requirement] --> T{Quantity type matches?}
 T -->|No| R[Reject candidate]
 T -->|Yes| M{Semantic definition matches?}
 M -->|No| R
 M -->|Yes| U{Unit conversion supported?}
 U -->|No| R
 U -->|Yes| Q{Method and authorization qualified?}
 Q -->|No| R
 Q -->|Yes| C[Retain scoped mapping candidate]
 C --> V[Verify boundary and outcome fixtures]
 V --> D[Qualified direct calling]
```

This is a minimal explicit dispatch tree, not a claim of a balanced or sublinear differential-tree index. Larger profile collections may use multi-perspective sequential differentiation and offline indexing; recall and maintenance costs must be measured.

## 6. Mapping contract

A mapping record contains caller perspective, responder perspective, conversion factor, semantic definition, method identifier, profile revision, authorization scope, verification evidence and status. Candidate generation and qualification are separate operations. A mapping qualified for office runtime v1 cannot silently transfer to a different workload.

Example logical record:

```json
{
  "caller_perspective": "runtime_h",
  "responder_perspective": "office_runtime",
  "factor": 60,
  "semantic": "measured_office_v1",
  "method": "filter_v1",
  "profile_revision": 1,
  "scope": "read_only",
  "status": "candidate"
}
```

The factor converts caller thresholds into responder units. Inclusive inequalities remain inclusive. Unknown values remain unknown. No mapping is qualified merely because it was proposed by a model.

## 7. Calling and echo contracts

A constructs a driver containing qualified target perspectives, converted thresholds, profile revision and method reference. B checks authorization, current revision, supported perspective and operator before executing locally. Each subject returns POSITIVE if all constraints pass, NEGATIVE if any known constraint fails, and UNKNOWN otherwise. The lab returns only subject identifiers, status and missing perspective identifiers, not raw catalog rows.

A missing measurement is a directional residual. It is not evidence of failure. NOT_AUTHORIZED and NOT_UNDERSTOOD are interaction failures distinct from subject-level NEGATIVE.

## 8. Executable reference experiment

Save the following block as `ex002.py` and run `python3 ex002.py`. Python 3 standard library only.

```python
from copy import deepcopy

ROWS = {
    'P1': (95000, 1100, 100, 600, 720),
    'P2': (80000, 1300, 400, 840, 900),
    'P3': (85000, 1200, 100, None, 660),
}
PROFILE = {
    'revision': 1, 'scope': 'read_only', 'method': 'filter_v1',
    'perspectives': {
        'price': ('money', 'total_usd', 'cent'),
        'device_mass': ('mass', 'device_only', 'g'),
        'travel_mass': ('mass', 'device_plus_charger', 'g'),
        'office_runtime': ('duration', 'measured_office_v1', 'min'),
        'advertised_runtime': ('duration', 'manufacturer_max', 'min'),
    },
}
SEED = [
    ('budget', 'money', 'total_usd', 'USD', '<=', 1000),
    ('mass', 'mass', 'device_plus_charger', 'kg', '<=', 1.4),
    ('runtime', 'duration', 'measured_office_v1', 'h', '>=', 9),
]
FACTORS = {('USD', 'cent'): 100, ('kg', 'g'): 1000, ('h', 'min'): 60}

def discover(profile, seed):
    candidates, checks = [], 0
    for name, kind, semantic, unit, op, threshold in seed:
        matches = []
        for target, (k, s, u) in profile['perspectives'].items():
            checks += 1
            if k == kind and s == semantic and (unit, u) in FACTORS:
                matches.append((target, FACTORS[unit, u]))
        if len(matches) != 1:
            raise ValueError('unresolved mapping: ' + name)
        target, factor = matches[0]
        candidates.append((name, target, factor, op, threshold))
    return candidates, checks

def qualify(profile, candidates):
    if profile['scope'] != 'read_only' or profile['method'] != 'filter_v1':
        raise PermissionError('unsupported contract')
    # Independently specified fixture oracle, not derived from discovery.
    expected = [('budget', 'price', 100, '<=', 1000),
                ('mass', 'travel_mass', 1000, '<=', 1.4),
                ('runtime', 'office_runtime', 60, '>=', 9)]
    if candidates != expected:
        raise ValueError('fixture qualification failed')
    return {'revision': profile['revision'], 'method': profile['method'],
            'scope': profile['scope'], 'mappings': tuple(candidates)}

def driver(cache, profile):
    if any(cache[k] != profile[k] for k in ('revision', 'method', 'scope')):
        raise ValueError('stale mapping')
    return {'revision': cache['revision'], 'method': cache['method'],
            'scope': cache['scope'], 'predicates': [
                (target, op, round(factor * threshold, 9))
                for _, target, factor, op, threshold in cache['mappings']]}

def echo(d, profile, rows):
    if d['scope'] != 'read_only' or profile['scope'] != 'read_only':
        raise PermissionError('NOT_AUTHORIZED')
    if d['revision'] != profile['revision'] or d['method'] != profile['method']:
        raise ValueError('NOT_UNDERSTOOD: stale contract')
    if any(t not in profile['perspectives'] or op not in ('<=', '>=')
           for t, op, _ in d['predicates']):
        raise ValueError('NOT_UNDERSTOOD: predicate')
    result = {}
    for subject, (price, device, charger, office, advertised) in rows.items():
        local = dict(price=price, device_mass=device, travel_mass=device+charger,
                     office_runtime=office, advertised_runtime=advertised)
        missing, failed = [], False
        for target, op, limit in d['predicates']:
            value = local[target]
            if value is None:
                missing.append(target)
            elif not (value <= limit if op == '<=' else value >= limit):
                failed = True
        result[subject] = ('NEGATIVE' if failed else 'UNKNOWN' if missing
                           else 'POSITIVE', missing)
    return result

candidates, checks = discover(PROFILE, SEED)
cache = qualify(PROFILE, candidates)
d = driver(cache, PROFILE)
assert d['predicates'] == [('price', '<=', 100000),
                           ('travel_mass', '<=', 1400),
                           ('office_runtime', '>=', 540)]
result = echo(d, PROFILE, ROWS)
assert result == {'P1': ('POSITIVE', []), 'P2': ('NEGATIVE', []),
                  'P3': ('UNKNOWN', ['office_runtime'])}
assert checks == 15
# Reuse: no new candidate enumeration under the unchanged contract.
assert echo(driver(cache, PROFILE), PROFILE, ROWS) == result
# Inclusive boundaries.
assert echo(d, PROFILE, {'edge': (100000, 1300, 100, 540, None)})['edge'][0] == 'POSITIVE'
# Known failure dominates missing evidence.
assert echo(d, PROFILE, {'edge': (100001, 1300, 100, None, 900)})['edge'][0] == 'NEGATIVE'
# Evidence delta: target only the unresolved subject.
updated = dict(ROWS, P3=(85000, 1200, 100, 660, 660))
assert echo(d, PROFILE, {'P3': updated['P3']})['P3'] == ('POSITIVE', [])
# Semantic profile delta: invalidate rather than reuse stale mapping.
new_profile = deepcopy(PROFILE)
new_profile['revision'] = 2
new_profile['perspectives']['office_runtime'] = ('duration', 'measured_heavy_v2', 'min')
try:
    driver(cache, new_profile)
except ValueError:
    pass
else:
    raise AssertionError('stale mapping accepted')
try:
    discover(new_profile, SEED)
except ValueError:
    pass
else:
    raise AssertionError('incompatible semantic accepted')
print('Initial echoes:', result)
print('Discovery candidate checks:', checks)
print('All embedded assertions passed.')
```

## 9. Expected experiment trace

1. A reads B's IHP revision 1.
2. A evaluates 15 requirement–perspective pairs and retains three candidate mappings.
3. The independent fixture oracle qualifies the mappings for this seed and profile.
4. A issues the converted driver; B computes echoes in situ.
5. P1 qualifies, P2 fails travel mass, P3 remains unknown.
6. A reuses the mapping under the unchanged profile without candidate enumeration.
7. New measured evidence resolves P3 through a targeted call.
8. A profile delta changes the runtime workload; the old mapping becomes invalid and rediscovery fails safely.

The fixture oracle is deliberately narrow. It is not a general semantic verifier, and its use does not establish correctness for arbitrary profiles.

## 10. Direct calling versus exploratory Mountain-Echo

The first interaction explores the authorized profile and qualifies a mapping. Later calls can directly use that mapping when its dependencies remain valid. If no qualified mapping exists, the control plane may request clarification, explore alternative authorized perspectives, defer or stop. It must not replace an unavailable measured perspective with a convenient advertised one.

The lab enumerates profile candidates locally; it does not simulate network fan-out or distributed grouping. A full Mountain-Echo implementation would additionally budget remote calls and group qualified responses.

## 11. Partner intelligence and three-site growth

| Site | Retained intelligence | Authority |
|---|---|---|
| A | qualified mapping, applicability, interaction outcomes | caller |
| B | local methods, measurements, profile revisions | responder |
| X | mutually authorized cooperation contract and test fixtures | participating owners |

X is a logical shared site, not a mandatory centralized database. A self-described capability is not equivalent to a verified cooperation history. The in-memory cache demonstrates retention mechanics only; persistent partner learning and cross-site sharing are not implemented.

## 12. Delta and dependency maintenance

A profile revision is a conservative invalidation key. The prototype invalidates the whole mapping cache when it changes. A production dependency index could identify affected mapping edges by semantic identifier, method version, authorization and evidence contract. Unaffected mappings may be retained only after dependency compatibility is established. A measurement delta does not necessarily invalidate the mapping itself.

## 13. Computational economy

For N identical authorized interactions, repeated enumeration requires 15N candidate checks, while cached dispatch requires 15 initial candidate checks plus N validity checks (different operation types). For N=10, enumeration counts are 150 versus 15; this is a 90% reduction in enumeration only, not total execution cost or latency. Include profile exchange, qualification, cache lookup, invalidation, local execution and maintenance in a full benchmark.

Compare static adapters, schema matching, conventional cached mappings and DSMEI under equal correctness and authorization constraints. A conventional cache may reproduce the same saving. The research question is whether residual-driven mapping discovery and qualified cooperation learning improve adaptation under changing semantics.

## 14. Acceptance tests

| ID | Criterion | Coverage |
|---|---|---|
| AT01 | Discover three correct mappings | embedded |
| AT02 | Reject device-only mass substitution | embedded |
| AT03 | Reject advertised runtime substitution | embedded |
| AT04 | Convert all thresholds correctly | embedded |
| AT05 | Distinguish positive, negative, unknown | embedded |
| AT06 | Preserve inclusive boundaries | embedded |
| AT07 | Known failure dominates unknown | embedded |
| AT08 | Reuse unchanged qualified mapping | embedded |
| AT09 | Target evidence update | embedded |
| AT10 | Invalidate stale profile | embedded |
| AT11 | Reject incompatible semantic revision | embedded |
| AT12 | Reject unauthorized calls | additional test required |
| AT13 | Detect ambiguous mappings | additional test required |
| AT14 | Verify profile authenticity and revocation | integration required |
| AT15 | Persist and selectively invalidate dependency graph | integration required |

## 15. Research hypotheses and controls

H1: Semantic qualification reduces false admissions relative to unit-only mapping. Test with device-only and advertised-runtime distractors, then expand to held-out semantic variations.

H2: Caller-side retention reduces repeated discovery work under stable contracts. Compare against a conventional cached adapter, including validation and maintenance costs.

H3: Dependency-aware invalidation improves reuse under sparse profile changes without increasing stale admissions. Compare full revision invalidation with selective invalidation under identical mutation traces.

All hypotheses beyond the deterministic fixture remain unvalidated. Separate mapping generation, execution and verification datasets; do not count agreement between dependent models as independent evidence.

## 16. Extension path

Introduce multiple responders, ambiguous perspective candidates, missing profiles, typed residuals, explicit differential-tree indexing, and bounded exploratory calls. Later introduce an offline ANN/Transformer to propose mappings while explicit qualification remains mandatory. Use qualified outcome-linked experience for bidirectional distillation; do not train solely on prior caller decisions. Keep partner intelligence ownership at the caller and responder profile ownership at the responder.

## 17. Conclusion

Digital handshaking is not merely connectivity. It provides an authorized structural projection from which a caller can learn how to activate another system's intelligence. The minimum useful growth loop is discover, qualify, execute, verify, retain, reuse and invalidate. This lab demonstrates that loop on a narrow synthetic contract and leaves general semantic learning, distributed interaction and comparative advantage open for controlled experiments.
