# Portfolio Website — Requirements

**Version:** 0.2 (ED-06 functional requirements accepted)  
**Owner:** Angel  
**Activity:** ED-06 — Functional requirements  
**Date:** 2026-12-24  
**Status:** Angel accepted FR-01–FR-22 and revised acceptance criteria on 2026-12-24, following independent governance re-review of PR #1. ED-06 closed; ED-07 next. G2 and G3 remain pending. No production implementation, scaffolding, dependency selection or feasibility spike authorized.

## Scope and priority

Sources: [Product Vision v1.0](product-vision.md), [G1 decision](research-and-analysis.md#g1--discovery-and-concept-decision), [ED-01–ED-05](concept-and-experience.md), and [delivery roadmap](roadmap.md). Requirements describe externally observable behaviour, not software components, classes, frameworks or one test file per requirement.

- **Essential (E):** independently required for the professional portfolio release (M5).
- **Conditional (I):** required if immersive landing (M6) is included.
- **Conditional (L):** required if Lab (M7) is included. Lab may use a clearly labeled sample independent of the immersive landing; visitor-generated collection is exercised only if available.
- Conditional capabilities must not block an otherwise qualified essential release. Omit unqualified capabilities rather than expose empty destinations. Final inclusion is determined by the relevant gates.

## ED-06 — Functional requirements and acceptance criteria

### Essential professional portfolio (FR-01–FR-08)

| ID | The product shall | Accepted functional acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-01 | Present professional identity and software engineering direction on Home. | On initial entry, the visitor can identify the owner's name and engineering direction without activating the scene. | PV-01–03, IA-01, UJ-01 |
| FR-02 | Provide direct navigation among published principal destinations, including Home. | From each principal destination and each immersion state, available navigation links reach the corresponding published destination without a prerequisite interaction. Work, Lab (if included), About, Contact retain the approved order. | IA-01, IA-06, UJ-02, ND-06 |
| FR-03 | Present a curated engineering project collection. | Work displays qualified project summaries with accurate classifications and direct links to corresponding case detail. A visitor can follow at least one summary through the qualified case to original evidence (FR-04–05); unpublished projects are not represented as qualified work. | PV-04, PV-06, IA-02–03, UJ-03 |
| FR-04 | Provide at least one qualified technical case study. | A visitor can inspect the case's problem/context, relevant constraints, design decisions/trade-offs, implementation, verification evidence, results and limitations, and follow at least one accessible original engineering artifact that substantiates the claims. Maturity is labeled. Qualification of EXP-001 or alternative remains outstanding. | PV-04, PV-08, IA-03, UJ-03 |
| FR-05 | Expose independently inspectable original engineering evidence. | Every published technical case has at least one accessible original evidence link (e.g., source repository, technical record or verification evidence) supporting its claims; links reach the intended artifact and external destinations are distinguishable from in-site actions. The Work summary → case → original evidence journey succeeds. | IA-05–06, UJ-03, PV-04, PV-08 |
| FR-06 | Present an accurate professional and academic profile with evidence-linked capabilities. | About presents professional identity/direction, engineering philosophy, academic development, evidenced capabilities, relevant experience, professional development goals and accessible current résumé. Every listed demonstrated capability has a contextual link to relevant supporting Work evidence; aspirational capabilities are labeled as development goals, not established expertise. | PV-03, IA-05–06, UJ-03 |
| FR-07 | Facilitate direct professional contact. | Contact provides a verified professional email address and relevant verified professional links; the email mechanism permits contact without registration, experimental participation or mandatory form submission. Published links lead to their intended destinations. Scheduling is optional. | PV-01, ND-04, IA-06, UJ-01 |
| FR-08 | Provide independent accessible and direct-entry alternatives. | A visitor can reach essential content through keyboard and direct entry, with motion disabled or 3D unavailable; a shared case link reaches its case without an introductory prerequisite. | PV-05, UJ-02, UJ-06, IX-08 |

### Conditional immersive experience (FR-09–FR-16)

Inclusion M6; if deferred, FR-01–08 remain satisfied. Establish quantitative parameters at G2 or explicitly assign unresolved values to Phase III feasibility/design before G3.

| ID | The product shall | Accepted functional acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-09 | Initialize a dormant graphite cubic surface. | With no valid input on initial entry/restart, the surface remains calm with no autonomous ocean-like ripple motion. | ND-03, VD-02–04, IX-01 |
| FR-10 | Accept deliberate identifiable activation. | Click/tap or equivalent deliberate control creates one accepted activation at an identifiable origin while enabled; hover, holding, navigation, camera movement and outside clicks do not create activation events; deliberate repeat clicks are valid. | IX-02 |
| FR-11 | Produce localized, finite propagation with controlled overlap. | An accepted activation creates local deformation and a concentric ripple that dissipates under the agreed model; overlapping inputs remain within agreed displacement and effect bounds. | IX-03, VD-04, VD-07 |
| FR-12 | Generate sparse sparks and sequential, bounded communication. | In a qualifying controlled activation sequence under agreed eligibility conditions, at least one spark visibly originates at a selected cube and at least one finite transmission is emitted with identifiable source and destination; a receiving response occurs as appropriate, and every trail and signal terminates within the agreed finite lifetime. Only one transmission is active at a time; additional communications follow sequentially and cannot create unbounded recursive chains. Spark eligibility, sparse occurrence/rate limits, routing and lifetime values remain open. | IX-04, VD-04 |
| FR-13 | Progressively illuminate the environment using accepted interaction count. | Below the agreed count threshold, accepted activation does not initiate transformation; reaching the threshold begins progressive illumination, and additional accepted activations advance it through intermediate visible states to completion at the agreed count. Waiting alone, invalid inputs and random spark outcomes cannot advance the progression count or cause completion; animations may settle after an accepted input. | IX-01, IX-05, VD-04 |
| FR-14 | Return incomplete activation or transformation to calm on inactivity. | Once the agreed inactivity/dissipation condition is met before completion, transient effects subside, state is Dormant, and incomplete visual progression resets. Experimental data lifecycle, when collected, is governed solely by FR-22. | IX-01, IX-06 |
| FR-15 | Conclude immersive activation at transformation completion. | The surface becomes predominantly white, further surface activation is disabled, three or four modules communicate sequentially as ambient behaviour, and primary navigation is prominent without becoming mandatory. Any visitor-generated dataset closure follows FR-22. | ND-03, VD-04, IX-01, IX-07 |
| FR-16 | Support visual interruption, return and explicit renewal. | Leaving Home suspends unnecessary scene activity; same-session return restores a completed scene or a calm incomplete scene; explicit restart returns the visual experience to Dormant. Navigation remains available. If visitor data is collected, FR-22 exclusively defines its retention, replacement and warning obligations. | ND-07, UJ-06, IX-06 |

### Conditional Lab (FR-17–FR-22)

Inclusion M7; if M6 is unavailable, the sample path remains a viable Lab candidate. No real distributed-system measurement is implied by a rendered connection or local simulation. FR-17 and FR-22 apply only when visitor-generated data collection is included; FR-18–21 apply to the Lab including its sample-only path.

| ID | The product shall | Accepted functional acceptance criterion | Trace |
| --- | --- | --- | --- |
| FR-17 | Capture only justified session-local experimental events when visitor-generated collection is included. | When collection is included and meaningful visitor input exists, the event sequence preserves accepted activation order and agreed relative timing/module identity and necessary signal or propagation events; disallowed inputs do not become accepted events. No per-frame capture or centralized visitor profiling; lifecycle constraints are defined in FR-22. No collection is required for immersion-only or sample-only release. | ND-08, IX-02, IX-07, IX-09, RA-05 F-30 |
| FR-18 | Present observations, derived metrics, interpretation and related evidence for the selected experiment. | For the dataset selected by FR-19, Lab displays observations and derived totals traceable to its input and documented metric definitions (e.g., distinct affected modules versus repeated impacts if retained). A visitor can move from results to an explanation of meaning/limitations and to a related Work case with supporting evidence (IA-06); direct original-artifact links may supplement but not replace this contextual Work path. | IA-04, IA-06, UJ-03–04, IX-03, IX-07 |
| FR-19 | Prefer usable current experiments and provide a clearly identified sample when no usable input exists. | After completing the introduction with usable recorded input, entering Lab presents that visitor's own completed experiment, not a substituted sample. After leaving an incomplete experiment with usable input, Lab presents that input labeled partial. With no usable input, including direct Lab entry or sample-only release, Lab offers a clearly labeled predefined sample. The investigation is accessible without 3D; eligibility rules remain open. | IA-04, UJ-04–06, IX-08 |
| FR-20 | Compare the same input under alternative system-processing capacities. | Given fixed input and initial conditions, the visitor can vary the agreed capacity parameter and inspect comparable modeled backlog/processing outcomes, with documented timing, queue assumptions and repeatable results. Exact model and limits remain open. | IX-07, RA-05 F-31–32 |
| FR-21 | Clearly distinguish recorded, derived and simulated information. | Every presented metric or result is identifiable by provenance; explanations of what is and is not measured accompany simulated outcomes, using labels beyond colour alone. | ND-08, IA-04, VD-05, IX-07 |
| FR-22 | Bound the visitor-generated experiment lifecycle when collection is included. | Before completion, return to visual dormancy preserves useful current-session records; leaving and returning preserves the applicable records; completion closes the visitor-generated dataset and ambient communication appends no visitor-generated events. Explicit renewal warns before replacing useful current data and starts a new experiment; a new session does not restore prior experiments by default. These data-lifecycle obligations do not apply to immersion-only or sample-only releases without visitor-generated collection. | IX-06–09, RA-05 |

## Acceptance and unresolved decisions

The above are accepted functional acceptance criteria, not claims that tests exist or have passed. Quantitative non-functional targets will be proposed in ED-07. Resolve or explicitly defer relevant parameters at G2, and establish any required model, test environments and verification approach before G3.

| Open decision | Related requirements | Resolution |
| --- | --- | --- |
| Qualified case study and verified professional contact details | FR-03–07 | Content qualification before release; EXP-001 remains a candidate, not a published claim. |
| Thresholds, inactivity interval, spark eligibility, effect/routing limits and transformation completion conditions | FR-09–16 | Define target behaviour and constraints through ED-07/ED-08 or explicitly assign to Phase III feasibility/design. |
| Alternative interaction, supported devices and accessible motion behaviour | FR-08, FR-10, FR-19 | ED-07 accessibility/compatibility; validate in Phase III/IV. |
| Useful partial input, event volume, aggregation, local session boundary, model parameters and reproducibility | FR-17–22 | ED-07 privacy/resource constraints; Phase III modeling/feasibility if assigned at G2. |
| Inclusion or deferral of immersive and Lab capabilities | FR-09–22 | Explicit scope decision at gates; no mandatory dependency of essential release. |

Verification should group related requirements into meaningful visitor journeys, state transitions, boundary checks, provenance and model comparison. No arbitrary test count or duplicate verification artifact. Verify each included configuration independently:

| Configuration | Required independence / evidence |
| --- | --- |
| Essential only | FR-01–08; no immersive or Lab prerequisite. |
| Essential + immersion | FR-01–16; visual activation, dormancy, navigation, restart and transformation work without visitor-generated collection or Lab. |
| Essential + sample-based Lab | FR-01–08 and FR-18–21; no immersive dependency, sample provenance is explicit. |
| Essential + immersion + sample-based Lab | FR-01–16 and FR-18–21; both experiences work without visitor-generated collection; sample provenance is explicit. |
| Essential + immersion + visitor-generated Lab | FR-01–22; completed and usable partial inputs persist as specified, sample fallback works, and FR-22 controls the data lifecycle. |

These are scope configurations to validate where included, not commitments to maintain separate implementations.

## Deferred capabilities / exclusions

Microsoft Graph integration, advanced distributed-system simulations, RStudio runtime/live streaming, dataset export, multilingual support, visitor accounts, centralized analytics/profiling, CMS and visitor AI assistant are not initial requirements. Reconsider only with evidenced need and gate-appropriate scope review. Professional infrastructure and independent Miktos research retain their own lifecycles.

## Next activity

Extend this document with ED-07 non-functional requirements and ED-08 validation and G2 preparation. The README is the authoritative current project status.
