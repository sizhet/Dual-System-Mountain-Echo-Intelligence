# DSMEI-016 — In-Situ Growth and Three-Site Intelligence Growth

*From Local Intelligence Retention to Growing Cross-System Intelligence Structures*

**Series:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Conceptual architecture and proposed experimental program; not empirically validated.

## Abstract

Dual-System Mountain-Echo Intelligence treats interaction as a potential source of new intelligence rather than merely a means of consuming existing capabilities. When two independently organized intelligence systems interact, qualified experience may improve the calling system, the responding system, and the relationships through which they cooperate. This paper proposes Three-Site Intelligence Growth: growth within System A, growth within System B, and growth of an A–B cross-system intelligence structure. It distinguishes computation locality from growth locality, proposes evidence-linked retention and ownership interfaces, and describes how differential trees, method registries, neural learning, and Flow Intelligence Units (FIUs) may support complementary forms of growth. The architecture preserves independent evolution without requiring global structural isomorphism or centralized ownership. A controlled supply–demand laboratory and falsifiable hypotheses are proposed to evaluate the benefits, costs, and limitations of this organization.

**Keywords:** Structural Intelligence; Mountain-Echo; in-situ growth; intelligence locality; method learning; differential trees; cross-system intelligence; FIU; MTE; MET.

## 1. From computation locality to growth locality

[DSMEI-015](DSMEI-015-In-Situ-Computation-and-Intelligence-Locality.md) addresses where intelligence should execute. The present paper addresses where newly acquired intelligence should be retained, organized, qualified, inherited, and evolved.

These are related but distinct decisions. A method may execute inside B while the resulting evidence improves a calling method in A. A translation may execute in A while its reusable semantic mapping is maintained through a jointly governed interface. Conversely, a shared computation does not imply shared ownership of its training records.

The proposed principle is **Local Growth First; Qualified Generalization Later**. Local retention is appropriate when experience is specific to a local responsibility. Generalization becomes appropriate when evidence supports reuse across contexts and the relevant parties authorize it. This is a default research principle, not an absolute prohibition on centralized learning.

## 2. Independent systems and three growth sites

Let each system possess a versioned collection of intelligence assets:

- A: local perspectives, calling methods, evidence, integration methods, and control policies.
- B: local perspectives, localization methods, response methods, evidence, and control policies.
- X_AB: cross-system mappings, interaction protocols, qualified relationships, and reusable cooperation methods.

X_AB is a logical growth site, not necessarily a third server, database, legal entity, or autonomous agent. It may consist of compatible local records, a shared registry, or a separately governed service. Its existence does not grant either party access to the other's private assets.

![Three-Site Intelligence Growth](../figures/Fig-014-Three-Site-Intelligence-Growth.png)

*Figure 14. Proposed three-site organization.*

A and B denote interaction roles in this paper. Either system may initiate a subsequent call. The distinction between the three sites follows responsibility and ownership, not a permanent caller–responder hierarchy.

## 3. A formal growth model

Represent an interaction trajectory as:

```text
T_t = (seed, driver, translation, local execution, echoes,
       integration, decision, outcome, provenance, cost, versions)
```

A trajectory can contain missing or deferred observations. It is not automatically a verified training example.

Let I_A, I_B, and I_X be the current intelligence states. Each site derives candidate updates through its own extraction function:

```text
C_s = Extract_s(T_t, I_s, authorized_view_s), s in {A, B, X}
I_s' = Commit_s(I_s, Qualify_s(C_s, evidence, policy_s))
```

Commit may return the unchanged state. Candidate updates can be rejected, deferred, or retained in a provisional branch. For X, policy includes the agreed authority of participating systems. A local observation can support a candidate shared mapping but cannot unilaterally establish a shared commitment.

Growth is defined here as a qualified improvement in reusable intelligence capability, not simply an increase in stored records, parameters, nodes, or methods. Simplification and removal of obsolete methods may also constitute growth.

## 4. Site A: growing calling and integration intelligence

A can learn which seeds justify interaction, which drivers preserve intent, which perspectives generate informative echoes, and which recalling methods resolve residuals economically.

The 33A responsibility retains evidence about Seed-to-Calling-Driver transformations. The 33C responsibility retains evidence about grouping, scoring, uncertainty, and adaptive recalling. These responsibilities are described in [DSMEI-006](DSMEI-006-Seed-to-Calling-Driver-Generation.md) and [DSMEI-011](DSMEI-011-Echo-Integration-Grouping-and-Adaptive-Recalling.md).

