# SPEC-012 — Interaction-Driven Language Growth and Semantic Qualification

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Target release:** v0.1.0  
**Status:** Proposed engineering specification; not an experimentally validated implementation  
**Dependencies:** SPEC-003 through SPEC-010; DISC-008 (Caller-Side Perspective Mapping and Intelligence Handshaking)

## 1. Purpose and scope

This specification defines how independently governed intelligence systems MAY develop shared semantic interfaces through repeated, qualified interactions. It treats language as a medium for activating local intelligence, rather than requiring the transfer of all intelligence underlying an expression.

The proposed mechanism is inspired by human communication but does not establish a historical account of human language origins. The engineering hypothesis is narrower: repeated interaction, directional residuals, and controlled semantic qualification can produce reusable communication conventions that improve task performance under bounded resources.

MUST, SHOULD, and MAY indicate requirements, recommendations, and permitted alternatives within this proposed specification. Field names are logical contracts, not a frozen wire schema.

## 2. Independence and semantic responsibility

Systems A and B MUST retain authority over their own subject representations, perspectives, methods, and execution. Shared semantics need not imply identical internal representations.

A caller MUST own task-level perspective selection and qualification of the intended meaning, following DISC-008. The responder MUST qualify local interpretation, authorization, applicability, and evidence. Physical translation MAY be delegated without transferring task-level responsibility.

An Intelligence Handshaking Profile (IHP) advertises authorized semantic capabilities and versions. Advertised meanings are not automatically verified partner intelligence. Interaction evidence is required before promoting a candidate mapping to a qualified reusable mapping.

## 3. Language as an intelligence activation medium

An expression MAY refer to a subject, event, constraint, CCC structure, perspective, operation, method, or composition. Natural-language strings are only one representation of such expressions. A compact token can activate a substantial local method if its meaning, context, and applicability have been qualified.

Let an interpretation candidate be represented by:

`I_B(e,c,v) -> (p_B, d_B, q, u)`

where e is an expression, c is context, v identifies semantic and profile versions, p_B is a local perspective, d_B is a local driver, q is qualification evidence, and u describes uncertainty. Uncertainty need not be a probability.

Successful parsing alone MUST NOT authorize execution. The resulting driver remains subject to SPEC-006 and SPEC-008 admission and execution controls.

## 4. Proposed language-growth stages

| Stage | Capability | Promotion evidence |
|---|---|---|
| G0 — Pre-language interaction | Structured probes and observable echoes using an agreed minimal transport | Correlated, interpretable observations |
| G1 — Association | Candidate association between a signal and a local subject or action | Repeated context-specific association |
| G2 — Shared semantic qualification | Task-bounded agreement on a meaning | Positive and contrastive tests |
| G3 — Growing vocabulary | Versioned reusable semantic entries | Successful held-out reuse and maintenance |
| G4 — Compositional language | Qualified combinations of semantic entries | Composition tests, including counterexamples |
| G5 — Method and meta-language | Expressions referring to methods, applicability, and semantic evolution | Verified method invocation and controlled semantic change |

These are capability stages, not a mandatory chronological ladder. Different vocabulary entries MAY occupy different stages. Regression, branching, and retirement are permitted. A minimal bootstrap transport and shared observation protocol MUST be explicitly documented; G0 does not assume communication without any prior convention.

## 5. Interaction-driven semantic learning loop

```mermaid
flowchart TD
    A[Seed and task context] --> B[Candidate expression and caller-side mapping]
    B --> C[Authorized calling driver]
    C --> D[Responder interpretation and local qualification]
    D --> E[Qualified echo or explicit residual]
    E --> F[Grouping and semantic comparison]
    F --> G{Meaning sufficiently qualified?}
    G -->|No, budget remains| H[Directional semantic residual]
    H --> B
    G -->|Yes| I[Candidate vocabulary entry]
    I --> J[Independent contrastive and reuse tests]
    J --> K[Versioned retention or rejection]
    G -->|No, budget exhausted| L[Defer with open residual]
```

A single successful response MAY create a candidate association but MUST NOT by itself establish general semantic equivalence. Qualification SHOULD include distinct contexts and negative controls. The caller MUST preserve unresolved ambiguity rather than silently selecting a convenient interpretation.

## 6. Residual-driven semantic differentiation

Semantic residuals identify the difference between intended meaning and locally qualified interpretation or observable outcome. A residual SHOULD include direction, context, affected semantic entry, evidence, and a proposed next discrimination test.

Residual classes include unknown referent, unit mismatch, scope mismatch, perspective mismatch, threshold mismatch, ambiguous composition, method applicability mismatch, version drift, and unavailable evidence. Authorization denial is a separate condition and MUST NOT be treated as a semantic defect to circumvent.

A semantic residual MAY trigger a narrower calling seed under SPEC-003 and SPEC-007. For example, an ambiguous duration term can be differentiated by requesting measurement conditions and a unit rather than repeating the entire original query.

