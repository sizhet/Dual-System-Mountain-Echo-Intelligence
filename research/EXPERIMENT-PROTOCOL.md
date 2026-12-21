# DSMEI — Experiment Protocol

**Version:** v0.1.0  
**Status:** Proposed research execution protocol; not an experimental result.  
**Research home:** Dual-System Mountain-Echo Intelligence (DSMEI)

## 1. Purpose and authority

This protocol converts the research design into reproducible experiments, independently reviewable evidence, and qualified intelligence assets. It applies to local contracts, independent-system interaction, incremental maintenance, hybrid method learning, and recursive collective learning (R0–R4). It does not authorize deployment, data disclosure, training, or external effects.

The primary research question is not merely whether a system can complete a task, but whether interaction can produce reusable intelligence and whether subsequent evolution yields measurable improvement under equivalent quality, authority and resource constraints.

Use [TESTABLE-HYPOTHESES.md](TESTABLE-HYPOTHESES.md) for hypothesis-specific decisions, [BENCHMARK-DESIGN.md](BENCHMARK-DESIGN.md) for workload and baseline design, [METRICS-AND-EVALUATION.md](METRICS-AND-EVALUATION.md) for metric definitions, and [MVP-VALIDATION-ROADMAP.md](MVP-VALIDATION-ROADMAP.md) for stage gates. The operational governance requirements in [SPEC-018](../specs/SPEC-018-Integrated-Validation-Governance-and-Evolution-Control.md) remain applicable. A protocol cannot silently weaken a contract or redefine a metric after observing results.

## 2. Experiment lifecycle and responsibilities

The following twelve protocol gates are proposed. Their identifiers are stable local references, not evidence of completed qualification.

| Gate | Required artifact | Exit condition |
|---|---|---|
| EP-001 | Research question and scope | Claim, hypothesis, residual and intended use identified |
| EP-002 | Preregistration | Intervention, comparator, estimand, margins and stopping rules frozen |
| EP-003 | Workload and oracle | Independent ground truth, split integrity and ambiguity policy reviewed |
| EP-004 | Baseline qualification | Comparable information, tuning budget, semantics and authority established |
| EP-005 | Execution readiness | Versions, permissions, isolation, resource limits and logging verified |
| EP-006 | Controlled execution | Planned runs completed or deviations explicitly recorded |
| EP-007 | Independent verification | Outputs, contract obligations and provenance independently checked |
| EP-008 | Statistical and economic analysis | Effect sizes, uncertainty, guardrails and full lifecycle costs reported |
| EP-009 | Counterexample review | Failures, negative results and unresolved cases preserved |
| EP-010 | Evidence admission | Scope-specific evidence decision and reproducibility package reviewed |
| EP-011 | Asset retention | Separate retention authority, dependency freshness and economic justification established |
| EP-012 | Relay and requalification | Residuals, change triggers, ownership and next experiment registered |

A gate may be inapplicable with a recorded justification (for example, statistical inference for an exhaustive finite truth table). Mandatory authority and safety checks cannot be waived. A failed gate blocks the dependent activity, not publication of the negative result.

### MET responsibility separation

- **Generation:** propose candidate methods, hypotheses, driver mappings, path changes and alternative responsibility allocations. Access to development data is permitted within its authorization; final test labels remain protected.
- **Execution:** run frozen candidates and comparators under equivalent contracts, collect raw observations and record deviations. The executor must not silently repair a candidate during a confirmatory run.
- **Verification:** independently evaluate outputs, oracle agreement, authority, evidence quality and claimed scope. A distinct role identifier alone is insufficient: record shared data, models, code, personnel and other common failure sources.

Physical separation is not mandatory for every local experiment; independence of verification must be justified. At R1, independent processes and independently maintained schemas are required for the cross-system interaction claim. Shared hidden semantic mappings invalidate that particular test. At higher stages, independently reviewed test oracles and held-out tasks are required for claims of generalization.

## 3. Preregistration record

Before confirmatory execution, freeze a versioned experiment manifest. Exploratory runs may precede registration but must not be relabeled as confirmatory evidence. Any changed hypothesis or threshold requires a new revision and fresh evaluation data where appropriate.