For example, A may learn that a broad product requirement should first be expressed as a functional constraint rather than a brand preference. A may retain the qualified transformation without copying B's catalog or internal ranking model.

A successful outcome is not sufficient to credit every upstream method. A should distinguish driver quality, translation quality, response coverage, and decision quality. Controlled alternatives or targeted feedback can improve attribution. Where attribution remains ambiguous, the retained record should describe the uncertainty.

## 5. Site B: growing per-node response intelligence

B can learn how incoming calls relate to its local perspectives, which methods are applicable, which evidence is sufficient, and which response qualifications are repeatedly needed.

[DSMEI-010](DSMEI-010-Per-Node-Echo-Intelligence-and-Response-Qualification.md) establishes the per-node response responsibility. A node can retain a newly discovered distinction in a differential tree, improve method dispatch, or identify a missing evidence source. This need not involve training a separate neural model for each node.

A negative response can still generate useful growth. For example, repeated requests for a capability not represented in B's catalog may reveal a missing perspective. However, demand alone does not prove that a product has the capability. B must separate demand evidence from capability evidence.

B retains private operational experience according to its own policy. Only authorized evidence or derived knowledge crosses the interface. An echo is not an unrestricted export of the intelligence that produced it.

## 6. Site X: growing cross-system intelligence

Repeated interactions may produce assets that cannot be adequately described as improvements to either endpoint alone:

| Asset | Example | Qualification requirement |
|---|---|---|
| Shared vocabulary | Agreed meaning of a capability term | Contextual semantic tests |
| Perspective mapping | A's intent to B's local attributes | Downstream localization coverage |
| Qualified link | A requirement related to B's capability | Evidence, scope, expiry |
| Interaction protocol | Structured calling and echo schema | Compatibility and authorization |
| Cooperation method | Reusable sequence of calls and checks | Repeated outcome verification |
| Organizational structure | Qualified composition of specialist units | Lifecycle, cost, and responsibility tests |

The cross-system structure may grow from a single qualified mapping into a collection of methods and eventually a reusable interaction organization. Such progression is a research hypothesis, not an inevitable consequence of communication.

The cross-system site must preserve directionality. A mapping from A to B need not be invertible, and a successful cooperation method need not transfer to a third system without adaptation.

## 7. Cross-system perspective translation as a growth bridge

The CPTU described in [DSMEI-007](DSMEI-007-Cross-System-Perspective-Translation-Intelligence.md) is a concrete bridge between the three sites. A learns to express its intent, B learns to interpret local applicability, and X may retain a qualified mapping between their perspectives.

These are different learning targets. A shared mapping should not silently overwrite either local ontology. A mapping record should specify source and target versions, context, constraints, uncertainty, evidence, and the conditions under which it must be requalified.

Differential trees can organize explicit mapping methods and counterexamples. ANN or Transformer models may learn from authorized historical trajectories. Their outputs remain candidate translations until structurally and operationally qualified. See [DSMEI-008](DSMEI-008-Differential-Tree-Based-Translation-and-Method-Dispatch.md) and [DSMEI-009](DSMEI-009-ANN-and-Transformer-Based-Perspective-Translation.md).

## 8. Growth through residuals and differential localization

A residual identifies a difference between the desired and observed interaction outcome. It may arise from missing evidence, an unsuitable calling method, an incomplete translation, a local execution limitation, or a disagreement about the objective.

Residual localization should precede structural modification. A failed interaction does not justify simultaneous uncontrolled changes to all three sites. A useful controlled experiment freezes two sites while testing a candidate change at the third, followed by joint tests for interaction effects.

A local differential tree may inherit a previously qualified method under a new context as a provisional candidate. Weak evidence inheritance, in the sense explored by NCII, can guide exploration but must not be treated as proof of applicability. Two-Ways CCC may help identify common structure and relevant differences where the comparison perspective is qualified. Neither mechanism guarantees correct generalization.

## 9. Two time scales and explicit–implicit co-growth

Immediate local updates and periodic aggregate learning have different operational characteristics.

Fast local growth may retain a counterexample, insert a qualified branch, or revise a dispatch condition. Slow aggregate learning may train a neural translation model, recalibrate scores, or identify recurrent interaction patterns. The actual update frequencies depend on evidence availability, drift, and cost.

Four complementary paths are proposed: verified explicit experience to neural training; neural candidate extraction to explicit methods; explicit qualification of neural outputs; and neural guidance of unresolved explicit branches. Distillation is not automatic equivalence: the receiving representation requires its own validation.

Aggregate learning may occur locally, through authorized shared datasets, or through other governed learning arrangements. The architecture does not assume that federated learning or anonymization alone guarantees privacy.