Two-Ways CCC MAY support comparison by separating qualified common components from directional differences. The comparison method and its applicability MUST be recorded; apparent commonality is not proof of equivalent meaning.

## 7. UTN-based growing vocabulary

A Universal Type and Name (UTN) reference SHOULD provide a stable typed identity for a semantic object. Human-readable labels, local aliases, and translations MAY vary independently of that identity.

Each vocabulary entry SHOULD contain an identifier, version, semantic type, local mappings, scope, constraints, examples, counterexamples, qualification status, evidence references, ownership, and dependencies. Identical spelling MUST NOT imply identical identity. Different labels MAY refer to the same qualified object within a documented scope.

The registry MUST support candidate, qualified, suspended, deprecated, and rejected states. A candidate MUST NOT be silently promoted by frequency of use. A deprecated entry MAY remain available for historical replay, subject to authorization and retention policy.

## 8. Semantic entry interface

The following synthetic example describes a bounded convention between a buyer and a supplier. It is illustrative, not a deployed schema.

```json
{
  "semantic_id": "utn:example:measured-battery-runtime",
  "version": "1.0.0",
  "type": "measurement-perspective",
  "labels": ["battery runtime", "runtime_standard_workload"],
  "scope": {"subject_type": "laptop", "protocol": "synthetic-workload-v1"},
  "unit": "hour",
  "caller_mapping_ref": "mapping:A:runtime:v1",
  "responder_mapping_ref": "mapping:B:runtime:v1",
  "qualification": {
    "status": "candidate",
    "evidence_refs": [],
    "required_tests": ["unit", "workload", "threshold", "held-out-reuse"]
  },
  "owners": ["system:A", "system:B"],
  "sharing_scope": "authorized-partners",
  "dependencies": ["profile:B:v3", "protocol:synthetic-workload-v1"]
}
```

Local mapping references need not expose private implementations. Evidence references MUST be resolvable by authorized verifiers or accompanied by an explicitly stated verification limitation.

## 9. Semantic qualification contract

Qualification MUST be bounded by task, context, version, and evidence. A semantic entry SHOULD pass the following checks where applicable: identity and type alignment; units and measurement protocol; constraints and scope; positive and negative examples; local method applicability; composition behavior; independent or held-out verification; authorization and provenance.

A useful formal abstraction is `Q(e,A,B,c,v,E) -> {qualified, partial, unknown, rejected}`. E denotes admissible evidence. This is a semantic qualification result, distinct from the seven Echo Status values defined in SPEC-008. A qualified expression may produce a NEGATIVE echo because the target condition is false.

Task-qualified consensus does not establish universal semantic equivalence. Conflicting interpretations MUST be retained as explicit branches or residuals until resolved. A confidence score is not a substitute for evidence.

## 10. Compositional language and method language

A composition SHOULD specify typed operands, operators, scope, precedence, and qualification conditions. For example, a conjunction of price, weight, and runtime constraints requires each constraint to be interpreted correctly and the conjunction to preserve unknown values. Unknown runtime MUST NOT be converted into a passing or failing measurement without evidence.

Method language extends the vocabulary to method references, applicability predicates, input/output contracts, and verification requirements. A method expression MUST resolve to an authorized versioned asset before execution. Meta-language MAY express proposals to split, merge, rename, or revise semantic entries. Such proposals MUST undergo qualification and governance before changing active meanings.

The ability to describe a method does not establish the ability to execute it. The ability to execute a method does not establish its suitability for a particular task.

## 11. Three-site semantic growth

| Site | Primary responsibility |
|---|---|
| A | Caller-side mappings, expression generation, task semantics, and verified partner knowledge |
| B | Local interpretation, local vocabulary, method applicability, and authorized IHP evolution |
| X | Jointly qualified semantic contracts, shared vocabulary, and reusable interaction conventions |

Site X is a logical growth site, not necessarily a centralized service. Shared entries require authorized retention and explicit ownership. Private local semantics MAY remain private. Joint qualification MUST NOT grant either party unrestricted access to the other's data or methods.

## 12. Explicit–implicit co-growth

Explicit vocabulary registries and differential trees SHOULD support online lookup, contrastive localization, and incremental maintenance. ANN, Transformer, or LLM components MAY propose candidate expressions, mappings, and semantic differentiations using authorized histories.

The four flows of SPEC-005 apply: explicit qualified examples support implicit learning; implicit models propose explicit candidates; explicit contracts assist qualification of implicit outputs; implicit models guide explicit growth. Model agreement based on shared training evidence is not independent verification.

A learned semantic proposal MUST NOT bypass authorization, version checks, or contrastive testing. Offline training SHOULD exclude unauthorized content and preserve dataset provenance. The initial MVP MAY use deterministic mapping rules only.

## 13. Semantic delta and lifecycle management

Semantic changes MUST identify the base version, target version, change type, affected scope, and provenance. Changes MAY add an alias, refine a constraint, split a meaning, merge qualified equivalents, or retire an entry.

