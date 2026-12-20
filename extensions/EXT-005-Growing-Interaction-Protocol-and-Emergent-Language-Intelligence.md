# EXT-005 — Growing Interaction Protocol and Emergent Language Intelligence

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Research extension; proposed architecture and bounded executable illustration, not a validated general language-learning system.

## 1. Abstract

Language can mediate intelligence, but intelligence interaction can also generate pressure for language growth. This extension investigates a recursive relationship between qualified cross-system interaction, semantic residual localization, vocabulary differentiation, protocol evolution, and method learning. Independent systems need not share their entire internal representations. They need sufficiently qualified interaction contracts for the responsibilities they intend to coordinate. We propose a stable protocol skeleton with independently evolving semantic and cooperation layers, supported by caller-side perspective mapping, Intelligence Handshaking Profiles (IHP), explicit–implicit co-growth, and dependency-aware qualification. The objective is not unrestricted protocol mutation but economical, evidence-based growth of interoperable intelligence.

## 2. Research position and boundaries

DSMEI studies qualified interaction among independent systems. LMSI studies language-mediated structural intelligence and Language Scaling. SISL studies reusable secondary intelligence structures; MET (Method Evolution and Transfer) studies method generation, execution, and verification; BUSI studies growing partner, cooperation, and organization intelligence. This extension connects these responsibilities without absorbing them into a single monolithic architecture.

The hypothesis that human language may have grown through repeated calling, responding, grouping, and differentiation is a biomimetic inspiration, not a demonstrated account of human language origins. Emergence in a digital experiment must likewise be distinguished from vocabulary manually assigned by an experiment designer. A pre-language experiment still requires a bootstrap channel, framing, observable responses, and some shared interaction conventions. It is not communication from absolute semantic nothingness.

## 3. Stable skeleton and growing layers

| Layer | Responsibility | Evolution policy |
|---|---|---|
| L0 | Transport, identity and delivery | Stable, independently versioned |
| L1 | Envelope, correlation, provenance and budgets | Backward-compatible extensions preferred |
| L2 | Interaction primitives | Explicit negotiation of new operations |
| L3 | Perspective semantics, vocabulary and composition | Residual-driven candidate growth |
| L4 | Cooperation methods and calling paths | Independent method qualification |
| L5 | Governance across all layers | Explicit authority; no self-granted permissions |

The skeleton is stable relative to a negotiated protocol version, not immutable. A semantic extension should not require transport replacement. A transport upgrade does not establish semantic equivalence. Governance is cross-cutting rather than merely a final processing stage.

A minimum envelope carries sender, receiver, correlation ID, parent call, operation, contract ID and version, payload type, evidence references, budget and authorization reference. An authorization reference is not itself proof of authority. Production implementations must authenticate identities and validate grants independently.

## 4. Interaction-driven language growth

| Stage | Candidate capability | Qualification requirement |
|---|---|---|
| G0 | Bootstrap interaction | Correlated observable responses |
| G1 | Symbol–response association | Discriminating observations |
| G2 | Shared semantic qualification | Scope, units, conditions and counterexamples |
| G3 | Growing vocabulary | Versioned distinctions and authorized retention |
| G4 | Compositional language | Joint semantics and composition tests |
| G5 | Method and meta-language | Qualified method references and evolution contracts |

These are capability stages, not a mandatory chronological ladder. Systems may begin with established language, regress to clarification when a contract changes, or use several stages simultaneously. A symbol associated with a successful response is only a candidate meaning until competing interpretations have been tested.

## 5. Semantic residuals as growth seeds

Let a caller's task contract be Q, a received interpretation be I, and qualified observations be E. Define a structured residual R(Q,I,E) as the unresolved distinctions relevant to Q. This is a typed record, not necessarily a numerical subtraction. It may identify missing evidence, incompatible scope, unit ambiguity, unsupported composition, stale versions, or authorization restrictions.

A residual-driven loop is:

1. Call using the best currently qualified contract.
2. Admit and group echoes by correlation, scope and evidence roots.
3. Localize the smallest task-relevant unresolved distinction.
4. Generate candidate interpretations or vocabulary extensions.
5. Select a discriminating probe within the authorized budget.
6. Execute and independently verify the candidate.
7. Retain only qualified and authorized semantic assets; otherwise defer or reject.

