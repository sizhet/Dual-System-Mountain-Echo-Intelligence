# DSMEI Concept Registry

**Dual-System Mountain-Echo Intelligence (DSMEI)**  
**Registry version:** 0.1.0 (proposed research baseline)  
**Status:** Research registration; not operational certification

## 1. Purpose

This registry establishes a stable conceptual vocabulary for cross-system localization, qualified interaction, method learning, and recursive intelligence organization. It is an interface between research language and future machine-readable intelligence assets, not merely an alphabetical glossary.

A concept identifies a meaning and responsibility. A structure implements one or more responsibilities; a method performs a procedure; a perspective defines a view under which subjects are localized or compared. These objects require separate registry records and qualification.

## 2. Identification and record contract

The local identifiers `DSMEI-C-001` through `DSMEI-C-048` are proposed stable concept identifiers. They are not globally allocated UTNs. A future UTN resolver may map these identifiers to a wider namespace without changing their local identity. Names and aliases are discovery aids, not proof of semantic equivalence.

Each table row records an identifier, canonical name, definition and responsibility, boundary, and related concept IDs (numeric suffixes refer to this registry). All records initially have evidence maturity **PROPOSED**, qualification outcome **NOT_ASSESSED**, and operational lifecycle **CANDIDATE** where an operational interpretation is applicable. For purely descriptive concepts, operational lifecycle is not applicable. The existence of an illustrative example does not automatically change these defaults.

Future evidence records must specify the claim, scope, version, experiment, provenance, limitations and qualification outcome. Evidence maturity, qualification outcome and operational lifecycle are independent dimensions. A bounded experiment may support a claim without qualifying deployment.

## 3. Foundational interaction concepts

| ID | Canonical concept | Definition and responsibility | Boundary | Related IDs |
|---|---|---|---|---|
| DSMEI-C-001 | Independent Intelligence System | A system with locally governed representations, methods, resources and execution authority. | Independence does not require physical isolation or identical internal architecture. | 002, 006, 028 |
| DSMEI-C-002 | Subject | An entity, event, problem or other object of localization and evaluation. | A subject need not be an executable system. | 003, 004 |
| DSMEI-C-003 | Perspective | A scoped semantic view for representing, localizing or comparing subjects. | Not merely a field name or embedding coordinate. | 004, 011, 012 |
| DSMEI-C-004 | Localization | Identification of a relevant region, candidate set or responsibility under a perspective. | Localization is not final qualification. | 003, 005, 019 |
| DSMEI-C-005 | Mountain-Echo | Bounded calling, echoing and grouping to discover relevant intelligence or subjects. | Not indiscriminate broadcast; no assumed complexity advantage. | 004, 013, 015, 017 |
| DSMEI-C-006 | Dual-System Mountain-Echo | Qualified interaction across two independently governed systems with potentially different perspectives. | Caller and responder are temporary roles. | 001, 005, 011 |
| DSMEI-C-007 | Multi-System Mountain-Echo | Extension to multiple systems, including pairwise and joint interactions. | Pairwise compatibility does not establish joint feasibility. | 006, 029, 030 |
| DSMEI-C-008 | Seed | A structured initiating intelligence requirement, including objective, context and constraints. | A query is one possible seed expression, not its definition. | 009, 010, 013 |
| DSMEI-C-009 | Delta | A versioned change to evidence, semantics, resources, authority or structure. | A change is not necessarily an unresolved problem. | 010, 036 |
| DSMEI-C-010 | Residual | A localized unresolved requirement, discrepancy, uncertainty or responsibility gap. | Not necessarily failure; may justify deferral. | 008, 009, 018, 037 |

## 4. Cross-system semantic and calling intelligence