```yaml
experiment_id: DSMEI-EXP-EXAMPLE-001
revision: 1
status: PLANNED
hypothesis: DSMEI-TH-002
stage: R1
claim: DSMEI-CL-002
residual: DSMEI-OR-002
question: Does caller-owned mapping reduce lifecycle mapping cost?
arms: [caller_owned, responder_owned]
physical_placement: controlled_factor
primary_estimand: paired_cost_improvement_per_correct_task
quality_guardrails: [semantic_false_acceptance, disclosure_volume]
mandatory_gates: [authority, scope, freshness, safety]
margin_m: null
quality_margin_q: null
confidence_level: null
sample_size: null
sampling_unit: partner_task_family
split_manifest_digest: null
oracle_revision: null
baseline_revision: null
candidate_revision: null
seed_schedule: null
stopping_rule: null
analysis_revision: null
roles: {generator: null, executor: null, verifier: null}
authority_refs: []
resource_budget: null
```

This is an illustrative incomplete manifest, not an executable registration. Null required values must be resolved before the relevant gate. Record exclusion criteria, timeout treatment, missing-data handling, multiplicity family, pilot-derived power assumptions, hardware and cost units. Register whether an experiment is exploratory, confirmatory, deterministic contract verification, or replication. Do not assign a universal effect margin or sample size.

## 4. Workloads, comparators and controlled interventions

### Workload qualification

Use Tier 1 deterministic fixtures for contract correctness, Tier 2 generated ground-truth workloads for controlled scaling, and Tier 3 independent domain workloads for external validity. Split by task family, partner, semantic class or time as required by the hypothesis. A new subject with familiar semantics is not an unseen semantic class. Preserve dataset generation code, seeds, snapshot digests, labels and label uncertainty. An oracle may return UNKNOWN; unknown cases must not be forced into binary truth.

### Strong baseline qualification

Follow [BASELINES-AND-RELATED-WORK.md](BASELINES-AND-RELATED-WORK.md). Include exhaustive oracles when feasible, tuned conventional components, composed conventional architectures and adaptive alternatives appropriate to the question. Match information access, quality obligations, permissions, compute and tuning opportunities. Report any unavoidable asymmetry. Do not attribute a standard cache, index, short circuit or constraint solver advantage uniquely to DSMEI.

### Controlled delta matrix

| Delta class | Example intervention | Required observation |
|---|---|---|
| Semantic | Change travel mass scope or runtime definition | Mapping invalidation, false acceptance, requalification |
| Evidence | Replace a measured value or withdraw a source | Affected decisions, provenance and selective recall |
| Capability | Remove or revise a method | Dispatch changes and qualified coverage |
| Resource | Reduce shared capacity | Feasibility, replanning and recovery cost |
| Authority | Revoke execution or disclosure permission | Blocked operations and stale cache handling |
| Metadata | Change a descriptive label without semantic change | Avoid unnecessary invalidation while preserving correctness |

For each delta, freeze the pre-change snapshot, identify the changed projection, record the expected impact oracle, apply the intervention, and compare post-change decisions with full recomputation. Restore from the original snapshot for paired independent trials; for cumulative evolution trials preserve the actual history and compare matched histories. A metadata label is not assumed harmless without checking its consumed projection.

### Ablation and interaction experiments

Disable one mechanism at a time where feasible, preserving other functionality and mandatory gates. A safety gate may be bypassed only in a sandbox with synthetic data and no external effects to measure detection, never to justify live admission. Use factorial designs when mechanisms interact; report interaction effects rather than assuming additive gains.

| Experiment family | Arms or intervention | Primary research purpose |
|---|---|---|
| Mapping responsibility | Caller vs responder ownership crossed with physical placement | Separate responsibility from deployment |
| Discovery | Qualified direct routing vs bounded Mountain-Echo vs indexed discovery | Cost and eligible responder recall |
| Maintenance | Full recomputation vs conventional incremental cache vs IDG-selective recall | Soundness and lifecycle economy |
| Hybrid translation | Explicit only, implicit only, conventional hybrid, DSMEI hybrid | Incremental benefit of F1–F4 |
| Method learning | Frozen, conventional adaptive, DSMEI growing | Held-out gain net of learning and verification costs |
| Cooperation | Static routing, workflow reuse, local partner learning, shared cooperation learning | Repeated cooperation under changing partners and constraints |