Silence is not negative evidence. A denied probe is not a failed semantic hypothesis. If all affordable probes leave two meanings observationally equivalent, retain the ambiguity rather than manufacture consensus.

## 6. Handshaking and three-site growth

The responder publishes an interaction-ready projection of its capabilities, not its entire private intelligence. The caller owns task-level perspective selection and qualification of how the responder is used; translation computation may be delegated. Both sides verify the interaction within their responsibilities.

The caller learns partner-specific mappings and calling methods. The responder learns local response methods and maintains its own profile. A logical shared site retains mutually authorized vocabulary, mapping contracts and cooperation methods. Shared does not imply centralized storage or unrestricted access.

An IHP delta should distinguish a changed value, changed meaning, changed capability, changed permission, and changed transport compatibility. Only relevant dependent assets should be invalidated. A new profile is a claim about capability, not independent evidence that the capability works.

## 7. UTN-based growing lexicon

A candidate lexicon entry includes namespace, stable identity, version, human-readable aliases, type, semantic scope, unit, applicability, composition rules, evidence roots, owner, grants, dependencies and lifecycle state. UTN (Universal Type and Name) supports localization and reference stability; names alone cannot establish semantic equivalence.

Two systems may use the same name for different meanings, or different names for equivalent task-qualified meanings. A qualified mapping must record direction and scope. Splitting an ambiguous term into two distinct terms can be preferable to adding another synonym. Merging terms requires evidence that distinctions are unnecessary for the declared scope, not merely similar embeddings.

Example: `mass` may refer to device mass, travel mass or shipment mass. A travel-mass contract may require device plus charger, excluding packaging. A shipment-mass contract may include packaging. The shared unit gram does not resolve the semantic distinction.

## 8. Language Scaling as interaction capability scaling

Language Scaling is investigated here as growth in the range of intelligence responsibilities that systems can activate and coordinate through qualified language. Vocabulary size, token throughput and model parameter count are not sufficient metrics. Candidate measures include qualified task coverage, ambiguity resolution rate, cost per resolved semantic residual, transfer success on held-out scopes, composition correctness and maintenance cost under semantic drift.

A smaller lexicon with reliable composition may outperform a larger lexicon with ambiguous contracts. Language can activate local intelligence without transferring all underlying methods or data. This potential advantage depends on available capabilities, semantic qualification, communication cost and permissions.

## 9. Explicit–implicit co-growth

Four flows connect explicit contracts and learned models:

| Flow | Responsibility |
|---|---|
| F1 | Distill qualified interaction histories into an implicit model |
| F2 | Extract explicit candidate mappings or composition methods from a model |
| F3 | Use explicit contracts and tests to qualify model proposals |
| F4 | Use model proposals to guide local explicit vocabulary differentiation |

Online explicit structures can dispatch qualified mappings and maintain local deltas. Offline ANN/Transformer learning may rank candidate interpretations or generate probes. Neither model confidence nor agreement between models trained on the same evidence establishes independent qualification. Fast local growth and slow global learning are candidate complementary engineering regimes, not fixed requirements.

## 10. Protocol method learning and composition

Separate a protocol message instance from a method that generates, interprets or validates a class of messages. A successful exchange is evidence for a candidate method, not automatic permission to retain it. MET separates generation, execution and verification. FIU can encapsulate qualified cooperation paths behind explicit contracts, but encapsulation cannot hide relevant uncertainty, resource costs or dependencies.

Mother–child methods may inherit stable envelope handling while replacing a semantic adapter. Inheritance of structure does not imply inheritance of qualification. Method lineage records origin; executable dependency graphs determine invalidation. Composite semantic contracts require independent checks for scope, information loss, correlation, authority and termination.

## 11. Bounded executable illustration

The following standard-library Python experiment simulates a caller trying to distinguish two meanings of an opaque symbol. Candidate meanings and probes are human-designed. The responder oracle is separate from the candidate functions, but both are synthetic fixtures in the same process. The experiment does not demonstrate autonomous language emergence.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Item:
    device: int
    charger: int | None