| ID | Canonical concept | Definition and responsibility | Boundary | Related IDs |
|---|---|---|---|---|
| DSMEI-C-011 | Intelligence Handshaking Profile (IHP) | Authorized projection of a system's identity, perspectives, capabilities, contracts and version information. | Self-description is not verified capability; not disclosure of the whole internal structure. | 001, 012, 028 |
| DSMEI-C-012 | Caller-Side Perspective Mapping | Caller responsibility for selecting and qualifying the target perspective appropriate to its task. | Translation computation may be delegated; responsibility and deployment differ. | 003, 011, 014 |
| DSMEI-C-013 | Generalized Calling Driver | Structured invocation representation derived from a seed, delta or residual. | A prompt is one driver form; a driver is not its generation method. | 008, 014, 016 |
| DSMEI-C-014 | Cross-System Perspective Translation Unit (CPTU) | Candidate secondary structure for perspective selection, driver translation and localization method generation. | Translation proposals require scope-specific semantic qualification. | 012, 013, 025 |
| DSMEI-C-015 | Echo | Correlated response carrying scoped evidence, status, provenance and version information. | Silence is not a negative echo; echo count is not independent evidence count. | 005, 017, 020 |
| DSMEI-C-016 | Calling Driver Intelligence (CDI) | Intelligence for generating, selecting and adapting calling drivers. | Distinct from target localization and responder execution. | 013, 014, 019 |
| DSMEI-C-017 | Per-Node Echo Intelligence | Local admission, interpretation, method dispatch, execution and response qualification. | A responder retains authority over its own capabilities and disclosure. | 015, 020, 028 |
| DSMEI-C-018 | Adaptive Recalling | Bounded follow-up calling directed at localized residuals or changed evidence. | Not automatic repetition; stopping does not imply resolution. | 009, 010, 019 |
| DSMEI-C-019 | Calling Control Plane | Selection of calling mode, dispatch, budget, authority checks and stopping policy. | Not a substitute for domain methods or independent verification. | 004, 016, 018, 020 |
| DSMEI-C-020 | Echo Qualification | Assessment of semantic applicability, provenance, freshness, authority and response contract. | A high score cannot compensate for a mandatory gate failure. | 015, 017, 022 |

## 5. Evidence and structural intelligence

| ID | Canonical concept | Definition and responsibility | Boundary | Related IDs |
|---|---|---|---|---|
| DSMEI-C-021 | Echo Integration and Grouping | Organization of admitted echoes into subject, perspective and evidence groups. | Preserve conflicts and missing evidence rather than forcing consensus. | 015, 020, 022, 023 |
| DSMEI-C-022 | Two-Ways CCC | Bidirectional structural comparison for identifying commonality and directional differences under qualified perspectives. | Set overlap is only an illustration; structural commonality does not establish statistical independence or covariance. | 003, 021, 024 |
| DSMEI-C-023 | Differential Tree | Hierarchical differentiation for localization, dispatch, exclusion and residual discovery. | Partition boundaries can distort localization; not inherently a scoring model. | 004, 010, 024 |
| DSMEI-C-024 | Scoring Tree with Uncertainty | Structured multi-perspective evaluation with explicit dependency and uncertainty propagation. | Scores are not truth probabilities without calibration; covariance requires statistical assumptions. | 021, 022, 023, 036 |
| DSMEI-C-025 | Secondary Intelligence Structure | A separately organized intelligence responsibility supporting a primary structure or task. | Primary and secondary are relative roles, not permanent hierarchy. | 014, 037, 038 |
| DSMEI-C-026 | Explicit Intelligence | Inspectable rules, contracts, methods and structural representations. | Inspectability does not imply correctness. | 027, 034 |
| DSMEI-C-027 | Implicit Intelligence | Learned capabilities whose operational knowledge is not fully expressed as explicit methods. | Behavioral agreement does not establish independent evidence or extracted-rule correctness. | 026, 034 |
| DSMEI-C-028 | Three-Site Intelligence Growth | Local growth at caller and responder plus authorized shared cooperation intelligence. | Shared site is logical, not necessarily a central server; sharing is not automatic. | 001, 011, 017, 033 |

## 6. Cooperation and recursive organization