## 10. Method learning and retention lifecycle

Each site separates method generation, execution, and verification. A proposed lifecycle is:

```text
Observation -> Candidate -> Qualified Trial -> Verified Method
            -> Versioned Retention -> Monitoring -> Revision / Retirement
```

A method may remain provisional when evidence is sparse. Verification should include applicability boundaries, relevant negative cases, resource cost, and downstream outcomes. A retained method should identify its dependencies and support rollback.

The lifecycle applies both to a local method and to a cross-system cooperation method. The latter additionally requires compatibility and governance checks. A local system may decline a shared update without ceasing to participate under an older compatible protocol.

## 11. Ownership, permissions, and growth interface

A proposed retention record is illustrated below. It is a conceptual schema, not a finalized specification.

```json
{
  "candidate_id": "growth-016-001",
  "site": "X_AB",
  "asset_type": "perspective_mapping",
  "source_versions": {"A": "a1", "B": "b3"},
  "method_ref": "mapping:portable-work:v2-candidate",
  "evidence_refs": ["authorized:trial-17"],
  "applicability": "portable office work",
  "status": "candidate",
  "uncertainty": "not yet calibrated",
  "retention_authority": "joint-policy-ab",
  "expiry_policy": "requalify on perspective change",
  "rollback_ref": "mapping:portable-work:v1"
}
```

The interface should distinguish permission to execute, disclose, retain, train, and redistribute. These permissions are not interchangeable. Evidence references must not reveal private information merely by being shared. Retention and deletion policies should be enforced at each authorized site.

## 12. Distributed control and compatibility

Each system retains authority over its local resources, methods, and commitments. Cross-system control governs only agreed interaction boundaries. A shared control plane may be distributed and need not become a permanent central conductor.

Version negotiation, bounded trials, idempotent updates, and explicit acceptance records can reduce incompatible growth. If a perspective changes, dependent mappings may be marked stale rather than silently reused. If a shared update is rejected, the parties may negotiate an alternative, retain a compatible older version, or suspend the affected interaction.

Growth budgets should account for storage, verification, maintenance, computation, and human review. Repeated low-value interactions should not generate unlimited new methods or branches.

## 13. Bottom-up laboratory: portable work equipment

Consider a synthetic buyer system A and supplier system B. A expresses a need for equipment suitable for mobile office work. B organizes products by weight, battery test conditions, connectivity, and price. Initially the systems share no qualified mapping for the phrase 'all-day mobile work'.

Round 1: A calls with a broad phrase. B returns a partial echo because battery claims use different test conditions. A retains a residual rather than treating the partial response as a rejection.

Round 2: A generates a more explicit driver: at most 1.5 kg, at least eight hours under a specified workload, and a defined price ceiling. B localizes eligible products and reports which battery evidence matches the workload. The parties verify the interpretation against a synthetic ground-truth catalog.

Round 3: A proposes retaining the more precise driver method. B proposes a local evidence-qualification method for battery claims. X proposes a context-specific mapping from the original phrase to a candidate constraint template, with thresholds supplied by A rather than asserted as universal semantics.

A later request for video editing is a counterexample to unqualified reuse of the office-work mapping. It triggers a new context branch rather than a global replacement of the previous mapping.

This example illustrates three distinct updates from one trajectory. No actual market data, measured performance, or empirical outcome is claimed.

## 14. Reference growth algorithm

```python
def retain_growth(trajectory, sites, policies):
    results = {}
    for site in sites:
        view = policies[site.id].authorized_view(trajectory)
        candidates = site.extract_candidates(view)
        results[site.id] = []
        for candidate in candidates:
            if not policies[site.id].permits_retention(candidate):
                continue
            trial = site.qualify(candidate, view)
            if trial.status == "verified" and site.budget_allows(trial):
                if site.is_shared and not site.required_acceptances(trial):
                    site.defer(trial)
                    continue
                results[site.id].append(site.commit_versioned(trial))
            elif trial.status == "provisional":
                site.defer(trial)
    return results
```

This pseudocode describes responsibility boundaries, not a runnable implementation. A production design requires transaction semantics, access controls, evidence validation, failure recovery, and dependency tracking. Qualification may require subsequent experiments rather than the current trajectory alone.

## 15. From shared experience to FIU and recursive organization

A repeatedly verified interaction path may be distilled into a Flow Intelligence Unit with a defined task, callable interface, applicability conditions, and evidence-linked verification. The FIU can encapsulate cooperation without requiring every underlying algorithm to be retrained.