items = {'P1': Item(1200, 0), 'P2': Item(1300, 400),
         'H1': Item(900, 600), 'H2': Item(1400, 0),
         'H3': Item(1200, None)}

# Simulated responder observations; not derived from candidate functions.
observed = {'P1': 1200, 'P2': 1700, 'H1': 1500,
            'H2': 1400, 'H3': None}

candidates = {
    'device': lambda x: x.device,
    'travel': lambda x: None if x.charger is None else x.device + x.charger,
}

def narrow(names, subject):
    value = observed[subject]
    if value is None:
        return set(names)  # missing evidence does not eliminate a meaning
    return {n for n in names if candidates[n](items[subject]) == value}

remaining = narrow(candidates, 'P1')
assert remaining == {'device', 'travel'}
assert narrow(remaining, 'H3') == remaining
remaining = narrow(remaining, 'P2')
assert remaining == {'travel'}

# Independent held-out fixture checks, not unseen semantic classes.
for subject in ('H1', 'H2', 'H3'):
    assert candidates['travel'](items[subject]) == observed[subject]

def decision(value):
    return 'UNKNOWN' if value is None else ('PASS' if value <= 1400 else 'FAIL')

assert [decision(observed[k]) for k in ('H1','H2','H3')] == ['FAIL','PASS','UNKNOWN']
assert decision(candidates['device'](items['H1'])) == 'PASS'  # semantic trap

@dataclass(frozen=True)
class Mapping:
    meaning: str
    version: int
    qualified: bool

# Retention and execution grants are deliberately distinct.
def retain(mapping, grant):
    return mapping if grant and mapping.qualified else None

def call(mapping, subject, current_version, execute_grant):
    if not execute_grant:
        return 'BLOCKED'
    if mapping is None or not mapping.qualified:
        return 'UNQUALIFIED'
    if mapping.version != current_version:
        return 'STALE'
    return decision(candidates[mapping.meaning](items[subject]))

m = Mapping('travel', 1, True)  # qualification simulated after fixture tests
assert retain(m, False) is None
assert retain(Mapping('device', 1, False), True) is None
registry = retain(m, True)
assert call(registry, 'H1', 1, True) == 'FAIL'
assert call(registry, 'H2', 1, True) == 'PASS'
assert call(registry, 'H3', 1, True) == 'UNKNOWN'
assert call(registry, 'H2', 2, True) == 'STALE'
assert call(registry, 'H2', 1, False) == 'BLOCKED'

# Dependency reachability: a semantic delta need not invalidate price.
dependencies = {'mass-contract': {'mass-mapping'},
                'mass-mapping': {'travel-method'},
                'price-contract': {'price-method'}}
def affected(root):
    seen, pending = set(), [root]
    while pending:
        node = pending.pop()
        for child in dependencies.get(node, set()):
            if child not in seen:
                seen.add(child)
                pending.append(child)
    return seen