| ID | Canonical concept | Definition and responsibility | Boundary | Related IDs |
|---|---|---|---|---|
| DSMEI-C-029 | Mutual Matching | Qualification of both directional applicability relations between independent participants. | Mutual matching does not imply consent or global allocation feasibility. | 006, 030, 031 |
| DSMEI-C-030 | Collective Resource Allocation | Selection of jointly feasible assignments under capacity, authority and objective constraints. | Local eligibility does not imply global feasibility. | 007, 029, 031 |
| DSMEI-C-031 | Recursive Intelligence Composition | Formation of a composite system capable of participating in higher-level qualified interactions. | Member, edge and composite qualification are separate. | 007, 030, 032 |
| DSMEI-C-032 | Flow Intelligence Unit (FIU) | Encapsulation of flow intelligence with scoped responsibilities, interfaces and reusable methods. | A temporary calling path is only an FIU candidate until qualified. | 031, 035, 039 |
| DSMEI-C-033 | Collective Intelligence Production | Production of qualified task outcomes, local learning and reusable cooperation intelligence. | Successful cooperation is not proof of a reusable method. | 028, 034, 040 |
| DSMEI-C-034 | Bidirectional Distillation | Explicit-to-implicit experience transfer and implicit-to-explicit candidate extraction, with qualification and growth assistance. | Transfer and assistance are distinct; shared training roots do not provide independent corroboration. | 026, 027, 035 |
| DSMEI-C-035 | Method Learning | Generation, execution, verification and justified retention of methods. | Parameter adjustment is one possible mechanism, not the entire responsibility. | 032, 033, 041 |
| DSMEI-C-036 | Intelligence Dependency Graph (IDG) | Typed dependencies supporting impact localization, freshness checks and targeted requalification. | Historical lineage is not executable dependency. | 009, 024, 039 |
| DSMEI-C-037 | Intelligence Responsibility Residual | An unresolved gap, overlap, bottleneck or misallocation of intelligence responsibility. | Does not automatically justify creating a new structure. | 010, 025, 038 |
| DSMEI-C-038 | Intelligence Responsibility Discovery | Identification and evaluation of repair, reuse, reallocation, extraction, merge, retirement or deferral options. | Candidate discovery is not qualification or economic justification. | 025, 037, 042 |
| DSMEI-C-039 | Conditional Intelligence Inheritance | Reuse of qualified intelligence components under explicit applicability, dependency and authority conditions. | Inheritance does not automatically transfer permissions or all mother-method dependencies. | 032, 036, 040 |
| DSMEI-C-040 | Collective Learning | Learning cooperation and organization methods from qualified collective experience. | Not merely aggregation of individual outputs. | 033, 035, 039 |

## 7. Evolution, language and governance

| ID | Canonical concept | Definition and responsibility | Boundary | Related IDs |
|---|---|---|---|---|
| DSMEI-C-041 | Method Evolution and Transfer (MET) | Research framework for separating method generation, execution, verification and transfer. | MET is not MTE. | 035, 039, 042 |
| DSMEI-C-042 | Minimal Threshold Evolution (MTE) | Research principle for justified evolutionary intervention at a minimal sufficient threshold. | Not a claim of globally minimal code change or a universal optimization rule. | 038, 041, 043 |
| DSMEI-C-043 | Open-Ended Intelligence Evolution | Continued expansion and revision of qualified capabilities, methods and organization. | Research openness does not authorize unbounded computation or proliferation. | 035, 040, 042 |
| DSMEI-C-044 | Universal Type and Name (UTN) | Proposed identification and type organization for reusable intelligence objects. | Stable naming is not semantic equivalence or global identity resolution. | 003, 011, 045 |
| DSMEI-C-045 | Interaction-Driven Language Growth | Growth of shared symbols, qualified meanings and compositional calling expressions through interaction. | Requires bootstrap communication; human language origin analogy remains a hypothesis. | 012, 013, 044 |
| DSMEI-C-046 | Intelligence-Ready Asset (IRA) | Versioned algorithm or method with responsibility, applicability, interface, verification and governance descriptors. | Registration or wrapping does not establish qualification. | 025, 035, 047 |
| DSMEI-C-047 | In-Situ Computation and Growth | Computation where qualified and retention where responsible, justified and authorized. | Moving requests rather than assets is conditional on cost, privacy and applicability. | 017, 028, 046 |
| DSMEI-C-048 | Collective Power | Task-relative potential of complementary intelligence that may be localized and organized. | Potential capability is not realized collective intelligence or available capacity. | 030, 031, 040 |

