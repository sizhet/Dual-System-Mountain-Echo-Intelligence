# EXT-010 — Echo Integration, Scoring Trees and Uncertainty-Aware Intelligence

**Research home:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Status:** Research extension; proposed architecture and executable synthetic laboratory  
**Related interfaces:** SPEC-009, EXT-004, EXT-008, EXT-009; SISL, GRMI, RDI, NCII, MET and BUSI.

## Abstract

Mountain-Echo interaction produces responses from independently organized systems, but independence of systems does not imply independence of their evidence. This extension proposes a secondary intelligence structure for qualifying, differentiating, integrating and learning from echoes. It separates hard decision contracts from soft preference scoring, structural evidence overlap from statistical covariance, and unresolved residuals from negative evidence. A small executable laboratory illustrates provenance deduplication, three-valued decision composition, covariance-aware linear estimation and budgeted residual recalling. The proposed architecture is not a validated general-purpose uncertainty engine.

## 1. From multiple echoes to qualified collective intelligence

A caller may receive many echoes concerning one subject. Some repeat an observation, some transform it, some introduce new measurements, and others express incompatible perspectives. Counting them as votes can amplify a single error. The responsibility of integration is therefore not merely aggregation but the production of a qualified decision and an explicit account of what remains unresolved.

The proposed pipeline is:

```text
Qualified calling contract
  -> Echo admission and correlation
  -> Subject / perspective / semantic localization
  -> Evidence lineage and Two-Ways CCC differentiation
  -> Conflict and dependency localization
  -> Hard qualification gates
  -> Scoring Tree and uncertainty propagation
  -> Decision + evidence + residual
  -> Budgeted adaptive recalling
  -> Verified method learning and retention
```

A decision can terminate without resolving every residual. Conversely, exhausting the budget does not establish a negative decision. A qualified direct call remains preferable when discovery is unnecessary.

## 2. Echo contracts and admission

Represent an echo logically as `(id, call, subject, perspective, contract_version, source, roots, observation_version, value, status, uncertainty, authority, timestamp)`. Roots identify underlying observations rather than merely the systems that transmitted them. An implementation must also bind evidence to its measurement conditions, units and validity interval.

Admission checks correlation, subject identity, semantic compatibility, authorization, freshness and response qualification. A rejected echo must not enter the decision as a negative observation. The rejection itself may be recorded as a governance or semantic residual, subject to retention authority.

The seven interaction statuses POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED are not interchangeable with predicate truth values. A positive response may contain a measurement that fails the caller's threshold. A deferred response supplies no measurement. Silence is not negative evidence.

## 3. Two-Ways CCC and evidence differentiation

For two qualified evidence collections A and B, a minimal set-based illustration identifies common roots `A ∩ B`, A-only roots `A \\ B`, and B-only roots `B \\ A`. These directional differences provide seeds for additional investigation. This illustration is not a complete formalization of Two-Ways CCC.

Common roots prevent repeated counting of the same observation. Distinct roots, however, may still share a calibration error, sampling process, model, market factor or upstream source. A lineage graph should record these dependencies even when the final observation identifiers differ.

For transformed observations, retain transformation identity and provenance. Do not collapse two different estimands merely because their source root is shared. Conversely, do not treat two copies of the same estimand as independent simply because their message identifiers differ.

Three separate quantities are required: echo count, unique observation count, and effective statistical information. The last depends on an explicit statistical model and cannot generally be inferred from the first two.

## 4. Differential Tree and Scoring Tree responsibility separation

The Differential Tree localizes relevant subjects, perspectives, evidence groups, candidate methods and residuals. The Scoring Tree organizes the evaluation of a localized candidate. Neither tree should silently assume the other's responsibility.

A scoring node should specify its input semantics, operator, normalization, applicability, missing-data policy, uncertainty representation and dependency references. Internal operators may include conjunction, disjunction, weighted utility, minimum, maximum, or a calibrated estimator. These operators have different semantics and require different qualification tests.

A tree-shaped presentation does not imply independent leaves. Shared evidence or intermediate calculations can form a directed acyclic dependency graph beneath the scoring tree. Cycles require a separately qualified iterative computation and termination contract.

## 5. Noncompensatory qualification and soft scoring

