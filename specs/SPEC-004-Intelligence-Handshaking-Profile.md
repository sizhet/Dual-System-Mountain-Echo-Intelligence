# SPEC-004 — Intelligence Handshaking Profile

**Project:** Dual-System Mountain-Echo Intelligence (DSMEI)  
**Version:** v0.1.0  
**Status:** Proposed engineering specification; not an implemented or validated protocol  
**Dependencies:** SPEC-001 (Reference Architecture), SPEC-002 (Independent System and Subject Model), SPEC-003 (Seed, Delta, and Residual Interface), DISC-008 (Caller-Side Perspective Mapping and Intelligence Handshaking)

## 1. Purpose and scope

The Intelligence Handshaking Profile (IHP) is an interaction-ready structural projection of an independently evolving intelligence system. It enables another system to discover what the publisher can do, which perspectives it exposes, what inputs it accepts, what evidence it can return, and under which conditions interaction is permitted.

The profile is not a complete representation of the publisher's intelligence. It is a deliberately bounded interface between independent systems. This specification defines profile semantics, discovery, qualification, authorization, versioning, delta maintenance and integration with Caller-Side Perspective Mapping. It does not prescribe a transport protocol, a universal ontology, or a particular differential-tree implementation.

## 2. Responsibility allocation

**The responder publishes its qualified capabilities; the caller learns how to use them; both sides verify the interaction.**

| Responsibility | Default owner |
|---|---|
| Publish and maintain the exposed profile | Publisher |
| Interpret the profile in the context of a task | Caller |
| Select and map target perspectives | Caller |
| Validate input against current local contracts | Responder |
| Execute authorized local methods | Responder |
| Interpret and integrate returned evidence | Caller |
| Negotiate unresolved semantics and shared contracts | Both parties |

Caller and responder are roles relative to an interaction, not permanent system types. A system may delegate mapping computation to an authorized service without transferring accountability for the suitability of its request. A responder may offer clarification without becoming responsible for solving the caller's entire mapping problem.

## 3. Profile as a structural projection

Let system B have internal intelligence state I_B(t). Its profile for audience a and purpose p is

$$P_B^{a,p}(t)=\Pi_{B,a,p}(I_B(t),K_B(t)),$$

where K_B denotes local governance and disclosure constraints. The projection is selective, potentially lossy and audience-dependent. It is not assumed invertible. Different audiences may receive different views of the same system.

A profile must distinguish absent, withheld, unknown and unsupported information. Omission is not evidence of absence of a capability. A publisher should expose the smallest sufficient projection for qualified interaction, including semantic constraints needed to prevent misleading interpretations.

## 4. Logical profile components

| Component | Required semantics |
|---|---|
| Identity | Stable system identifier, profile identifier, namespace and issuer |
| Version | Immutable revision, schema version and validity interval |
| Responsibility | Exposed responsibilities and explicit exclusions |
| Capability | Operations, applicability conditions and qualification references |
| Perspective | Exposed localization dimensions, types, units and semantic definitions |
| Calling interface | Accepted driver types, input contracts and constraints |
| Echo interface | Output contracts, evidence semantics and possible response statuses |
| Resource | Cost estimates, limits and service conditions, when available |
| Authorization | Policy references, audience and permitted purposes |
| Provenance | Issuer, evidence references and integrity metadata |
| Evolution | Delta support, compatibility and invalidation information |

A Universal Type and Name (UTN) reference may support discovery, but name equality alone does not establish semantic equivalence. A perspective identifier is scoped to its publisher unless a shared semantic contract explicitly establishes a broader scope.

## 5. Illustrative profile representation

The following JSON is a synthetic logical example, not a frozen wire schema. All identifiers and qualification references are illustrative.

```json
{
  "profile_id": "urn:example:catalog:buyer-view",
  "system_id": "urn:example:catalog",
  "issuer": "urn:example:catalog",
  "schema_version": "0.1.0",
  "revision": 7,
  "audience": "authorized-buyers",
  "issued_at": "2026-12-20T00:00:00Z",
  "valid_until": "2026-12-21T00:00:00Z",
  "capabilities": [{
    "id": "catalog.search",
    "qualification": {"status": "self_declared", "evidence_refs": []},
    "perspectives": ["price_usd", "mass_g", "battery_test_h"],
    "driver_contract": "urn:example:contract:search:v1",
    "echo_contract": "urn:example:contract:results:v1"
  }],
  "perspectives": [
    {"id": "price_usd", "type": "decimal", "unit": "USD", "definition": "listed item price, excluding tax and shipping"},
    {"id": "mass_g", "type": "integer", "unit": "g", "definition": "device mass excluding charger"},
    {"id": "battery_test_h", "type": "decimal", "unit": "h", "definition": "runtime under declared test protocol", "protocol_ref": "urn:example:test:runtime:v1", "missing_policy": "unknown"}
  ],
  "policy_ref": "urn:example:policy:buyer:v1",
  "delta_supported": true
}
```

