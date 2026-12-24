# Portfolio Website — Requirements

**Version:** 0.1 (review draft; not an approved baseline)  
**Owner:** Angel  
**Activity:** ED-06 — Functional requirements  
**Date:** 2026-12-24  
**Status:** Awaiting owner review. G2 and G3 remain pending. No production implementation, scaffolding, dependency selection or feasibility spike authorized.

## Scope and priority

Sources: [Product Vision v1.0](product-vision.md), [G1 decision](research-and-analysis.md#g1--discovery-and-concept-decision), [ED-01–ED-05](concept-and-experience.md), and [delivery roadmap](roadmap.md). Requirements describe externally observable behaviour, not software components, classes, frameworks or one test file per requirement.

- **Essential (E):** independently required for the professional portfolio release (M5).
- **Conditional (I):** required if immersive landing (M6) is included.
- **Conditional (L):** required if Lab (M7) is included. Lab may use a clearly labeled sample independent of the immersive landing; visitor-generated collection is exercised only if available.
- Conditional capabilities must not block an otherwise qualified essential release. Omit unqualified capabilities rather than expose empty destinations. Final inclusion is determined by the relevant gates.

## ED-06 — Functional requirements and acceptance criteria

### Essential professional portfolio (FR-01–FR-08)

| ID | The product shall | Proposed acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-01 | Present professional identity and software engineering direction on Home. | On initial entry, the visitor can identify the owner's name and engineering direction without activating the scene. | PV-01–03, IA-01, UJ-01 |
| FR-02 | Provide direct navigation among published principal destinations, including Home. | From each principal destination and each immersion state, available navigation links reach the corresponding published destination without a prerequisite interaction. Work, Lab (if included), About, Contact retain the approved order. | IA-01, IA-06, UJ-02, ND-06 |
| FR-03 | Present a curated engineering project collection. | Work displays a qualified project summary with accurate classification and links to available detail; unpublished projects are not represented as qualified work. | PV-04, PV-06, IA-02–03 |
| FR-04 | Provide at least one qualified technical case study. | A visitor can inspect the case's problem/context, relevant constraints, decisions/trade-offs, implementation, verification evidence, results and limitations; claims are supported and maturity labeled. Qualification of EXP-001 or alternative remains outstanding. | PV-04, PV-08, IA-03, UJ-03 |
| FR-05 | Expose relevant original engineering evidence. | Supporting repository/document links identified in published cases open the intended accessible evidence; external links are distinguishable from site actions. | IA-05–06, UJ-03, PV-08 |
| FR-06 | Present an accurate professional and academic profile. | About provides current evidenced skills, academic development, professional direction and relevant experience without presenting aspirational capabilities as established qualifications; validated resume access if provided. | PV-03, IA-05 |
| FR-07 | Facilitate direct professional contact. | A visitor can use at least one verified contact mechanism without registration, experimental participation or mandatory form submission; published links lead to the intended mechanisms. | PV-01, ND-04, IA-06, UJ-01 |
| FR-08 | Provide independent accessible and direct-entry alternatives. | A visitor can reach essential content through keyboard and direct entry, with motion disabled or 3D unavailable; a shared case link reaches its case without an introductory prerequisite. | PV-05, UJ-02, UJ-06, IX-08 |

### Conditional immersive experience (FR-09–FR-16)

Inclusion M6; if deferred, FR-01–08 remain satisfied. Establish quantitative parameters at G2 or explicitly assign unresolved values to Phase III feasibility/design before G3.

| ID | The product shall | Proposed acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-09 | Initialize a dormant graphite cubic surface. | With no valid input on initial entry/restart, the surface remains calm with no autonomous ocean-like ripple motion. | ND-03, VD-02–04, IX-01 |
| FR-10 | Accept deliberate identifiable activation. | Click/tap or equivalent deliberate control creates one accepted activation at an identifiable origin while enabled; hover, holding, navigation, camera movement and outside clicks do not create activation events; deliberate repeat clicks are valid. | IX-02 |
| FR-11 | Produce localized, finite propagation with controlled overlap. | An accepted activation creates local deformation and a concentric ripple that dissipates under the agreed model; overlapping inputs remain within agreed displacement and effect bounds. | IX-03, VD-04, VD-07 |
| FR-12 | Generate sparse sparks and bounded communication. | For an eligible spark event, illumination appears at the selected origin; a transmission identifies source/destination, generates a transient receiving response as appropriate, and concludes without uncontrolled recursive chains. Probability and routing policy must be defined later. | IX-04, VD-04 |
| FR-13 | Progress toward transformation according to valid interactions. | With agreed activation and completion thresholds, valid inputs deterministically reach each progression state; randomness affects visual variation but cannot prevent completion. | IX-01, IX-05 |
| FR-14 | Return incomplete activation or transformation to calm on inactivity. | Once the agreed inactivity/dissipation condition is met before completion, effects subside, state is Dormant, and incomplete visual progression resets; useful current experiment data remains if collected. | IX-01, IX-06 |
| FR-15 | Conclude immersive activation at transformation completion. | The surface becomes predominantly white, activation inputs no longer advance or record visitor events, three or four modules communicate sequentially as ambient behaviour, and primary navigation is prominent without becoming mandatory. | ND-03, VD-04, IX-01, IX-07 |
| FR-16 | Support interruption, return and explicit renewal. | Leaving Home suspends unnecessary scene activity; same-session return restores a completed scene or calm incomplete scene; explicit restart returns to Dormant and replaces the experiment with a warning when useful data would be lost. Navigation remains available. | ND-07, UJ-06, IX-06 |

### Conditional Lab (FR-17–FR-22)

Inclusion M7; if M6 is unavailable, the sample path remains a viable Lab candidate. No real distributed-system measurement is implied by a rendered connection or local simulation.

| ID | The product shall | Proposed acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-17 | Capture only justified session-local experimental events from available visitor activation. | When meaningful visitor input exists, the event sequence preserves accepted activation order and agreed relative timing/module identity and necessary signal or propagation events; disallowed inputs do not become accepted events; no per-frame capture or centralized visitor profiling. | ND-08, IX-02, IX-07, IX-09, RA-05 F-30 |
| FR-18 | Present meaningful experimental observations and derived metrics. | Using a known event sequence, displayed observations and derived totals can be traced to the input and documented metric definitions (e.g., distinct affected modules versus repeated impacts if retained). | IA-04, UJ-04, IX-03, IX-07 |
| FR-19 | Offer a clearly identified partial or predefined experiment. | With usable incomplete input, Lab identifies the dataset as partial; with none or unsuitable input, Lab offers a clearly labeled sample. The visitor can access the investigation without 3D. Eligibility rules remain to be specified. | IA-04, UJ-05–06, IX-08 |
| FR-20 | Compare the same input under alternative system-processing capacities. | Given fixed input and initial conditions, the visitor can vary the agreed capacity parameter and inspect comparable modeled backlog/processing outcomes, with documented timing, queue assumptions and repeatable results. Exact model and limits remain open. | IX-07, RA-05 F-31–32 |
| FR-21 | Clearly distinguish recorded, derived and simulated information. | Every presented metric or result is identifiable by provenance; explanations of what is and is not measured accompany simulated outcomes, using labels beyond colour alone. | ND-08, IA-04, VD-05, IX-07 |
| FR-22 | Bound the visitor-generated experiment lifecycle. | On completion, accepted visitor input is closed; later ambient communication produces no visitor-generated events. Explicit renewal replaces current data, navigation preserves useful current-session data, and a new session does not restore prior visitor experiments by default. | IX-06–09, RA-05 |

## Acceptance and unresolved decisions

The above are proposed observable criteria, not claims that tests exist or have passed. Quantitative non-functional targets will be proposed in ED-07. Resolve or explicitly defer relevant parameters at G2, and establish any required model, test environments and verification approach before G3.

| Open decision | Related requirements | Resolution |
| --- | --- | --- |
| Qualified case study and verified professional contact details | FR-03–07 | Content qualification before release; EXP-001 remains a candidate, not a published claim. |
| Thresholds, inactivity interval, spark eligibility, effect/routing limits and transformation completion conditions | FR-09–16 | Define target behaviour and constraints through ED-07/ED-08 or explicitly assign to Phase III feasibility/design. |
| Alternative interaction, supported devices and accessible motion behaviour | FR-08, FR-10, FR-19 | ED-07 accessibility/compatibility; validate in Phase III/IV. |
| Useful partial input, event volume, aggregation, local session boundary, model parameters and reproducibility | FR-17–22 | ED-07 privacy/resource constraints; Phase III modeling/feasibility if assigned at G2. |
| Inclusion or deferral of immersive and Lab capabilities | FR-09–22 | Explicit scope decision at gates; no mandatory dependency of essential release. |

Verification should group related requirements into meaningful visitor journeys, state transitions, boundary checks, provenance and model comparison. No arbitrary test count or duplicate verification artifact.

## Deferred capabilities / exclusions

Microsoft Graph integration, advanced distributed-system simulations, RStudio runtime/live streaming, dataset export, multilingual support, visitor accounts, centralized analytics/profiling, CMS and visitor AI assistant are not initial requirements. Reconsider only with evidenced need and gate-appropriate scope review. Professional infrastructure and independent Miktos research retain their own lifecycles.

## Next activity

After owner acceptance of ED-06, extend this document with ED-07 non-functional requirements and ED-08 validation and G2 preparation. The README is the authoritative current project status.