Hard constraints such as authorization, safety, required semantics and mandatory task predicates cannot be compensated by a high preference score. For a conjunctive decision, a qualified FAIL is decisive; all PASS yields PASS; otherwise the result is UNKNOWN. Conflict must be preserved as a distinct diagnostic and mapped to UNKNOWN only under a declared policy. A skipped predicate is not an observed UNKNOWN.

Soft scoring is performed only within its declared scope. For example, a procurement method can rank qualified products by normalized price preference and battery preference. A low price cannot compensate for a mandatory travel-mass violation.

Missing soft evidence may produce an interval, a partial score, or abstention. Renormalizing weights over available leaves changes the estimand and must not be silently compared with a complete score.

## 6. Scoring Tree with Uncertainty

Uncertainty can arise from measurement noise, sampling, model error, semantic ambiguity, missing observations, drift or dependence. These sources should not be compressed into a single probability without justification.

For a fixed-weight linear estimator `Y = w^T X`, with finite second moments and covariance matrix Sigma, `Var(Y) = w^T Sigma w`. The formula is exact under these assumptions; normality is not required. A confidence interval requires additional distributional or sampling assumptions. If weights are learned from the same random observations, treating them as fixed can omit uncertainty.

For two unbiased measurements of the same quantity with variance 4 each and equal weights, independent errors give variance 2. Correlation 0.75 gives variance 3.5; perfectly correlated errors give variance 4. Repetition alone does not reduce uncertainty.

For nonlinear scoring operators, use a justified propagation method: exact bounds, a joint probabilistic model, simulation, or a local approximation with error assessment. Unknown covariance is not zero covariance. A covariance estimate must be symmetric and positive semidefinite, and its sampling window and units must be declared.

## 7. Low-cost qualified consensus

Consensus is task-relative agreement under a declared semantic and evidence contract. It need not require identical internal representations. It is not a guarantee of truth, nor a substitute for a distributed consensus protocol when atomic state agreement is required.

The caller may stop when the decision contract is satisfied, or when no authorized affordable probe can improve the decision sufficiently. Report these two termination reasons separately. For conflicting evidence, first localize scope, version and provenance differences before attempting numerical fusion.

A practical strategy is to use inexpensive exclusion and qualification first, then reserve expensive measurements for decision-relevant residuals. This is a proposed method family, not a universal optimal ordering.

## 8. Residual-driven adaptive recalling

A residual record contains the unresolved predicate, affected subject, evidence gap, candidate causes, possible probes, dependencies, budget and decision relevance. Recalling should target the smallest justified responsibility rather than repeat the entire original call.

Candidate probes can be ranked by expected decision improvement minus cost, provided both quantities have compatible utility units. When reliable probabilities are unavailable, use bounded scenarios or an explicit heuristic and report the limitation. A high heuristic score cannot override permission or budget constraints.

A decisive failure may make further evidence unnecessary for a decision-only contract. A full diagnostic contract may still require those observations. Reuse and short-circuiting must preserve the requested output semantics.

## 9. Learning scoring and recalling methods

MET separates method generation, execution and verification. Candidate methods may change weights, operators, differentiation order, probe selection or evidence grouping. Each candidate must declare what it changes and which contracts it preserves.

A learned preference weight is not a learned probability of truth. Statistical weights, utility weights and resource-priority weights have different meanings. Train and evaluate them separately. For covariance estimation, use suitable repeated paired observations, evaluate drift, and consider regularization when the sample is small relative to dimensionality.

Use temporal or source-grouped holdouts to prevent evidence leakage. Compare learned policies against fixed rules, conventional short-circuit evaluation, provenance-aware aggregation and standard statistical estimators. Preserve failed candidates as authorized learning experience rather than activating them.

## 10. Multi-site growth and governance

The caller retains qualified integration and recalling methods; responders retain local measurement and response methods; authorized cooperation sites retain shared semantics and reusable evidence contracts. A verification service may independently evaluate a candidate without acquiring ownership of all underlying data.

An Intelligence Dependency Graph connects measurement contracts, evidence transformations, covariance models, scoring nodes and composite decisions. A semantic delta invalidates dependent qualification; an observation delta may only require local recomputation. Method lineage is not executable dependency.

Execution, disclosure, retention, training and transfer permissions are distinct. Evidence provenance itself may be sensitive. Store only authorized projections, and do not infer permission to train from permission to execute.

## 11. Executable synthetic laboratory

