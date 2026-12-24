# Portfolio Website — Requirements

**Version:** 0.3 (ED-06 v0.2 accepted; ED-07 draft for review)  
**Owner:** Angel  
**Activity:** ED-06 accepted; ED-07 — Non-functional requirements  
**Date:** 2026-12-24  
**Status:** Angel accepted FR-01–FR-22 and revised acceptance criteria on 2026-12-24, following independent governance re-review of PR #1. ED-06 closed; ED-07 proposed criteria awaiting owner review. G2 and G3 remain pending. No production implementation, scaffolding, dependency selection or feasibility spike authorized.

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

## ED-07 — Non-functional requirements (review draft)

**Disposition:** Proposed 2026-12-24; owner review pending. FR-01–FR-22 v0.2 remain accepted without change. These quality requirements establish acceptance targets, not observed measurements or architecture. E = essential and applies to all published configurations where relevant; I = immersive if included; L = Lab if included. Conditional capability failure must not block a qualified essential release.

| ID / scope | Quality requirement | Proposed acceptance / evidence |
| --- | --- | --- |
| NFR-01 / E | Accessibility: target WCAG 2.2 Level AA for published pages and applicable controls. | Audit applicable A/AA criteria with automated checks plus manual keyboard, screen-reader, focus, reflow/zoom, semantic labels, non-colour cues and contrast checks. Normal text contrast at least 4.5:1, large text 3:1, applicable non-text contrast 3:1, subject to WCAG-defined exceptions. No unresolved applicable A/AA failure for a conformance claim; record evidence and limitations. |
| NFR-02 / E,I | Motion safety and user control. | Reduced-motion preference provides equivalent essential information and deliberate input/sample alternatives without nonessential animated movement; any qualifying continuing motion has appropriate pause/stop/hide control; no flashing exceeding applicable WCAG limits. Check dormant, activated, transformed, fallback and reduced-motion paths as included. |
| NFR-03 / E | Responsive essential content and interaction. | Target good Core Web Vitals: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 at 75th percentile of real page loads/interactions segmented by mobile and desktop if representative field data becomes available. No new visitor tracking to obtain it. Pre-release: record repeated standardized lab runs for LCP/CLS and user-input responsiveness using real browser interactions on agreed device/network profiles; label lab values and proxies, not field INP or percentile conformance. Essential content and navigation must remain available while optional assets load or fail. |
| NFR-04 / I | Smooth, bounded rendering and timely visual response. | Candidate active-scene target: at least 30 frames/s sustained on agreed minimum device/browser, with 95th-percentile frame interval <= 33.3 ms in a defined representative interaction run; aim for 60 frames/s on capable devices. Record frame intervals/dropped frames and input-to-visible-response (candidate p95 <= 200 ms); use real device measurements, including overlap and transition. Reassess numerical budget/device profile through G2 or explicitly assign to Phase III before G3; if infeasible, simplify or defer immersion, not essential access. |
| NFR-05 / E,I,L | Resource consumption is bounded and proportionate. | Optional scene/experiment resources cannot prevent essential use; measure transfer size, CPU/GPU, memory and event volume in representative usage. In dormant, hidden and exited states suspend unnecessary animation; repeated activate/leave/return/restart cycles must not show sustained unbounded growth of retained resources or event history. Define numeric budgets and stress duration/count based on measured baseline in Phase III, before G3. FR-22 closes visitor collection as applicable. |
| NFR-06 / E | Compatibility and responsive presentation. | Candidate matrix: current stable desktop Chrome, Safari, Firefox and Edge; current Safari on iOS and Chrome on Android, subject to actual availability and review at G2. Exercise keyboard/touch/pointer, narrow and wide viewport, orientation and zoom/reflow; no critical loss of essential content or navigation. Record exact OS, browser versions and profiles; use real mobile devices for release-critical behaviours if available. 3D support subset separately qualified; fallback must cover unsupported rendering. No universal device support claim. |
| NFR-07 / E,I,L | Reliability and graceful degradation. | No release-blocking failure in agreed essential visitor journeys on supported matrix. Exercise direct entry, refresh, unavailable optional rendering, leave/return and explicit reset; essential navigation and content remain available, failures are intelligible, and useful session-local input is preserved where promised and technically available. No silent loss/misrepresentation; no claim of perfect uptime. |
| NFR-08 / E,L | Minimize personal data and protect experimental privacy. | No visitor accounts, profiling, geography, cross-session experiment identifiers, central collection of experimental inputs or link to contact identity. If L collects interaction events, retain only justified local current-session inputs, clear on explicit renewal and do not restore in new sessions by default (FR-22). Inspect browser storage, requests and data flow, third-party integrations and hosting/logging boundaries; disclose actual service data practices before release; no automatic legal compliance claim. |
| NFR-09 / E | Secure delivery and proportionate dependency risk. | HTTPS on production, no exposed credentials or private/restricted material; verify actual deployment, review dependencies and licenses, and evaluate known vulnerabilities, exposed permissions and input handling applicable to selected architecture. No unaccepted high/critical release risk; document findings and explicit disposition before G4. No backend/authentication or broad permissions without justified need. |
| NFR-10 / L | Reproducible investigation and truthful data provenance. | Given an identical input sequence, initial state, model version, parameters and controlled randomness where relevant, repeated comparisons produce the same discrete results (or explicitly agreed tolerance for numerical approximations) independent of display refresh. Test fixed inputs and boundaries; clearly distinguish observed, derived and simulated values (FR-20–21); record model assumptions, units and limits. Exact clock/algorithm chosen through Phase III. |
| NFR-11 / E | Maintainability and proportionate verification. | Demonstrate updating/adding a qualified case without changing unrelated interaction behaviour; review architecture, code, dependencies, tests and docs for justified responsibilities and absence of material avoidable duplication or obsolete paths. Meaningful requirement/visitor-journey evidence, not counts of tests or coverage percentages. Reproduce clean build/verification per M4/technical design; do not duplicate roadmap CI/CD controls here. |
| NFR-12 / E | Professional usability and comprehensibility. | Candidate small formative review: at least 3 independent representative participants can identify the intended professional direction within 30 seconds of direct entry, find Work and initiate Contact without forced immersion, and locate original case evidence. Record tasks, elapsed times, errors and feedback; propose 3/3 task success as early acceptance target, investigate failures. Small convenience sample is directional evidence, not statistically representative of target audiences. |
| NFR-13 / E | Sustainable operating cost and resource commitments. | Present estimated ongoing hosting/domain/services costs and maintenance effort before G3; no unapproved paid services, backend, procurement or operational dependency. Verify actual chosen hosting limits and configuration before release. No specific monetary cap until owner approves cost baseline. |

### Verification conditions and open parameters

- External reference targets: [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [Core Web Vitals](https://web.dev/articles/vitals), [RA-04 and RA-05](research-and-analysis.md#ra-04--interactive-experience-research). Treat Core Web Vitals as real-user reference thresholds, not automatic field qualification from local testing. No analytics expansion.
- Proposed project-specific targets (NFR-04 and NFR-12) require owner evaluation; minimum device/browser, exact test network/CPU, run count, resource budgets, stress sequences, model bounds and supported-browser matrix must be agreed or explicitly assigned before G2 closes and resolved at G3 where applicable. No feasibility spike authorized by this document.
- Group verification into representative professional, accessibility/fallback, performance, activation/overlap/interruption, experimental reproducibility/privacy and maintenance journeys. Use manual and automated evidence proportionately; one NFR does not imply a dedicated test file. Formal test implementation and qualification remain after G3.
- If evidence is absent, mark unverified, not passed. Conditional scope may be simplified/deferred; essential failures require correction or an explicit owner decision before release. No claim of legal compliance, WCAG conformance or production performance is made now.

## Next activity

After ED-07 acceptance, perform ED-08 validation and G2 preparation. The README is the authoritative current project status.