A retained FIU may itself participate in Mountain-Echo as a higher-granularity intelligence unit. This creates a possible recursive route from local experience to cross-system method and then to new intelligence organization. The route must remain subject to qualification, permissions, and cost constraints.

MTE means **Minimal Threshold Evolution**: the proposed route seeks the smallest justified structural change that enables a new capability. MET means **Method Evolution and Transfer**: qualified methods may evolve and transfer across contexts or units. The two concepts are complementary but not interchangeable.

## 16. Evaluation and controlled Delta experiments

The proposed laboratory compares frozen systems, A-only growth, B-only growth, X-only growth, independent A+B growth, and full three-site growth. A centralized learning baseline should receive equivalent authorized information and comparable resource budgets. A factorial design over the three growth switches can estimate interaction effects rather than assuming additive benefits.

Use temporally ordered training and evaluation episodes, held-out contexts, and explicit perspective changes. Record task success, constraint violations, recall, communication volume, latency, verification cost, retention cost, method reuse, adaptation delay, and stale mapping failures. Measure total lifecycle cost rather than only inference time.

Evaluate whether shared growth improves new interactions beyond local growth alone. Test whether removal of a shared mapping degrades performance, and whether a qualified replacement restores it. Include repeated and novel tasks, negative cases, and resource-constrained conditions. Report uncertainty across repeated runs and disclose all excluded or missing outcomes.

## 17. Testable hypotheses and limitations

| ID | Hypothesis | Evidence against the hypothesis |
|---|---|---|
| H016-1 | Local retention improves repeated tasks under stable contexts. | No improvement or increased constraint violations at matched cost. |
| H016-2 | Qualified cross-system mappings improve reuse beyond A+B local growth. | No incremental benefit on held-out interaction episodes. |
| H016-3 | Local differential updates reduce adaptation delay after perspective changes. | Equal or slower recovery than periodic retraining at matched quality. |
| H016-4 | Site-specific residual localization reduces unnecessary structural updates. | No reduction in maintenance cost or poorer task performance. |
| H016-5 | Verified interaction paths can be distilled into reusable FIUs economically. | Distillation and maintenance costs exceed reuse benefits over the specified horizon. |

These hypotheses are untested. Thresholds, workload distributions, and evaluation horizons should be fixed before experiments. Three-site growth may be unnecessary for one-off interactions, may amplify incompatible assumptions, or may cost more than centralized learning. Shared assets can become stale, biased, or strategically distorted. Echo scores are not truth scores, and missing echoes are not negative evidence. Independent growth also complicates attribution and version compatibility.

Related work includes distributed and continual learning, federated learning, organizational learning, ontology alignment, multi-agent coordination, and knowledge management. This paper proposes a structural synthesis; it does not establish academic priority or superiority over these fields. A systematic literature review remains open.

## 18. Conclusion and relay directions

In-situ computation activates intelligence where it is qualified to execute. In-situ growth retains new intelligence where its responsibility, evidence, and ownership justify retention. Three-Site Intelligence Growth adds a further possibility: interaction may generate reusable intelligence between independently growing systems.

The central research proposition is that independent growth and qualified cooperation can reinforce each other without requiring global structural isomorphism. The cross-system site provides a potential home for shared vocabulary, mappings, cooperation methods, and emerging organizations. Its value must be established through controlled experiments, not inferred from the architecture alone.

**Compute where qualified; retain where justified; generalize where verified; share where authorized.**

### Repository relay references

The following are planned or companion repository assets; forward references may not yet exist in v0.1.0 development.

- [DSMEI-003 — Independent Growing Intelligence Systems](DSMEI-003-Independent-Growing-Intelligence-Systems.md)
- [DSMEI-017 — Human Interaction as a Biomimetic Foundation](DSMEI-017-Human-Interaction-as-a-Biomimetic-Foundation.md)
- [DSMEI-025 — Growing Interaction Protocols and Shared Intelligence](DSMEI-025-Growing-Interaction-Protocols-and-Shared-Intelligence.md)
- [SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md](../specs/SPEC-013-Brain-Unit-Interaction-Primitives-and-Dynamic-Calling-Paths.md)
- [SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md](../specs/SPEC-014-Growing-Interaction-Protocol-and-Intelligence-Interoperability.md)
- [EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md](../examples/EX-008-Interaction-Driven-Language-Growth-and-Semantic-Qualification-Lab.md)
- [EXT-012-Recursive-Multi-System-Composition-and-Collective-Intelligence-Orchestration.md](../extensions/EXT-012-Recursive-Multi-System-Composition-and-Collective-Intelligence-Orchestration.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