A production binding must specify canonical serialization, integrity protection, authentication, field cardinalities, error handling and limits. The profile itself is not an authorization token.

## 6. Perspective contracts and mapping qualification

An exposed perspective should specify its subject type, semantic definition, value domain, units, reference frame, granularity, missing-value semantics and permitted operations where relevant. A publisher may expose a queryable view rather than disclose internal differential-tree partitions or index topology.

The caller constructs candidate mappings from its task perspective to the exposed target perspective. Each candidate should retain the source and target identifiers, transformation, assumptions, applicability, profile revision and qualification evidence. Exact unit conversion, conditional semantic translation and unsupported mapping must be distinguishable.

For example, kilograms to grams is an exact unit transformation under a compatible mass definition. A requirement for real-world battery runtime cannot automatically be equated with a laboratory benchmark. The caller must qualify the test protocol or preserve a residual.

## 7. Handshaking lifecycle

```mermaid
sequenceDiagram
    participant A as Caller A
    participant B as Responder B
    A->>B: Discover profile for purpose and audience
    B->>B: Authenticate and select permitted projection
    B-->>A: Profile revision and contracts
    A->>A: Validate profile and qualify perspective mappings
    A->>B: Qualified driver with profile revision
    B->>B: Recheck authorization and current contract
    B-->>A: Qualified echo or explicit residual
    A->>A: Integrate evidence and retain qualified mapping
```

The initial exchange may be replaced by a cached profile when its validity, audience and dependency conditions remain satisfied. A handshake is not required for every call. Discovery, profile retrieval and execution may use different authorized endpoints. A failed handshake must not silently trigger unrestricted broadcast.

## 8. Profile state and compatibility

A caller maintains a local state for each profile view: DISCOVERED, VERIFIED, USABLE, STALE, REVOKED or QUARANTINED. VERIFIED means authenticity and structural checks have passed; USABLE additionally requires task-specific applicability and authorization. Neither state proves that all capability claims are true.

A profile revision identifies a specific published view. Schema version identifies the representation contract. Changes to units, meaning, allowed operations, qualification or authorization may invalidate mappings even if the representation schema remains unchanged. Additive changes are not automatically compatible: a newly exposed capability may alter selection policies without invalidating existing mappings.

Calls should reference the profile revision and applicable contract versions. A responder must reject or explicitly negotiate incompatible requests rather than silently reinterpret them.

## 9. Profile Delta and incremental maintenance

A Profile Delta describes a transition between two revisions of the same authorized view. It must identify the base and target revisions, affected objects, operation semantics and integrity information. A production protocol should define atomic application and canonical digest verification.

```json
{
  "profile_id": "urn:example:catalog:buyer-view",
  "base_revision": 7,
  "target_revision": 8,
  "changes": [{
    "operation": "replace",
    "object_id": "battery_test_h",
    "field": "protocol_ref",
    "value": "urn:example:test:runtime:v2"
  }],
  "affected_contracts": ["urn:example:contract:results:v1"],
  "requires_requalification": ["battery_test_h"]
}
```

The caller checks identity, authorization, integrity and base revision before applying the delta. Duplicate delivery is idempotent. Missing or out-of-order deltas require reconciliation or an authorized full snapshot. Revocation overrides cached validity. A delta must never expose fields outside the current audience projection.

A dependency index links cached mappings, drivers and retained methods to the profile objects on which they depend. Invalidation propagates through those dependencies rather than indiscriminately rebuilding all mappings. If dependencies are incomplete, conservative requalification is required.

## 10. Residuals and failure semantics

Profile-related residuals include unknown perspective, ambiguous semantics, incompatible unit or reference frame, stale revision, insufficient qualification, authorization failure and resource mismatch. Each residual should identify its scope, supporting evidence, affected task and permissible next action.

Echo statuses follow the DSMEI distinction among POSITIVE, PARTIAL, NEGATIVE, UNKNOWN, NOT_UNDERSTOOD, NOT_AUTHORIZED and DEFERRED. These are semantic outcomes, not necessarily transport status codes. A timeout or missing profile is not negative evidence about the requested subject. A permission failure must not be bypassed through repeated calling.

## 11. Security and independent-system boundaries

A profile is untrusted input until authenticated and validated. The receiver must enforce size, depth, reference-resolution and processing limits. Descriptive fields are data, not executable instructions. Referenced methods must not execute merely because a profile advertises them.