A dependency index SHOULD identify affected caller mappings, drivers, methods, and compositions. Incompatible changes MUST invalidate or suspend dependent qualifications until reverified. Stale version requests SHOULD receive an explicit version residual or use an authorized compatible historical version.

Rollback MUST restore a consistent version set rather than merely reverting a label. Cached entries MUST respect expiry and revocation. Incremental maintenance SHOULD be compared with full requalification for correctness and cost.

## 14. Bottom-up synthetic example

System A seeks a laptop costing at most $1,000, weighing at most 1.4 kg, and providing at least nine hours of battery runtime. System B has a catalog and local measurement methods. Both systems begin with a minimal agreed request/response envelope.

B advertises a field called runtime. A initially maps its battery requirement to that field, but a probe reveals that the field may represent an idle estimate rather than measured workload runtime. A records a perspective mismatch residual and requests the measurement protocol. B responds with an authorized protocol reference and the available measurement evidence.

A and B propose the semantic entry in Section 8. They test unit conversion, workload identity, threshold boundaries, and contrasting idle-only records. In a synthetic catalog, P1 costs $950, weighs 1.2 kg, and has ten hours of qualified runtime; P2 costs $800, weighs 1.7 kg, and has fourteen hours; P3 costs $850, weighs 1.3 kg, and has unknown qualified runtime. P1 passes, P2 fails the weight constraint, and P3 remains unresolved. A later synthetic qualified measurement of eleven hours for P3 permits local re-evaluation without repeating unrelated checks.

The reusable outcome is not merely the product selection. It is a candidate semantic convention, its mapping, its qualification procedure, and a residual-driven clarification method. These assets MAY be retained only after the specified tests pass. No empirical result is asserted by this example.

## 15. Language Scaling and computational economy

Language Scaling is operationalized here as growth in the range and reliability of intelligence activities that can be activated through qualified expressions, not simply growth in token count or vocabulary size.

For N comparable future interactions, a proposed retention decision may compare:

`N * (C_explore - C_reuse) > C_build + C_maintain`

Costs MUST use consistent units and include relevant qualification, storage, translation, and maintenance overhead. Quality, safety, and authorization are separate gates; savings cannot compensate for failed mandatory constraints. The inequality is a planning heuristic, not a measured result.

Evaluation SHOULD report task success, semantic error rate, unknown preservation, clarification rounds, latency, transmitted bytes, maintenance cost, and coverage of qualified meanings. Baselines SHOULD include fixed schema mapping, repeated natural-language clarification, and static dictionary reuse under equal budgets and information access. Vocabulary simplification and retirement are legitimate forms of growth.

## 16. MVP acceptance tests

All tests below are proposed and unexecuted.

| ID | Test | Expected acceptance condition |
|---|---|---|
| AT-01 | Bootstrap | Minimal shared transport assumptions documented |
| AT-02 | Candidate association | One successful probe does not promote a meaning |
| AT-03 | Unit mismatch | Incorrect units rejected or explicitly converted |
| AT-04 | Context mismatch | Idle estimate not accepted as workload measurement |
| AT-05 | Contrastive test | Counterexample distinguishes competing meanings |
| AT-06 | Unknown preservation | Missing runtime remains unresolved |
| AT-07 | Echo distinction | Qualified meaning can yield NEGATIVE echo |
| AT-08 | Composition | Typed conjunction preserves constraints and unknowns |
| AT-09 | Method reference | Unauthorized or incompatible method not executed |
| AT-10 | Version delta | Affected mappings suspended and selectively reverified |
| AT-11 | Rollback | Consistent historical semantic versions restored |
| AT-12 | Privacy | Private local representations not disclosed |
| AT-13 | Bounded recalling | Clarification stops at budget with explicit residual |
| AT-14 | Held-out reuse | Qualified entry evaluated on unseen contexts |
| AT-15 | Economic comparison | Quality and total costs reported against baselines |

The first MVP SHOULD implement G0–G3 with a small synthetic vocabulary, explicit mappings, and deterministic qualification. G4–G5 and learned mapping proposals are subsequent research extensions. Test thresholds SHOULD be preregistered before comparative evaluation.

## 17. Open residuals and research relay

Open questions include how much bootstrap convention is necessary, how to distinguish genuine semantic generalization from memorized associations, how to qualify recursive compositions, and how to manage competing conventions across multiple systems. Further work should examine semantic drift, incentive conflicts, vocabulary fragmentation, and the cost of maintaining shared meanings.

LMSI provides a related research home for Language Scaling and language-mediated structural intelligence. BUSI provides a related research home for growing partner knowledge, cooperation, and organization. DSMEI retains primary responsibility for the qualified interaction mechanism; cross-project links do not establish experimental validation.

**Guiding principle:** Language growth should increase the ability of independent systems to activate one another's qualified intelligence while preserving autonomy, explicit uncertainty, and the economics of interaction.