For hybrid experiments, F1 is explicit-to-implicit distillation, F2 implicit-to-explicit extraction, F3 explicit qualification of implicit proposals, and F4 implicit guidance of explicit growth. F1/F2 are transfer flows; F3/F4 are assistance flows. Agreement between descendants of the same evidence is not independent confirmation.

## 5. Execution and evidence ledger

Every run receives an immutable run identifier. Retain raw observations before aggregation. Record all attempted calls, failures, deferred responses, timeouts, rejected candidates and resource exhaustion. A successful retry does not erase the initial failure. Distinguish predicate counts, CPU/GPU time, elapsed time, bytes, tokens, storage, and monetary cost; never add unlike units without an explicit conversion model.

The evidence ledger must include:

- Experiment ID, manifest revision, run ID, timestamp and execution status.
- Repository commit, source and artifact digests, dependency lockfile, runtime, hardware and configuration.
- Dataset and oracle revisions, task/partner/episode IDs, seed and arm order.
- Candidate and baseline versions, IHP/driver/echo contract revisions, dependency snapshot and authority references.
- Raw outputs or authorized protected references, evidence root IDs, supersession relationships, uncertainty and missingness.
- Cost counters, resource limits, failure and deviation logs, independent verification result and reviewer identity.
- Analysis code revision, output digest, effect estimates, intervals, guardrail results and final scoped decision.

Do not store secrets or unauthorized payloads in public evidence. Use redacted projections, controlled access and integrity digests as appropriate. A digest establishes integrity relative to a known artifact, not truth or permission. Record whether a third party can reproduce the result or only audit a restricted execution.

For distributed runs, use correlation IDs, idempotency keys, local clock information, versioned messages and explicit timeout semantics. Silence is not a negative echo. A plan is not a reservation. Replay must not repeat external effects; use read-only fixtures or separately authorized compensation/commit protocols.

## 6. Analysis and qualification decisions

For superiority hypotheses define improvement D so that positive values favor the candidate. Preregister a meaningful margin m, quality noninferiority margin q, confidence level and analysis unit. Support requires the lower confidence bound of D to exceed m, quality guardrails to pass, and all mandatory gates to pass. If the upper bound is at or below m, the claimed practically meaningful advantage is not supported for the tested scope (and is rejected under the registered rule). Otherwise the result is inconclusive. Do not interpret failure to demonstrate superiority as equivalence.

Use paired differences where appropriate; cluster uncertainty by partner, task family or episode. Repeated echoes from the same evidence root do not increase independent sample size. Estimate power from pilot variance, control multiplicity for confirmatory families (e.g., Holm), and report effect sizes and intervals. For deterministic finite contracts, exhaustively enumerate feasible cases and report counterexamples rather than p-values. For learning trajectories, compare frozen held-out evaluations at registered checkpoints and include negative transfer and forgetting.

Distinguish three decisions:

1. Functional qualification: does the candidate meet its scoped contract?
2. Comparative evidence: is the registered advantage supported, rejected, or inconclusive?
3. Operational admission: are technical qualification, revision/scope, dependencies, authority, lifecycle and resources all valid now?

A functional PASS does not establish comparative superiority. A comparative benefit does not override a mandatory gate. An operational denial does not erase historical evidence. Keep evidence maturity, qualification and lifecycle as separate axes.

### Reference decision logic

The following local Python illustration checks the separation of comparative evidence and operational admission. It is not a statistical estimator or a distributed authorization system.

```python
from math import isfinite

def compare(lo, hi, margin, quality_pass, mandatory_pass):
    if not all(map(isfinite, (lo, hi, margin))) or lo > hi:
        raise ValueError('invalid interval or margin')
    if not mandatory_pass:
        return 'BLOCKED'
    if hi <= margin:
        return 'REJECTED_FOR_SCOPE'
    if lo > margin and quality_pass:
        return 'SUPPORTED_FOR_SCOPE'
    return 'INCONCLUSIVE'

def admit(gates):
    required = ('technical', 'scope_revision', 'freshness',
                'authority', 'lifecycle', 'resources')
    return all(gates.get(k) is True for k in required)

assert compare(2, 4, 1, True, True) == 'SUPPORTED_FOR_SCOPE'
assert compare(0, 1, 1, True, True) == 'REJECTED_FOR_SCOPE'
assert compare(0, 3, 1, True, True) == 'INCONCLUSIVE'
assert compare(2, 4, 1, False, True) == 'INCONCLUSIVE'
assert compare(2, 4, 1, True, False) == 'BLOCKED'
g = dict.fromkeys(('technical', 'scope_revision', 'freshness',
                   'authority', 'lifecycle', 'resources'), True)
assert admit(g)
assert not admit(dict(g, authority=False))
assert not admit(dict(g, freshness=None))
assert not admit({})
```