The following standard-library Python program is a deliberately small illustration. It uses a fixed procurement contract, synthetic evidence and an assumed two-dimensional covariance model. It does not estimate covariance from observations or implement a full scoring tree or distributed system.

```python
from dataclasses import dataclass, replace
from itertools import product
from math import isclose

@dataclass(frozen=True)
class Echo:
    id: str
    root: str
    subject: str
    field: str
    value: int | None
    version: int = 1
    contract: int = 1
    call: str = 'C1'
    authorized: bool = True

limits = {'price': 100000, 'mass': 1400, 'runtime': 540}

def integrate(echoes):
    roots = {}
    for e in echoes:
        if (not e.authorized or e.call != 'C1' or
                e.contract != 1 or e.field not in limits or
                e.subject not in {'P1', 'P2', 'P3'}):
            continue
        key = (e.subject, e.field, e.root)
        old = roots.get(key)
        if old is None or e.version > old[0]:
            roots[key] = (e.version, {e.value})
        elif e.version == old[0]:
            old[1].add(e.value)
    return roots

def leaf(roots, subject, field):
    values = set().union(*(v for (s, f, _), (_, v) in roots.items()
                           if (s, f) == (subject, field)))
    known = values - {None}
    if len(known) > 1:
        return 'CONFLICT'
    if not known:
        return 'UNKNOWN'
    x = next(iter(known))
    ok = x >= limits[field] if field == 'runtime' else x <= limits[field]
    return 'PASS' if ok else 'FAIL'

def conjunction(states):
    if 'FAIL' in states:
        return 'FAIL'
    return 'PASS' if all(s == 'PASS' for s in states) else 'UNKNOWN'

rows = {'P1': (95000, 1200, 600),
        'P2': (80000, 1700, 840),
        'P3': (85000, 1300, None)}
echoes = [Echo(s+f, s+f, s, f, x)
          for s, row in rows.items() for f, x in zip(limits, row)]
echoes.append(replace(echoes[2], id='duplicate-runtime'))
roots = integrate(echoes)
assert len(echoes) == 10 and len(roots) == 9
cache = {(s, f): leaf(roots, s, f) for s in rows for f in limits}
def decisions(c):
    return [conjunction([c[s, f] for f in limits]) for s in rows]
assert decisions(cache) == ['PASS', 'FAIL', 'UNKNOWN']
# A conflicting measurement is not an independent vote for either value.
conflict = Echo('new', 'new-root', 'P1', 'runtime', 480)
assert leaf(integrate(echoes+[conflict]), 'P1', 'runtime') == 'CONFLICT'
assert integrate(echoes+[replace(conflict, authorized=False)]) == roots
assert integrate(echoes+[replace(conflict, contract=2)]) == roots
assert integrate(echoes+[replace(conflict, call='other')]) == roots
# Budgeted recall: one missing predicate, one authorized probe.
update = replace(echoes[8], id='recall', value=660, version=2)
updated = integrate(echoes+[update])
cache['P3', 'runtime'] = leaf(updated, 'P3', 'runtime')
assert decisions(cache) == ['PASS', 'FAIL', 'PASS']
assert cache == {(s, f): leaf(updated, s, f) for s in rows for f in limits}
# Exhaustive finite truth table, compared to a numeric min oracle.
rank = {'FAIL': 0, 'UNKNOWN': 1, 'PASS': 2}
for states in product(rank, repeat=3):
    assert rank[conjunction(states)] == min(map(rank.get, states))
# Equal-weight linear estimator, assumed marginal variances of four.
def variance(rho):
    if not -1 <= rho <= 1:
        raise ValueError('invalid correlation')
    return 0.25*4 + 0.25*4 + 2*0.25*4*rho
assert all(isclose(variance(r), v) for r, v in [(0,2),(.75,3.5),(1,4)])
try:
    variance(1.1)
except ValueError:
    pass
else:
    raise AssertionError('invalid covariance accepted')
print('Echoes / unique root keys:', len(echoes), len(roots))
print('Initial: PASS FAIL UNKNOWN; updated:', *decisions(cache))
print('Targeted leaf recomputation: 1; full oracle: 9')
print('Variance:', [variance(r) for r in (0,.75,1)])
print('EXT-010: all assertions passed')
```

## 12. Interpretation and computational economy