Use authenticated channels, audience-bound disclosure, least privilege and local authorization checks at execution time. Avoid exposing private subjects, internal topology, credentials, proprietary methods or unnecessary resource details. Rate limits and bounded discovery protect both systems from excessive probing. Shared profiles may be cached or redistributed only under applicable permissions. Integrity verification establishes provenance, not the truth of capability claims.

## 12. Bottom-up example: buyer and catalog systems

A buyer system seeks a laptop costing at most USD 1,000, weighing at most 1.4 kg and providing at least nine hours of runtime. The catalog system exposes price in USD, device mass in grams and laboratory runtime in hours.

The buyer retrieves the catalog profile and maps the mass constraint to 1,400 g. It checks whether the listed-price definition satisfies its budget semantics and whether the battery test is suitable. If the runtime protocol is not qualified, the buyer issues a partial driver and retains a residual instead of asserting equivalence.

| Synthetic item | Price | Mass | Runtime | Conditional result |
|---|---:|---:|---:|---|
| P1 | 950 USD | 1200 g | 10 h | Qualifies if price and runtime semantics match |
| P2 | 800 USD | 1700 g | 14 h | Fails mass constraint |
| P3 | 850 USD | 1300 g | Unknown | Residual: runtime evidence needed |

When the catalog publishes revision 8 with a changed battery test protocol, the buyer requalifies runtime mappings while retaining unaffected mass mappings. No actual experiment or commercial catalog is represented here.

## 13. Computational economy

Compare blind calling and profile-assisted calling under equivalent task quality, permissions and workload. Let N be the number of calls, H the initial handshake cost, U the accumulated profile update cost, M the initial mapping cost, and c_b and c_q the mean end-to-end costs per blind and qualified call, including retries and verification. Profile assistance is economically favorable in this simplified model when

$$N(c_b-c_q)>H+U+M.$$

If c_b is no greater than c_q, this model offers no positive break-even point. Costs must include both systems, not merely the caller. Quality, latency, disclosure risk and maintenance effort should be measured separately. Repeated stable interactions are a plausible favorable workload; one-off calls or rapidly changing profiles may not be.

## 14. Three-site intelligence growth and research boundaries

The publisher grows its local capability descriptions, qualification evidence and exposed contracts. The caller grows mapping methods and task-specific experience with partners. The cross-system site may grow shared semantic contracts and reusable interaction methods when independently qualified and authorized.

Self-described capability, publisher-supported qualification and caller-observed cooperation evidence must remain distinct. Evidence derived from the same source is not independent corroboration. DSMEI owns the interaction interface and its mapping consequences. BUSI is the primary research home for broader Growing Partner Intelligence and society-level cooperation. SISL may classify IHP as a candidate secondary intelligence structure; this specification does not establish its qualification as such.

## 15. MVP implementation and acceptance tests

Start with two independently configured systems, static JSON profiles, a small explicit perspective mapping table, a local authorization policy and synthetic subjects. Add revision-aware caching and delta invalidation before introducing learned translation. Compare against a blind-call baseline and a full-profile-refresh baseline using identical tasks and resource accounting.

| Test | Acceptance criterion |
|---|---|
| T01 Identity | Reject a profile with mismatched issuer or failed authentication |
| T02 Projection | Unauthorized audience cannot retrieve restricted fields |
| T03 Exact mapping | Convert 1.4 kg to 1400 g under compatible definitions |
| T04 Semantic gap | Preserve unresolved runtime protocol mismatch |
| T05 Missing value | Unknown runtime is not classified as failure or success |
| T06 Revision | Reject or negotiate incompatible stale driver |
| T07 Delta | Apply valid revision 7-to-8 transition atomically |
| T08 Replay | Duplicate delta does not change state twice |
| T09 Recovery | Missing base revision triggers authorized reconciliation |
| T10 Dependency | Requalify runtime mapping; retain independent mass mapping |
| T11 Revocation | Prevent execution after authorization is revoked |
| T12 Economy | Report total cost, task quality, latency and maintenance for each baseline |

These are proposed acceptance tests, not executed results. Thresholds for performance comparisons must be declared before experiments.

## 16. Open residuals and next specification

Open research includes profile granularity optimization, semantic compatibility across evolving UTN namespaces, privacy-preserving capability discovery, mapping confidence calibration, selective disclosure, distributed invalidation and the transition from explicit mappings to qualified ANN/Transformer assistance. Learned mappings must remain candidates until independently qualified for the relevant task.

The next proposed specification is **SPEC-005 — Caller-Side Perspective Mapping and Translation Interface**. It should define mapping candidate objects, CPTU dispatch, transformation qualification, uncertainty and residual propagation, explicit differential-tree methods and optional learned translation interfaces.

The IHP establishes what an independent system exposes for interaction; the next specification establishes how a caller learns to use that exposure economically and correctly.