## 7. Counterexamples, retention and conditional inheritance

A counterexample is a first-class research artifact. Record the smallest reproducible failing case, expected and observed outcomes, affected contract and revision, evidence roots, suspected responsibility, and whether the failure generalizes. Do not discard a case merely because a later method succeeds. Distinguish a defect, an unsupported claim, an invalid experiment, an unresolved semantic ambiguity and an out-of-scope task.

Use [OPEN-RESIDUALS-AND-RELAY.md](OPEN-RESIDUALS-AND-RELAY.md) to register residuals. Candidate remedies include local repair, reuse, responsibility reallocation, secondary structure extraction, merge/retirement, or deferral. MTE (Minimal Threshold Evolution) selects a minimal justified intervention under quality and lifecycle constraints; it does not require the smallest code diff. MET (Method Evolution and Transfer) supplies the generation, execution and verification separation.

Retention requires an explicit retention grant, independent qualification, scope and revision, fresh dependencies, provenance, and an economic justification appropriate to the intended use. Preserve unsuccessful methods as research evidence where authorized without admitting them as active assets. Inheritance is conditional on the child's applicability and dependency projections; lineage alone is not an executable dependency. A semantic change may invalidate a mapping without invalidating unrelated assets. Unknown dependency selectors require conservative review. Requalification after change must use a new evidence record rather than overwriting the old decision.

## 8. Replication and relay across stages

| Stage | Minimum replication responsibility |
|---|---|
| R0 | Re-run finite contracts and cost/uncertainty reference calculations from clean inputs |
| R1 | Reproduce interaction across two independently maintained processes and schemas |
| R2 | Compare incremental outcomes with full oracle after registered deltas, including restart |
| R3 | Reproduce held-out learning/transfer results with frozen evaluation and independent verification |
| R4 | Reproduce repeated cooperation and joint qualification under changing partners and resources |

Begin with [EX-020](../examples/EX-020-Integrated-DSMEI-Research-Benchmark-and-Open-Evolution-Lab.md) as a local integration fixture. Its reported synthetic predicate counts are not a distributed performance result or evidence of autonomous learning. Extend fixtures rather than silently promoting them into benchmark datasets. Follow [RESEARCH-PRIORITIES.md](RESEARCH-PRIORITIES.md) for sequencing, not as a substitute for experiment readiness.

A relay package contains the manifest, runnable code or documented restricted access, data/oracle description, raw evidence or authorized references, analysis, negative results, scope limitations, dependency versions and a residual seed. A receiving research system may reuse the protocol structure but must independently qualify domain semantics, authority and transfer conditions. DSMEI owns qualified interaction research; related SI repositories may own deeper method learning, inheritance, secondary structure or organizational research.

## 9. Publication checklist

- [ ] Registered hypothesis, scope, baseline and analysis plan are identifiable.
- [ ] Required permissions and isolation were verified before execution.
- [ ] All attempted runs and deviations are accounted for.
- [ ] Independent verification and evidence dependencies are documented.
- [ ] Effect sizes, uncertainty, guardrails and lifecycle costs are reported.
- [ ] Functional qualification, comparative evidence and operational admission are separated.
- [ ] Negative results and counterexamples are preserved.
- [ ] Reproduction instructions and artifact digests are available within disclosure limits.
- [ ] Retention, inheritance and requalification conditions are explicit.
- [ ] Claims and residual ledgers are updated by scoped evidence, not by narrative confidence.

No checklist item is asserted complete for a future experiment merely by publication of this protocol. The reference code tests decision logic only. No new system-level benchmark, independent replication or operational qualification is claimed in this document.

**Research principle:** Reproducible experiments should produce both qualified evidence and well-localized residuals. Both can support open-ended collective learning.