The laboratory distinguishes ten messages from nine subject-field-root keys. It checks a conflicting runtime observation, rejects foreign, stale-contract and unauthorized messages, and verifies 27 three-valued conjunction combinations. A targeted runtime update changes P3 from UNKNOWN to PASS while preserving P1 and P2. The full oracle recomputes nine leaves; the targeted cache update recomputes one. The code still rebuilds the evidence dictionary and checks the full oracle, so these counts are logical leaf evaluations, not measured end-to-end savings. A conventional versioned cache can achieve the same reduction.

The covariance example uses assumed correlations rather than estimated ones. Distinct roots are not asserted to be independent. The simple conflict policy treats any unequal known values as conflicting; a production measurement contract may instead define tolerances or a statistical fusion model. The fixture assumes trusted provenance, integer units and version stamps. It does not implement authentication, network transport, actual probe scheduling, persistent IDG, learned weights or autonomous method discovery.

## 13. Testable hypotheses and strong baselines

| ID | Hypothesis | Strong baseline | Falsification condition |
|---|---|---|---|
| H1 | Provenance-aware grouping reduces duplicated evidence influence | Standard lineage deduplication | No improvement at equal coverage and cost |
| H2 | Dependency-aware scoring improves uncertainty calibration | Conventional covariance-aware estimator | Worse calibration or coverage at matched task scope |
| H3 | Residual recalling reduces decision-relevant work | Incremental cache and active acquisition | No net lifecycle saving |
| H4 | Learned differentiation order improves qualified decisions per budget | Fixed order and cost-based optimizer | Held-out performance fails to improve |
| H5 | Local invalidation reduces requalification work | Versioned dependency graph | Stale acceptance or no cost improvement |
| H6 | Hybrid proposals improve qualified method yield | Explicit search and neural-only proposals | No improvement after verification and training costs |

Report decision error, abstention, coverage, conflict detection, calibration where probabilistic semantics exist, probe count, latency, bytes, training and maintenance cost. Compare at matched authority and output contracts. Predeclare thresholds and include negative results.

## 14. Cross-domain research and universal application significance

In market informetrics, correlated indicators may share a price series or market factor. For a fixed portfolio weight vector and return covariance matrix, portfolio return variance is `w^T Sigma w`; VaR additionally requires a loss distribution, horizon and quantile definition. Covariance alone does not determine VaR without further assumptions. Tail dependence and regime changes remain open research issues.

In AI Geometrics, measurements from neighboring spatial cells may share samples or survey calibration. In industrial scheduling, several estimates may depend on one capacity report. In SI-SQL, provenance-aware aggregation can prevent duplicated join rows from masquerading as independent observations. In scientific cooperation, multiple models trained on one dataset may agree without independent confirmation.

The universal research opportunity is to learn evidence organization and uncertainty-aware decision methods across domains while retaining domain-specific qualification contracts. SISL is the natural research home for reusable secondary structures; DSMEI owns their cross-system interaction interfaces; GRMI owns growing scoring and rule methods; MET owns method learning; BUSI owns collective organization. These are proposed responsibility boundaries, not claims of completed integration.

## 15. MVP roadmap and open residuals

Phase 1: explicit typed echoes, root deduplication, conflict diagnostics and decision-only recall. Phase 2: persistent provenance graph, incremental invalidation, scoring contracts and independently checked uncertainty propagation. Phase 3: paired observations, calibrated covariance models, held-out learned weights and adaptive probe policies. Phase 4: distributed qualification, recursive FIU composition and authorized collective learning.

Open residuals include provenance completeness, partially shared evidence, nonlinear uncertainty propagation, nonstationary covariance, semantic uncertainty, adversarial echoes, optimal probe selection under unknown probabilities, and the cost of verification itself. A separate research relay should investigate covariance-aware scoring and portfolio risk rather than treating this extension as a complete financial algorithm specification.

## 16. Guiding principle

> Integrate echoes through qualified semantics; differentiate evidence before scoring; propagate uncertainty under explicit assumptions; recall only justified residuals; learn integration methods through independently verified experience.

Echo count is not independent evidence count. Echo score is not truth probability. Commonality is not statistical independence. Consensus is not proof. Stopping is not resolution. The purpose of growing integration intelligence is to improve qualified decisions and the methods that produce them, not simply to accumulate more echoes.