assert affected('mass-contract') == {'mass-mapping','travel-method'}
assert 'price-method' not in affected('mass-contract')
print('Candidate meanings: 2 -> 2 -> 1')
print('Held-out decisions: FAIL / PASS / UNKNOWN')
print('Semantic delta: 2 dependent assets affected; price unaffected')
print('EXT-005: all assertions passed')
```

The discovery observations require four candidate comparisons (two per informative probe). Three held-out fixture checks follow. These are operation counts for a tiny deterministic illustration, not runtime measurements or evidence of generalization to novel meanings. A conventional schema adapter can achieve the same final decisions with a preconfigured mapping. The dependency example computes reachability, not actual registry-wide mutation.

## 12. Research benchmark and falsification

| Hypothesis | Strong baseline | Falsification condition |
|---|---|---|
| H1: Residual-driven probes improve semantic discovery economy | Active learning with identical candidate set | No cost or resolution improvement |
| H2: Qualified vocabulary reduces semantic false acceptance | Versioned ontology/schema adapter | Equal or higher error at matched coverage |
| H3: Dependency-aware evolution reduces maintenance | Incremental dependency engine | No reduction at equal correctness |
| H4: Hybrid ranking improves candidate discovery | Neural retrieval and explicit search | No gain under matched verification budget |
| H5: Compositional language improves qualified task coverage | Typed workflow and grammar systems | No gain after composition costs |
| H6: Retained cooperation language improves lifecycle economy | Cached negotiated contracts | Nonpositive net benefit at realistic reuse |

Use separate discovery, qualification and held-out partitions, including unseen semantic classes and changed profiles. Record false acceptance, false rejection, abstention, probe cost, bytes, latency, training cost, verification cost and recovery cost. Compare methods under equal access to evidence and authority. Report uncertainty across independent runs where stochastic learning is involved.

## 13. Computational economy and MTE

For N future uses, discovery cost d per use, retained-contract lookup and validation cost h, build and qualification cost B, and maintenance and recovery cost M, the conditional net benefit is N(d-h)-B-M. Positive benefit requires d>h and sufficient reuse when costs are nonnegative. Safety and semantic correctness are hard gates, not quantities that can be traded away for savings.

Minimal Threshold Evolution (MTE) motivates choosing the smallest justified change: clarify an existing term, repair a mapping, split a semantic scope, reuse a qualified adapter, generate a new method, or defer. It does not guarantee globally minimal cost. Simplification and retirement are as important as vocabulary proliferation.

## 14. Governance and failure modes

Protocol evolution must not grant itself new privileges. Separate execution, disclosure, retention, training and transfer permissions. Candidate semantic updates should be isolated until qualified; participants must negotiate compatibility before activation. Stale or revoked mappings must not silently fall back to a different meaning. Rollback of a registry cannot undo external side effects.

Important failure modes include semantic alias collisions, correlated evidence mistaken for independent confirmation, overfitting to a small probe set, version skew, unauthorized disclosure through probes, unbounded clarification loops, and composite contracts that hide resource or authority constraints. Use bounded budgets, provenance checks, explicit unknown states, and independent verification. When a probe is not authorized, report the restriction rather than inventing an observation.

## 15. Open research relay and engineering roadmap

Phase 1: implement two independent processes with a fixed envelope, authenticated identity, explicit contracts and reproducible semantic probes. Exit gate: correct handling of ambiguity, missing evidence, stale versions and denied calls.

Phase 2: implement persistent lexicon and IHP delta management, versioned dependencies and qualified composition. Exit gate: incremental results agree with full requalification on controlled changes.

Phase 3: add learned candidate ranking and probe generation, with explicit verification and held-out semantic classes. Exit gate: measurable improvement over strong baselines at matched correctness and authority.

Phase 4: study multi-system vocabulary negotiation, cooperation-method learning and recursive protocol composition. Exit gate: independently qualified joint contracts, bounded resource usage and reproducible lifecycle measurements.

Open relay questions include how to discover genuinely new distinctions without predefined candidate meanings; how to quantify semantic loss beyond numerical intervals; how to maintain multiple local dialects without forcing global consensus; how to qualify learned composition; and how to prevent protocol growth from becoming uncontrolled organizational complexity.

Related repository interfaces: SPEC-012 (interaction-driven language growth), SPEC-014 (growing interaction protocol), EX-008 (semantic qualification), EX-010 (protocol evolution), EXT-002 (perspective translation), EXT-003 (calling drivers), and EXT-004 (calling paths). These are conceptual navigation references; this extension does not claim to have re-executed their experiments.

## 16. Conclusion

A growing interaction protocol should preserve independent intelligence while enabling progressively richer qualified cooperation. Language growth is valuable when it expands reliable intelligence interaction, not merely when it increases the number of symbols. The proposed architecture treats semantic residuals as growth seeds, qualified vocabulary as reusable intelligence, and protocol methods as independent learning objects.

**Preserve the bootstrap skeleton; differentiate meanings through evidence; qualify composition independently; evolve shared language only within authorized interaction.**

The executable illustration establishes only finite candidate discrimination, simple decision preservation, simulated authorization gates and dependency reachability. Autonomous vocabulary invention, neural learning, real networking, distributed negotiation and production-grade governance remain open research responsibilities.
