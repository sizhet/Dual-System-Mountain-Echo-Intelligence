# DSMEI — Metrics and Evaluation

**Version:** v0.1.0 | **Status:** Proposed measurement contract | **Scope:** R0–R4

## 1. Purpose

Dual-System Mountain-Echo Intelligence (DSMEI) requires measurements of current performance, qualified method growth and organizational evolution. These are distinct capabilities. The purpose of this document is to make them measurable without confusing activity, confidence, qualification or resource consumption with intelligence itself.

The proposed research direction is to move from external evaluation toward endogenous intelligence evolution guidance: measurement identifies a residual, differentiation localizes it, responsibility discovery proposes an intervention, and independent verification determines whether that intervention merits retention. The evaluation system is itself a candidate intelligence structure and must be independently qualified.

Companion documents: [Benchmark Design](BENCHMARK-DESIGN.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [MVP Roadmap](MVP-VALIDATION-ROADMAP.md), [Research Priorities](RESEARCH-PRIORITIES.md), [Open Residuals](OPEN-RESIDUALS-AND-RELAY.md), [High-Water Marks](HIGH-WATER-MARKS.md), [Baselines](BASELINES-AND-RELATED-WORK.md).

## 2. Measurement contract

Every measurement must bind a task population, perspective, semantic contract, unit, direction of improvement, system and method revision, evidence snapshot, authority scope, observation window, baseline and aggregation policy. Record numerator and denominator, missingness, uncertainty, and evidence roots. A metric without a denominator or applicability scope is not comparable across runs.

Use paired tasks and identical accessible information, authority, quality requirements and resource budgets. Freeze the evaluation distribution before testing; distinguish temporal, partner and semantic-class holdouts. Report task-weighted and group-weighted results separately when population imbalance matters. Do not silently remove failures, timeouts or abstentions. Undefined ratios are NA, not zero. A legitimate UNKNOWN is not a negative response. Report conditional accuracy alongside coverage and unconditional error.

Three independent levels: I — Intelligence Performance; II — Intelligence Growth Capability; III — Intelligence Evolution Capability. Cross-cutting metrics support all levels. None is a universal scalar intelligence measure.

## 3. Candidate metric catalog

All identifiers below are local research identifiers, not globally allocated UTN names. All metrics are proposed; their reliability and decision thresholds require validation. Arrows indicate preferred direction only within matched scope and mandatory constraints.

| ID | Metric | Definition / unit | Direction and boundary |
|---|---|---|---|
| DSMEI-METRIC-001 | Decision agreement | correct oracle decisions / all evaluable tasks | ↑; include UNKNOWN as an explicit class |
| DSMEI-METRIC-002 | False acceptance | invalid accepted / oracle-ineligible tasks | ↓; also report invalid accepted / accepted |
| DSMEI-METRIC-003 | Eligible responder recall | eligible responders found / all eligible responders | ↑; requires exhaustive or independently sampled oracle |
| DSMEI-METRIC-004 | Qualified coverage | weighted tasks with correct, fresh, authorized and feasible decisions / total task weight | ↑; fixed weights and population |
| DSMEI-METRIC-005 | Diagnostic completeness | required diagnostic facts correctly returned / required facts | ↑; separate decision-only contract |
| DSMEI-METRIC-006 | Interaction cost | calls, bytes, retries, CPU seconds and model tokens per episode | ↓; report vector before conversion |
| DSMEI-METRIC-007 | End-to-end latency | median and p95 elapsed time, including waits | ↓; report timeout rate separately |
| DSMEI-METRIC-008 | Semantic mapping risk | wrong qualified mappings / evaluated mappings | ↓; report abstention and unseen-class coverage |
| DSMEI-METRIC-009 | Evidence duplication | 1 − unique admissible evidence roots / admissible evidence items | diagnostic; roots are not necessarily independent |
| DSMEI-METRIC-010 | Missed invalidation | required invalidations omitted / oracle-required invalidations | ↓; safety-critical misses block admission |
| DSMEI-METRIC-011 | Impact localization precision | correctly identified affected assets / identified affected assets | ↑; conservative excess may be necessary |
| DSMEI-METRIC-012 | Selective maintenance cost | actual delta maintenance cost / full recomputation cost | ↓; include index and notification overhead |
| DSMEI-METRIC-013 | Qualified method yield | independently qualified distinct candidates / all generated candidates | ↑ conditional on diversity and quality; deduplicate equivalents |
| DSMEI-METRIC-014 | Retention yield | authorized, economically justified retained methods / qualified candidates | diagnostic; low retention may be rational |
| DSMEI-METRIC-015 | Net capability growth | qualified coverage at t1 minus coverage at t0 on fixed held-out tasks | ↑; report gains and losses separately |
| DSMEI-METRIC-016 | Learning cost | generation, execution, verification and retention cost per learning episode | ↓ at matched gain; include rejected candidates |
| DSMEI-METRIC-017 | Transfer gain | held-out target utility of transfer minus matched no-transfer baseline | ↑; report negative transfer and source cost |
| DSMEI-METRIC-018 | Qualified reuse | successful qualified reuses / eligible reuse opportunities | ↑; distinguish fresh execution from cached evidence |
| DSMEI-METRIC-019 | Semantic growth coverage | newly qualified semantic classes usable on held-out tasks / target classes | ↑; vocabulary size alone is insufficient |
| DSMEI-METRIC-020 | Hybrid co-growth gain | held-out utility of hybrid minus strongest matched explicit, implicit or conventional hybrid baseline | ↑; isolate F1–F4 effects |
| DSMEI-METRIC-021 | Responsibility residual resolution | independently resolved scoped responsibility residuals / preregistered residuals | ↑; count reopened residuals separately |
| DSMEI-METRIC-022 | Reorganization gain | paired utility after reorganization minus before or matched adaptive baseline | ↑; include migration and regression costs |
| DSMEI-METRIC-023 | Joint qualification coverage | jointly qualified feasible compositions / evaluated composition opportunities | ↑; member qualification is insufficient |
| DSMEI-METRIC-024 | Allocation feasibility | feasible authorized allocations / attempted allocations | ↑; report unmet demand and objective separately |
| DSMEI-METRIC-025 | Conditional inheritance efficiency | verification cost avoided relative to full requalification | ↑ only with oracle-equivalent admission and no missed invalidation |
| DSMEI-METRIC-026 | Recovery cost and time | cost and elapsed time to restore scoped qualified capability after delta | ↓; report unrecovered cases and censoring |
| DSMEI-METRIC-027 | Collective learning gain | future frozen held-out utility of shared cooperation learning minus strongest local/adaptive baseline | ↑; account for communication, training and verification |
| DSMEI-METRIC-028 | Lifecycle net benefit | baseline lifecycle cost minus candidate lifecycle cost | ↑ at matched quality and authority |
| DSMEI-METRIC-029 | Calibration | Brier score for genuinely probabilistic predictions with binary outcomes | ↓; do not interpret arbitrary echo scores as probabilities |
| DSMEI-METRIC-030 | Mandatory gate violations | counts and rates by semantic, freshness, authority, resource and safety gate | ↓; a violation cannot be offset by other scores |

Metrics 001–012 primarily support Level I; 013–020 Level II; 021–027 Level III; 028–030 are cross-cutting. A metric may serve multiple levels without proving a higher-level capability.

## 4. Qualified capability and longitudinal evaluation

Let T be a frozen task population with nonnegative weights w_i and positive total weight. Let q_i(t) be one only when the task is correctly solved and all applicable mandatory gates pass, otherwise zero. Qualified coverage Q(t) = sum(w_i q_i(t))/sum(w_i). Missing oracle labels must be reported as unevaluable, with coverage bounds or a separately defined evaluable subset; do not impute success. Report gains G from 0→1 and losses L from 1→0 using the same denominator. Then Q(t1)−Q(t0)=G−L. Equal net growth can conceal radically different regression patterns.

For repeated episodes, evaluate frozen, conventional adaptive and DSMEI candidate systems under equal budgets. Use future frozen evaluation windows to separate actual learning from memorization. Report trajectory, cumulative cost, final coverage, worst regression, recovery time and uncertainty. Growth need not be monotonic. Do not extrapolate finite improvement to unlimited evolution.

For method learning, record the complete funnel: proposed → isolated execution → independent verification → qualified → authorized retention → active reuse → suspension/retirement. Keep counts of rejected and inconclusive candidates. Generation, execution and verification are separate MET (Method Evolution and Transfer) responsibilities. A model's agreement with its own extracted rule is not independent verification.

## 5. Two-Ways CCC and differential localization

For a fixed evaluation perspective p, define a candidate comparison projection of systems A and B into qualified comparable capability sets. Report common qualified capabilities C, A-only capabilities D_A, B-only capabilities D_B, and incomparable or unresolved items U. This is an illustrative set-based measurement interface to Two-Ways CCC, not a replacement definition of CCC. Semantic alignment, scope and version qualification precede comparison. Unknown items must not be treated as absent capabilities.

Use differential trees to localize residuals across task family, partner, perspective, method, evidence root and dependency revision. Sequential perspectives may reduce work but must preserve required recall. Partition boundary distortion and overlapping groups require explicit coverage checks; compare against an exhaustive oracle and strong conventional indexes. A parent aggregate can conceal opposite child residuals; retain drill-down and denominator provenance. Do not sum overlapping cells without deduplication.

Example: A qualifies tasks {1,2,3}; B qualifies {2,3,4}; task 5 is unresolved in both. Common coverage is {2,3}, directional differences are {1} and {4}, and unresolved task 5 is not evidence of equivalence. Equal aggregate coverage does not imply equal intelligence. The directional residuals can seed partner selection, method transfer or responsibility discovery, subject to independent qualification.

## 6. Scoring Tree with Uncertainty

Use a two-stage evaluator. Stage A checks mandatory gates: semantic correctness, matching scope and revision, fresh dependencies, operation-specific authority, resource feasibility and applicable safety requirements. FAIL blocks admission; UNKNOWN or missing evidence defers it. Stage B ranks eligible alternatives only. A high score cannot override Stage A.

A scoring tree records leaf metric, unit, normalization, direction, weight, evidence roots, uncertainty and aggregation method. Normalize using preregistered reference ranges, not the current candidate's observed extrema. Keep raw metrics visible. For a linear score S = w^T x with fixed weights and covariance matrix Sigma, Var(S) = w^T Sigma w. This identity requires finite second moments; it does not require independent leaves. For two equally weighted leaves with variance 4 and correlation rho, score variance is 2+2rho. At rho=0, 0.75 and 1, variance is 2, 3.5 and 4 respectively. Structural commonality detected by Two-Ways CCC does not establish statistical covariance. Estimate dependence from appropriate paired observations or report sensitivity bounds; avoid double-counting shared evidence roots.

For nonlinear scoring trees, use justified propagation or clustered resampling of the full pipeline. Report intervals and sensitivity to weights and normalization. If weights are learned, fit on training data, freeze for evaluation, and compare against fixed-weight and conventional learned baselines. A ranking score is not a probability of truth. If uncertainty prevents reliable ordering, retain an unresolved comparison or Pareto set rather than forcing a winner.

## 7. Lifecycle economy and evolution decisions

Measure build, training, execution, communication, verification, maintenance and recovery costs over the same horizon. Record native units before any monetary or common-unit conversion. Include failed probes, offline index construction, unused candidates and migration overhead. Avoid counting shared infrastructure twice; disclose amortization assumptions.

For constant per-use baseline cost d, candidate cost h, incremental build B and maintenance M, net benefit after N uses is N(d−h)−B−M. Strictly positive benefit requires N(d−h)>B+M. With d=10, h=6, B+M=28, seven uses break even and eight produce positive benefit. If d≤h and fixed costs are nonnegative, reuse alone cannot produce positive benefit under this model. Forecast reuse uncertainty and changing costs; use measured lifecycle accounting for actual decisions.

MTE (Minimal Threshold Evolution) selects a minimally sufficient justified intervention, not necessarily the smallest code change. Compare no change, local repair, reuse, extraction, reallocation, composition and retirement. First require applicable gates and a scoped improvement target; then compare lifecycle cost, uncertainty, reversibility and residual risk. Preserve alternatives when tradeoffs cannot be justified by a common objective. An intervention with negative measured economic benefit may remain a research experiment but is not automatically an operationally justified retention.

## 8. Benchmark integration and statistical protocol

| Benchmark | Primary metric IDs (DSMEI-METRIC prefix) |
|---|---|
| BM-001 | 001–004, 006–008, 030 |
| BM-002 | 005, 009–012, 030 |
| BM-003 | 004, 006–007, 015, 028, 030 |
| BM-004 | 008, 019, 028, 030 |
| BM-005 | 015, 021–022, 028, 030 |
| BM-006 | 008, 015–017, 020, 029–030 |
| BM-007 | 013–014, 016, 018, 028, 030 |
| BM-008 | 003–004, 024, 028, 030 |
| BM-009 | 023, 025–027, 030 |
| BM-010 | 001, 005, 028–030 |

These are measurement recommendations, not replacements for the primary endpoints in the hypothesis register. Preregister the primary endpoint, practical margin m, quality noninferiority margin, unit of analysis, sample size rationale and stopping rule. Orient paired benefit D so positive is favorable. Support comparative advantage only if the lower confidence bound exceeds m and guardrails pass; reject the scoped advantage if the upper bound is at most m; otherwise report inconclusive. A mandatory violation blocks promotion regardless of statistical outcome. Use clustered intervals when tasks share partners, evidence or episodes; control multiplicity for confirmatory families (e.g., Holm). Report effect sizes, denominators and all prespecified endpoints. Do not repeatedly inspect a fixed-sample test and stop at significance without a valid sequential design.

## 9. Evidence ledger and endogenous evaluation loop

Each run records run ID, commit, environment, seeds, task and split digests, baseline configuration, method and contract revisions, authority and dependency snapshots, raw events, metric definition revision, numerator, denominator, missingness, unit, uncertainty method, gate outcomes, cost accounting and verifier identity. Preserve failure records and immutable evidence references. A registry entry is not an execution record.

Proposed loop: measure → compare directional residuals → localize with differential structures → identify responsibility → generate candidate intervention → isolate execution → independently verify → authorize retention → monitor delta and regression. Separate evaluator and candidate permissions. Prevent reward hacking by freezing external evaluation contracts, auditing metric changes and using held-out oracles. The system may propose a new metric but cannot unilaterally change the criterion by which its own improvement is judged.

## 10. Executable reference fixture

The following dependency-free Python fixture checks arithmetic and gate semantics only. It is not a distributed benchmark, learned scoring tree or implementation of general CCC.

```python
from math import isclose

def ratio(n, d):
    return n / d if d else None

def coverage(q, w):
    assert len(q) == len(w) and all(x in (0, 1) for x in q)
    assert all(x >= 0 for x in w)
    return ratio(sum(a*b for a,b in zip(q,w)), sum(w))

def admit(gates):
    required = {'semantic','freshness','authority','resource','safety'}
    if set(gates) != required:
        return False
    return all(v == 'PASS' for v in gates.values())

def benefit(n,d,h,fixed):
    return n*(d-h)-fixed

def variance(rho):
    assert -1 <= rho <= 1
    return 2+2*rho

before, after, weights = [1,1,0,0], [1,0,1,1], [1,1,1,1]
assert coverage(before,weights) == .5
assert coverage(after,weights) == .75
assert coverage([],[]) is None
assert isclose(coverage(after,weights)-coverage(before,weights), .5-.25)
assert benefit(7,10,6,28) == 0
assert benefit(8,10,6,28) == 4
assert [variance(r) for r in (0,.75,1)] == [2,3.5,4]
g = dict.fromkeys(['semantic','freshness','authority','resource','safety'],'PASS')
assert admit(g)
assert not admit(dict(g, authority='UNKNOWN'))
assert not admit(dict(g, freshness='FAIL'))
assert not admit({})
assert ratio(0,0) is None
```

## 11. Open research boundaries

The metric catalog is a candidate secondary intelligence structure. Future research must qualify measurement validity across domains, identify dependence between metrics, evaluate robustness to strategic behavior, and determine when measurement costs outweigh their diagnostic value. Endogenous evaluation remains a hypothesis, not a demonstrated autonomous evolution capability. Negative findings, unresolved comparisons and measurement failures are legitimate research residuals. See the [open residual register](OPEN-RESIDUALS-AND-RELAY.md) for relay entry points.