## 8. Canonical aliases and prohibited conflations

| Expression | Resolution rule |
|---|---|
| Mountain-Echo / Mountain Echo / 喊山 | Lexical aliases of C-005 within this research context. |
| DSMEI | C-006 when naming the core interaction concept; also the repository/framework name. |
| CPTU | C-014; do not expand as a generic translation model. |
| CDI | C-016; qualify the namespace when another project uses the acronym. |
| MTE | Minimal Threshold Evolution, C-042; never Method Evolution and Transfer. |
| MET | Method Evolution and Transfer, C-041; never Minimal Threshold Evolution. |
| CCC | Retain the established SI term; do not invent an expansion or replace it with set intersection. |
| Prompt | A possible calling-driver representation, not an alias for C-013. |
| Agent / Brain Unit / FIU | Related research objects; not unconditional synonyms. |
| Confidence / score / probability | Distinct quantities unless a qualified calibration contract establishes a mapping. |

## 9. Semantic relationships and versioning

Use typed relations such as `related_to`, `specializes`, `supports`, `contrasts_with`, `implemented_by`, and `qualified_mapping_to`. The related-ID columns above are navigational `related_to` links only. They must not be imported into the IDG as executable dependencies.

A spelling correction can retain the same concept identity and increment the record revision. A material scope change requires a new semantic version, an explicit delta, and review of dependent contracts. A meaning split may require new identifiers and a supersession mapping. Retired identifiers must not be silently reassigned. Cross-system mappings should be directional, context-bound, versioned and independently qualified; transitive semantic equivalence must not be assumed.

## 10. Cross-repository research responsibility

DSMEI is the primary home for qualified cross-system interaction. MET owns the deeper method-learning and transfer research; SISL owns secondary structure and responsibility separation; NCII owns conditional inheritance; FIU owns recursive flow encapsulation; EFI owns open-ended evolution; BUSI owns partner intelligence, collective learning and growing organization. These are research responsibility links, not claims of interoperability or completed implementation.

One Primary Research Home, Multiple Qualified Research Links.

## 11. Qualification and evidence policy

A proposed concept may be useful before its corresponding mechanism is implemented. Record evidence at the claim level, including synthetic versus empirical data, comparator, assumptions, failures and unresolved residuals. Do not promote all concepts associated with a successful example. Do not infer execution authority from a PASS outcome. The registry currently makes no claim of autonomous language emergence, distributed method learning or demonstrated open-ended evolution.

The intended companion files are `INTELLIGENCE-STRUCTURE-REGISTRY.md`, `METHOD-REGISTRY.md`, `PERSPECTIVE-REGISTRY.md`, `QUALIFICATION-AND-EVIDENCE-REGISTRY.md`, and `DSMEI-REGISTRY.json`. Their records should reference these local IDs after consistency review rather than duplicate definitions. Their availability is not asserted here.

## 12. Open residuals and acceptance criteria

- Test whether stable concept identifiers reduce ambiguity in cross-system mappings relative to ordinary versioned schema catalogs.
- Develop qualified directional mappings between independently maintained vocabularies, including counterexamples with identical names and different meanings.
- Separate lexical, semantic and executable dependency changes in an incremental registry.
- Evaluate whether residual-driven vocabulary growth improves held-out task coverage without increasing semantic errors.
- Establish a machine-readable schema, referential integrity checks, migration rules and authority controls before operational use.

Release review should check unique identifiers, resolved local references, canonical acronym expansions, explicit scope boundaries and consistent evidence status. This document is a proposed R0 research registry, not a running resolver, semantic equivalence engine or qualification service.

**Guiding principle:** Register concepts for discovery; qualify meanings for interaction; qualify implementations for execution; evolve all three without conflating their identities.
