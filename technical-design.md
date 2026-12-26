# Portfolio Website — Technical Design

**Version:** 0.6 — SD-01–04 accepted; SD-05 feasibility plan accepted in principle, investigation open  
**Owner:** Angel  
**Phase:** III — System and software design  
**Baseline:** [Requirements v1.0 / G2 decision](requirements.md#g2--experience-and-requirements-decision), [Product Vision v1.0](product-vision.md), [concept and experience](concept-and-experience.md), [roadmap](roadmap.md); main revision `47113b7`.  
**Status:** SD-01 system context and architectural drivers accepted by Angel on 2026-12-25; SD-02 architectural investigation shortlist accepted by Angel on 2026-12-25; SD-03 domain, behavioural and data models accepted by Angel on 2026-12-25; SD-04 responsibilities, interfaces and lifecycle accepted by Angel on 2026-12-25; SD-05 bounded feasibility plan accepted in principle by Angel on 2026-12-25; investigation remains open pending evidence and dispositions. FS-01 evidence disposition accepted 2026-12-26; DR-01 documentary findings proposed for owner review. NFR-03 responsiveness and F-01 remain open; no final architecture, stack or production implementation approved; G3 remains pending. README owns current project status.

## SD-01 — System context and architectural drivers

**Question:** What system must be engineered, what lies outside its responsibility, and which approved requirements will materially influence architecture selection?

**Preflight (2026-12-24):** README, roadmap, AGENTS.md, pinned FND-002 and approved requirements were inspected; remote main matched the owner-reported clean local revision `47113b7`. Phase III / M3 authorized, G1–G2 approved, G3–G4 pending. No blocker for SD-01 documentation. Local worktree was not independently inspected. This is an author-side preflight applying the governance skill, not an independent Codex review.

### System of interest and outcomes

The product is an independent public professional portfolio, not Miktos Lab itself, a production energy network, or an analytics platform. Its first outcome is a visitor's ability to understand the author's engineering direction, inspect credible original work and initiate professional contact. The optional spatial narrative and optional bounded investigation support those outcomes, not the reverse.

The logical product boundary includes the published experience, content and navigation; when qualified and included, it also includes finite scene behaviour and the Lab's observation/comparison behaviour, plus visitor-generated experiment lifecycle **only if collection is included**. The system is accessed through a visitor's browser. This defines a delivery context, not a decision that every responsibility executes in the browser or that a server must exist. No backend, runtime, framework, database, hosting provider or deployment topology is selected.

### System context (logical)

```mermaid
flowchart LR
    V["Visitor<br/>Recruiter, engineer, collaborator, general visitor"]
    O["Owner / maintainer"]
    H["Delivery / hosting service<br/>(unselected)"]
    E["Original engineering evidence<br/>Independent repositories and publications"]
    P["Professional contact channels<br/>Email, professional links"]
    S["Portfolio website<br/>Essential professional experience<br/>Optional immersion and Lab"]
    V -->|"Visit, navigate; optional deliberate input"| S
    S -->|"Content, navigation, optional experiment results"| V
    O -->|"Prepare and publish curated content via delivery process"| S
    H -->|"Deliver published website"| S
    S -->|"Expose evidence links"| E
    S -->|"Expose contact destinations"| P
```

The external evidence/contact arrows represent user-facing links, not automatic API calls, synchronization, or data transfers of experimental input. The hosting relationship is a logical delivery dependency, not a diagram of network routing. The owner relationship does not imply an administrative portal or CMS. The browser/OS/device provides the execution and accessibility environment; GitHub, VS Code, agents and CI/CD support engineering delivery and are not visitor-facing application services.

| Actor or external dependency | Relationship and boundary |
| --- | --- |
| Visitor (primary recruiters, engineering managers and software engineers; secondary architects/collaborators; other visitors) | One interacting actor, different goals, not separately profiled roles. Can enter directly, inspect evidence and initiate contact. Optional immersion/Lab participation never required. |
| Owner/maintainer | Curates verified public content, qualifies evidence, approves changes and releases. No account/admin workflow implied. |
| Delivery/hosting environment | Delivers public website over HTTPS; actual availability, performance, ordinary service logging and limits must be evaluated. Domain/provider/cost remain open. |
| Independent project evidence and publications | Linked source artifacts remain authoritative in their own repositories. No live integration or import required. External availability is outside portfolio control; verify published links, communicate unavailable evidence rather than misrepresent it. |
| Professional contact channels | User-initiated email/professional links; optional scheduling. No central contact form, registration, Graph integration or access to visitor experiment data required. |
| Browser, OS and device | Runtime environment constrains input, accessibility, rendering, memory and session semantics; supported profile matrix to confirm. No assumption of GPU availability or persistent storage. |

### Logical responsibility and information boundaries

These are capability groups used to reason about architecture, **not components, packages, classes, services or a prescribed implementation count**. The release configurations and exclusions in requirements.md remain authoritative.

| Capability | Responsibility | Must not depend on |
| --- | --- | --- |
| Essential professional experience | Home identity, Work summary/case/evidence, About, Contact, direct navigation and accessible alternatives (FR-01–08) | Immersive rendering, Lab, collection or success of external contact/evidence service to navigate the portfolio. External-link destination availability is external. |
| Conditional immersion | Accept deliberate activation, bounded propagation, signals, transformation, ambient behaviour and interruption/renewal (FR-09–16) | Lab, visitor-generated recordings, completion of an experiment, or availability of optional external services. |
| Conditional Lab | Present observations, derivations, one capacity comparison, explicit provenance and related evidence; sample path (FR-18–21) | Immersion or visitor-generated data for sample-only use. No real distributed-system or electrical-network operation. |
| Conditional visitor-generated recording | Capture justified events; preserve, close/cap, label and renew current-session records (FR-17/22, NFR-07/08); when collection is included, Lab uses the current usable experiment according to FR-19, preserving completed, partial and capped classifications; offers a clearly labeled sample when no usable input exists | Central tracking, identity, cross-session history, per-frame visitor recording, or rendered animation as the sole data authority. This last point is a design concern to evaluate in SD-03/04, not a selected event architecture. |

Information crossing the logical boundary: public curated content and ordinary delivery requests/responses; direct visitor input through supported controls; explicit navigation to published external evidence/contact destinations. Within the product, if collection is enabled, only justified session-local events feed observations/derived metrics and the controlled model; distinguish recorded, derived and simulated data. No experimental input leaves the approved local session boundary or links to identity. Sample data is separately identified; temporary frame measurements during engineering verification are not visitor experiment recording. Review actual hosting logs, browser storage and requests before qualification. No legal/privacy compliance or technical isolation is asserted.

### Architectural drivers

Drivers are requirements/constraints with material consequences for architectural alternatives. Priority is not a numerical weighting or a replacement for the approved acceptance criteria. Essential mandatory drivers cannot trade away an approved requirement; conditional drivers apply when the corresponding capability is included. Candidate targets remain subject to the assigned feasibility confirmation before G3.

| ID | Driver and priority | Trace | Design consequence / evidence question |
| --- | --- | --- | --- |
| AD-01 | Professional evidence, accessibility and independently available core — mandatory | FR-01–08, NFR-01/02/07/12; G1-04/06 | Can direct Home/Work/case/About/Contact navigation remain usable when graphics, experimental features or optional resources are unavailable? No forced intro; evidence-linked profile and qualified case remain substantive content obligations. |
| AD-02 | Responsive, supportable delivery and bounded resources — mandatory for essential; specialized rendering conditional | NFR-03–06, FR-08 | Compare initial delivery cost, responsiveness, device/input support and graceful fallback; optional cost must not dominate essential use. Confirm device matrix, measurement protocols and budgets in Phase III. |
| AD-03 | Causal, finite visual system — conditional immersion | FR-09–16, NFR-02/04/05/07 | Preserve accepted-input semantics, count-driven progression, inactivity/reset, finite sequential signals and bounded overlap; visual fidelity must fit feasible performance and accessibility. Evaluate behavior ownership and rendering alternatives rather than inherit the prototype. |
| AD-04 | Local bounded experimental lifecycle and privacy — mandatory privacy; collection conditional | FR-17/19/22, NFR-05/07/08 | Preserve usable same-session data, isolate browsing contexts, cap without silent eviction, distinguish visual from recording completion. Unsupported collection must not defeat essential or sample access. Verify refresh, duplicate/restore, denial and failure semantics; no identity-linked or central collection. |
| AD-05 | Computational correctness and provenance — conditional Lab | FR-18–21, NFR-10 | Compare controlled identical inputs at alternative capacities against independently derived expected outcomes. Distinguish observation, derivation and simulation; results not dependent on display refresh. No duplicated behavioral definitions or unjustified full replay. |
| AD-06 | Secure and economical operation — mandatory | NFR-08/09/13; G1-05/06 | Evaluate threat/exposure boundaries, HTTPS, licenses, dependency and host risks, cost ceiling, recovery and actual disclosure. Prefer fewer operational obligations where they meet requirements; no paid service, backend, procurement or operational dependency without demonstrated need and explicit owner approval in accordance with NFR-13. |
| AD-07 | Change isolation, maintainability and verifiability — mandatory | FR-03–06, NFR-11; FND-002; DP-04–08 | Updating a qualified case must not require altering unrelated interaction behavior. Choose cohesive responsibilities and shared verification evidence; reproducible delivery, proportionate tests, justified dependencies and independent review. No arbitrary test-count goal. |

### Constraints and design tensions

- Browser delivery and supported accessible paths are required; browser-local execution of experimental input is an approved privacy constraint when collection is included, not a storage mechanism choice. No centralized visitor experiment processing or profiling.
- Essential availability and credible professional content take precedence over visual spectacle. Resolve optional fidelity vs responsiveness through evidence; simplify or defer optional capability rather than compromise essential obligations.
- Visual continuity vs bounded resource use: preserve meaningful state and data while suspending unnecessary activity. Do not equate persistence of visual state with persistent visitor history.
- Experimental fidelity vs data minimization: choose only events and model detail necessary for the bounded capacity investigation; independently verify results. Capped data must remain truthful.
- Maintainability vs unnecessary abstraction: isolate responsibilities where change and correctness require it, not by creating an arbitrary number of layers, services, adapters or tests.
- Hosting/cost/simplicity vs capability: validate actual constraints with representative alternatives before committing; professional Microsoft 365/Graph, advanced simulations, analytics, accounts, CMS and independent applications remain excluded from mandatory scope (requirements.md).
- No feasibility spike without explicit bounded authorization; no application dependencies/scaffolding/implementation until G3.

### SD-01 decisions accepted

| ID | Owner-approved design direction |
| --- | --- |
| SC-01 | Adopt the logical system boundary and actor/dependency relationships above; keep delivery tooling, external evidence and professional operations outside the visitor-facing product. |
| SC-02 | Preserve essential independent delivery and the qualified optional-capability boundaries; evaluate logical responsibility separations without specifying a component count or runtime topology. |
| SC-03 | Use AD-01–07 as the architectural evaluation drivers; mandatory requirements are screening constraints, not merely weighted preferences. Conditional requirements apply to included capabilities. |
| SC-04 | Treat technical choices and evidence as unresolved; SD-02 compares alternatives, SD-03/04 develops necessary behavior/data/responsibility models, SD-05 establishes authorized feasibility evidence, SD-06/07 addresses risk/verification/delivery. Maintain the authoritative [G2 assignments](requirements.md#scope-and-explicit-assignments). |

### Acceptance of this activity and next step

**Accepted by Angel, 2026-12-25:** SC-01–04 and AD-01–07 following independent governance review of [PR #4](https://github.com/LegnaPetiteTour/portfolio-website/pull/4) at `79f69b4` (owner-provided report: zero blockers/material findings). I-01 (FR-19 mandatory input selection) and I-02 (explicit owner operating commitment approval) incorporated. No product evidence, stack choice, component/deployment architecture, algorithm, implementation or new requirement is claimed. SD-02 — architectural alternatives and technology evaluation — authorized. G3 remains pending.


## SD-02 — Architectural alternatives and technology evaluation

**Disposition:** Accepted as investigation direction by Angel, 2026-12-25; independent governance review of [PR #5](https://github.com/LegnaPetiteTour/portfolio-website/pull/5) at `79c78b1` (owner-provided report: zero blockers/material contradictions, F-01 retained, I-01–03 incorporated); based on accepted SD-01 at `7572b66` and G2 requirements v1.0. Author-side preflight confirms remote main at that revision, approved G1/G2, M3 and SD-02 authorized. No local worktree observation, measured feasibility, procurement or G3 approval. The pinned FND-002 and repository governance rules apply.

**Question:** Which architecture can meet essential and conditional requirements with the least justified complexity, and which technologies warrant further design/feasibility investigation?

### Scope and evaluation method

Keep the approved release configurations. Compare architecture before tooling; distinguish build-time rendering, browser execution and request-time server execution. A static deployment can host interactive computation; "static" describes delivered files, not absence of interactive behavior. Candidate labels distinguish delivery defaults, not mutually exclusive technology stacks. Mandatory AD-01/02/04/06/07 obligations are screening constraints; AD-03/05 apply when immersion/Lab are included. None is waived by a favorable trade-off score. Qualitative assessments below are engineering judgments, not measured rankings. Unverified is not pass. Use [G2 assignments](requirements.md#scope-and-explicit-assignments) for unresolved targets.

### Architecture alternatives

| Candidate | Delivery and execution | Screening disposition |
| --- | --- | --- |
| A — Prebuilt multi-page site with selectively enhanced browser functionality | Generate real HTML documents at build time; ordinary links/direct entry; optional scripts and local computation load only where needed. Static delivery, no required request-time application runtime. | Preferred direction to investigate: naturally supports essential independence, subject to verifying accessible pages, resource isolation, browser behavior and optional capabilities. |
| B — Client-rendered application (SPA) | Static shell and browser router render most content; shared in-memory application state may simplify route transitions. | Viable only if independent accessible core and direct routes remain available under optional failures; greater responsibility for boot failure, initial payload, routing/host rewrites and focus. A fully prerendered essential path converges toward A. Reserve if a demonstrated workflow requires it. |
| C — Hybrid with request-time server rendering | Prebuild some pages; application runtime generates some responses per request, with browser interaction where required. | Potentially capable with local experiment processing and static core; no accepted requirement currently demonstrates need for request-time rendering. Additional deployment, runtime failure, cost and security obligations are unjustified for initial scope. Defer. |
| D — Full-stack with dedicated application backend | Browser UI plus API/service, potentially database or persistent state. | No approved requirement justifies mandatory service or persistence; central visitor experimental collection would violate AD-04. A backend limited to nonexperimental duties could be compatible but adds obligations without current benefit. Exclude from initial shortlist; reconsider only through evidenced scope/design decision. |

| Driver | A | B | C | D |
| --- | --- | --- | --- | --- |
| AD-01 independent professional core | Natural prebuilt pages, direct links | Requires boot/fallback and deep-link strategy | Static core possible; runtime pages can fail | Core independence needs deliberate separation |
| AD-02 responsiveness and resources | Optional page-specific scripts; verify asset loading | Larger shared runtime possible; code splitting needed | Server latency/runtime plus browser costs | API latency and infrastructure plus browser costs |
| AD-03 finite immersion | Local page enhancement; explicit scene lifecycle | Local scene lifecycle; route cleanup | Same browser rendering challenge | Backend does not improve visual correctness by itself |
| AD-04 local session privacy | Needs tab/refresh/restore evidence across page loads | Memory aids route continuity, refresh still unresolved | Keep experimental inputs out of server paths | Central collection prohibited; no demonstrated backend need |
| AD-05 reproducible Lab | Browser-local model; sample independent | Browser-local model; sample independent | Browser-local model still needed | Service computation not required and visitor inputs cannot be centralized |
| AD-06 security/cost | Smaller runtime service exposure; host logs still matter | Similar static host; router configuration | Additional application runtime/operations | Additional APIs, persistence, operational/security surface |
| AD-07 maintainability/verification | Shared templates and isolated optional logic; lifecycle tests | Router, state and UI library choices require justification | More execution contexts and integration tests | Highest additional service boundaries and maintenance obligations |

**Recommendation:** Shortlist A as the leading architectural direction, with B as a fallback only if evidence reveals a genuine need for SPA continuity or complex application-wide interaction. Before escalating to B, investigate ordinary prebuilt-page navigation and, only if insufficient, narrowly enhanced navigation while preserving direct-entry documents and fallback. Astro documents optional browser-native transitions and client routing [T13]; transitions alone do not retain state. No router commitment (I-01). Defer C/D. A is not a final architecture decision or a verified performance/accessibility result. Real navigation across documents may interrupt a visual scene and requires explicit lifecycle restoration for optional capabilities; that trade-off is accepted for investigation rather than assumed solved. No application server is a current requirement.

### Technology shortlist (documentary assessment)

Evidence reviewed 2026-12-25; official documentation establishes capabilities, not performance of this portfolio. Earlier RA-05 and XP-002 are historical evidence only. Do not fix versions, dependencies, packages, code layout or procurement here.

| Area | Candidate and reason to investigate | Alternative / trade-off and unresolved question |
| --- | --- | --- |
| Document delivery / authoring | **Astro in static output mode**, shared templates and content-driven pages, standard HTML/CSS, selectively loaded browser scripts. Documentation supports standalone scripts without a UI framework [T1–T2]. Fits case studies and direct entry; assess actual build complexity. | Plain HTML/CSS + Vite multi-page build [T3] as minimum-complexity comparator: familiar from historical prototypes, but shared layouts/content build process must not duplicate pages. Plain HTML without a bundler is a baseline for essential-only scope; optional modules/assets may justify a build. No React/Vue/Svelte or client router without demonstrated UI/state complexity. |
| Browser logic | TypeScript/JavaScript modules; TypeScript is a preferred candidate for explicit model/event contracts and checkable interfaces, not runtime correctness proof; HTML semantic controls and CSS remain primary content path. | JavaScript with lightweight checking if type/tool overhead is not justified. Evaluate type-check command and runtime version in SD-07; don't introduce languages or framework state management for résumé value. |
| Optional 3D rendering | **Three.js** candidate: repeated cube geometry/material with per-instance transforms ([T4]), previous XP-002 familiarity. Investigate lighting, effects, picking, suspension/resource disposal ([T5]); no promised frame rate. | Babylon.js supports instancing [T6]; compare equivalent scene and lifecycle if Three.js cannot meet evidence targets or a material trade-off emerges. Canvas 2D [T7] is a simplified visual candidate, not equivalent to the 3D visual direction unless separately approved. Basic semantic/static fallback must not require canvas, WebGL or motion. Raw WebGL/Unreal not shortlisted without a need. |
| Lab computation and presentation | Small browser-local numerical model with explicit inputs, units and pure calculation candidates; HTML tables/text and accessible charting only where useful. Independent hand-derived reference scenarios. | No R server, external model API, streaming, database or distributed simulation. R/Quarto may be used independently to create original analysis evidence; not required for the live Lab. Choose clock/algorithm/metrics in SD-03/04, reference cases before G3; no claim of correctness now. |
| Session continuity (conditional collection/visual return) | Evaluate bounded in-memory state plus browser session storage as a candidate for reload and document navigation continuity. MDN documents origin/tab scope but also opener copies, reload/restore behavior and storage denial [T8]. | Memory-only cannot meet refresh retention for included visitor collection; persistent localStorage/IndexedDB introduce cross-session retention risk and no inherent tab isolation. Do not select a storage mechanism or add cross-tab tracking now. Duplicate tabs/restored closed sessions must actually be tested; tab isolation is not guaranteed by sessionStorage. If intended semantics cannot be supported, defer visitor collection and retain labeled sample; preserve FR-16 visual-return expectation where immersion included or seek owner-approved scope revision. |
| Hosting | Static hosting shortlist: GitHub Pages and Cloudflare Pages (no Functions). Both need delivery/rollback/subpath or domain routing, HTTPS, access/logging review, applicable terms/limits and cost/effort validation. | GitHub Pages documents repository-hosted files, public repo free availability, IP security logging ([T9]), published site and bandwidth limits plus restrictions on commercial transaction sites ([T10]); professional portfolio is intended, not a commercial transaction service. Cloudflare Pages documents free static requests and plan build limits [T11–T12]. No claim of zero total cost, privacy compliance, host superiority or account entitlement; assess actual terms, logs, CI/release control and owner budget before G3. No domain purchase or change. |

**Candidate technology combination for further design:** A + build-time static authoring (Astro preferred to investigate, Vite multi-page comparator) + semantic HTML/CSS and browser TypeScript modules as justified + optional Three.js + local model + static hosting. These are ranked investigation candidates, **not an approved stack/install list**. Native web platform is the baseline for the essential release; optional dependencies must earn their place. Do not layer Astro and a separate Vite application or introduce a SPA framework merely because Astro uses build tooling. In SD-07 design version pinning, licensing checks, clean-build and CI procedures; actual development foundation/clean application build and initial CI demonstration are M4 after G3 (I-03). Final stack at G3.

### Consequential evidence and trade-offs to resolve

These are design/feasibility questions, not authorized spikes or new artifacts. Exact criteria and protocols remain governed by G2; SD-03/04 can narrow questions before SD-05. A single bounded experiment may answer several questions, if separately authorized and where it changes a decision.

| Question | Drivers | Evidence needed / disposition |
| --- | --- | --- |
| A vs B and static authoring choice | AD-01/02/07 | Can public pages/cases be directly addressed, accessible without optional scripts, and maintained from shared content/layouts? Compare equivalent authored case study, shared layout/nav, affected files/duplication, essential HTML/CSS/JS payload, optional asset isolation, setup/dependencies, maintenance and planned reproducibility across Astro, Vite multi-page plus minimal shared templating if needed, and plain HTML baseline (I-02). Prefer ordinary navigation; narrowly enhance only if required before escalating to SPA. |
| 3D visual fidelity vs budgets | AD-02/03/07 | Representative bounded cube scene, activation/overlap/transform, minimum profiles, frame/input timing, lifecycle and fallback against NFR-02–06. Evaluate actual visual fidelity, module selection, lighting/materials, overlapping effects, timing, disposal and fallback. Historical familiarity is secondary; compare an equivalent simpler scene/alternative renderer only if decision requires it (I-02). No uncontrolled prototype reuse. |
| Session isolation and continuity | AD-03/04 | Explicit browser matrix: leave/return, refresh, new/duplicate/opener tab, restored closed context, denied/unavailable storage, renderer failure, caps and renewal; additionally same-tab other project under shared origin, back after renewal, forward after capacity exhaustion, restored completed visual/recording state, loss during supported collection, and immersion without collection (F-01). Determine whether intended semantics are supportable without cross-session identity; if not, preserve approved fallback or return material change to owner. |
| Behavioral truth and model | AD-03/04/05 | Identify canonical accepted activations and recording rules independently of rendering, minimal event fields and capacity algorithm; hand-calculated reference outputs for at least two capacities, reproducibility and labels. SD-03/04 model, SD-05 evidence as warranted. |
| Delivery and operational sustainability | AD-06/07 | Evaluate host limits/logs, terms, HTTPS/domain and origin isolation, deployment preview/release/rollback, planned reproducible build procedure (actual demonstration M4), estimated recurring/one-time costs and owner-approved ceiling before G3. No procurement. |
| Proportionate engineering controls | AD-07 | Design CI, appropriate type/static checks, tests by requirements and material risks, independent review and architecture/documentation controls in SD-07. Identify meaningful measurable quality indicators from chosen design, not arbitrary thresholds or additional agents now. |

### SD-02 accepted investigation decisions

| ID | Owner-approved investigation direction |
| --- | --- |
| AT-01 | Prefer prebuilt multi-page delivery with progressive optional browser enhancement (A) as the working architectural candidate; investigate narrow navigation enhancement if necessary before B; keep B as contingent alternative and defer C/D absent demonstrated need. Retain all approved release configuration and privacy constraints. |
| AT-02 | Shortlist Astro static authoring, semantic HTML/CSS and TypeScript/JavaScript modules, with Vite multi-page and plain HTML/minimal shared templating as equivalent authoring comparators; no heavyweight UI framework/client router unless justified. |
| AT-03 | Investigate Three.js for optional geometric immersion; Babylon.js and simplified visual alternatives only as warranted. Keep meaningful accessible controls and independent essential fallback. |
| AT-04 | Model local Lab calculations and session boundaries before committing to storage, event architecture or algorithm. Retain F-01; visitor-generated collection remains conditional on evidence; no backend or persistent cross-session history. |
| AT-05 | Compare GitHub Pages and Cloudflare Pages for static delivery, origin isolation and owner-approved operating baseline. No host or paid operating commitment yet. |
| AT-06 | Carry the consequential questions to SD-03–07 and evaluate feasibility before G3. Design reproducibility/CI in SD-07; actual clean build and CI demonstration after G3 at M4. No dependency installation, production implementation, experiment/spike or new automation authorized by this activity. |

### F-01 — Open consequential feasibility risk

Origin isolation and document restoration remain unverified. URL path separation on a shared origin does not isolate browser storage (T14); cached document restoration may revive prior in-memory state (T15). No SPA, storage key prefix or navigation animation is assumed to solve these. Model current experiment ownership/lifecycle in SD-03/04; evaluate relevant hosting, storage and restoration scenarios in SD-05/06 before G3. Same-tab other projects must not unintentionally access experiment data; back/forward navigation must not resurrect superseded data or mislabel a capped dataset. Failure during supported collection is communicated and evaluated against FR-22/NFR-07; if collection cannot satisfy guarantees, defer collection and retain the sample path while maintaining FR-16 for included immersion or obtain explicit owner scope revision. No new test infrastructure or spike authorized.

### Documentary references

- [T1 — Astro islands](https://docs.astro.build/en/concepts/islands/); [T2 — Astro client-side scripts](https://docs.astro.build/en/guides/client-side-scripts/).
- [T3 — Vite features / HTML entry points](https://vite.dev/guide/features).
- [T4 — Three.js InstancedMesh](https://threejs.org/docs/pages/InstancedMesh.html); [T5 — Three.js cleanup](https://threejs.org/manual/pages/cleanup.html).
- [T6 — Babylon.js instances](https://doc.babylonjs.com/features/featuresDeepDive/mesh/copies/instances); [T7 — MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API).
- [T8 — MDN sessionStorage](https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage).
- [T9 — GitHub Pages overview](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages); [T10 — GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits).
- [T11 — Cloudflare Pages pricing](https://developers.cloudflare.com/pages/functions/pricing/); [T12 — Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/).

- [T13 — Astro view transitions and routing](https://docs.astro.build/en/guides/view-transitions/); [T14 — MDN same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy); [T15 — web.dev back/forward cache](https://web.dev/articles/bfcache).

All documentation consulted as capability/constraint evidence on 2026-12-25; versions, runtime compatibility, actual costs, licenses, deployment and measurements to verify before commitments. No test, benchmark, prototype or operational service was executed. Owner accepts AT-01–06 as investigation decisions, not final architecture or technology commitments; I-01–03 incorporated and F-01 remains open. SD-03 — domain, behavioural and data modelling — authorized. G3 remains pending.


## SD-03 — Domain, behavioural and data modelling

**Disposition:** Accepted v0.4 by Angel on 2026-12-25, following the independent focused re-review of `2ea76d7` (owner-provided report); accepted SD-02 at `2c6c8e5`, G2 requirements v1.0. Author-side preflight confirms remote main at that revision, G1/G2 approved, M3 and SD-03 authorized. Owner-provided independent PR #6 review of `2f3211a` found M-01 (recording failure lifecycle), I-01 (visual boundaries), I-02 (capacity/time boundaries), and verified all mathematical reference calculations; F-01 remains open. The focused re-review confirmed all three findings resolved at specification level, no material findings or blockers, with F-01 open and dataset eligibility/horizon alignment assigned to SD-04. Owner accepted DM-01–05 and authorized SD-04. No local worktree observation, runtime measurements, feasibility spike or implementation. Models describe meaning and observable behavior; not classes, packages, browser API choices or deployment design.

**Question:** Which minimum concepts, state transitions, data definitions and reference calculations are needed to preserve the accepted experience and a truthful bounded investigation?

### Domain vocabulary and relationships

| Concept | Meaning and invariant | Trace |
| --- | --- | --- |
| Published professional content | Identity/profile, case summary and qualified original evidence, contact destinations. Remains independently navigable; original artifacts stay external. | FR-01–08 |
| Immersive session | Current visual progression (four primary states), accepted count for the current visual attempt, enabled/paused presentation and finite transient effects; not equivalent to experiment state. | FR-09–16 |
| Module | Identifiable logical cube/location in the selected geometry; an origin can also be selected through accessible equivalent controls. Logical identity independent of graphics object identity. | FR-10–12 |
| Accepted activation | One deliberate enabled input at one identified origin. Repeated deliberate activations count separately; hover, hold, invalid/outside input, navigation, camera and ambient activity do not count. | FR-10/13/17 |
| Ripple / transmission | Finite effects from an activation; transmission has source, destination, lifetime and mode (visitor-related or ambient). No actual electrical/network measurement. | FR-11/12/15 |
| Current experiment | Optional bounded recording within intended active browsing context; only one current record, no prior experiment history. Open, completed, capped or closed due to integrity failure; an open useful record can be shown as partial without closing it. | FR-17/19/22 |
| Selected dataset | Current usable experiment snapshot (completed, partial, capped partial or failure-closed partial) or independently predefined labeled sample. Snapshot is a logical view of the current record, not a permanent copy/history. | FR-18/19/21 |
| Capacity scenario | Identical selected arrivals, initial conditions, model rules and horizon; vary one capacity parameter. Results are simulated; derived observations are not modeled processing outcomes. | FR-20/21, NFR-10 |

```mermaid
flowchart LR
    A["Accepted activation"] -->|"identifies one"| M["Logical module"]
    A -->|"updates visual attempt"| V["Immersive state"]
    A -->|"localized ripple; qualifying signal"| E["Ripple / signal"]
    A -->|"record only if collection open"| X["Current experiment"]
    X -->|"usable current snapshot"| D["Selected dataset"]
    S["Predefined sample"] -->|"only if no usable current data"| D
    D -->|"observations and derivations"| O["Lab interpretation"]
    D -->|"same arrivals for each capacity"| Q["Bounded capacity scenario"]
    Q -->|"simulated outcomes"| O
    O -->|"contextual evidence link"| W["Qualified Work case"]
```

This conceptual domain relationship diagram is not an implementation class diagram. No duplicate scene geometry, generic event bus, persistent identity, full replay or mandatory data pipeline is implied. Immersion can operate without recording or Lab; sample Lab can operate without immersion.

### Model 1 — Visual progression and finite effects (FR-09–16)

Retain ED-05's four states; visibility/presentation lifecycle is independent (Home active vs hidden/exited/paused). The table is normative for the proposed model; threshold values, inactivity conditions, displacement/effect budgets and control details remain to be confirmed before G3. Let n be the accepted activation count in this visual attempt, T-start and T-finish integer thresholds with 1 < T-start and T-finish >= T-start + 2 (proposed minimum: at least one additional intermediate activation after onset and before completion). Choose actual count levels and perceptible illumination steps in SD-04/05; owner review. Count increments exactly once per valid activation, not per affected cube, signal, frame or recorded event.

```mermaid
stateDiagram-v2
    [*] --> Dormant
    Dormant --> Activated: first accepted activation
    Activated --> Activated: valid input below threshold
    Activated --> Transforming: count reaches T-start
    Transforming --> Transforming: valid input below T-finish
    Transforming --> Transformed: count reaches T-finish
    Activated --> Dormant: inactivity / effects dissipate
    Transforming --> Dormant: inactivity / effects dissipate
    Activated --> Dormant: leave Home or confirmed renewal
    Transforming --> Dormant: leave Home or confirmed renewal
    Transformed --> Dormant: confirmed renewal / new session
```

| Situation | Visual next state / effect | Data effect if collection included |
| --- | --- | --- |
| Initial entry/new session | Dormant, n = 0 | New empty eligible context; no restoration of prior session. |
| Valid activation in Dormant/Activated/Transforming on enabled Home | Increment n once; local bounded propagation; state by thresholds. Sparse signal eligibility separate from n. | Record qualifying activation only while recording open (capacity rule below). |
| Invalid input, time alone, signal response or ambient activity | No accepted count increment; existing finite effects can settle. | No new accepted activation or ambient recording. |
| Inactivity before completion after residual effects settle | Dormant; n = 0, reset incomplete illumination. At the agreed effective inactivity deadline (including settling rule), process an expired reset before an otherwise accepted simultaneous input; that input begins a fresh visual attempt. | Preserve current record; partial if viewed in Lab. |
| n reaches T-finish | Transformed; disable surface activation; white surface; visible primary actions; sequential ambient communication among 3–4 modules. | Close as Completed only after all required recording data are captured under R2; Capped or failure-closed remains closed. |
| Page hidden | Suspend unnecessary activity; no accepted activation while presentation unavailable. Hiding alone is not leaving Home: preserve the attempt if the agreed inactivity condition has not expired; otherwise reset incomplete state before accepting input on return. No time-driven transformation. | Preserve applicable record. |
| Leave Home / same-session return | Suspend unnecessary scene activity; incomplete returns calm with n = 0, completed returns transformed. Essential navigation never gated. | Preserve current record; no navigation events counted. |
| Explicit renewal | Warn before replacement of useful records, if applicable; cancel leaves both models unchanged. Confirm resets visual state/n to Dormant. | Replace current experiment only after warning/confirmation where required. |
| Graphics unavailable/failure or reduced motion | Essential accessible navigation and equivalent deliberate activation controls, where enabled; presentation may be simplified, not a second independent state machine. Recover applicable visual state or meet agreed fallback/FR-16; qualification failure when required supported behavior cannot be met. | Preserve records independently of renderer; no fabricated events or discarded useful records. |

Finite effects are not extra visual states. Each accepted activation produces localized displacement and finite concentric propagation (or equivalent accessible representation under the agreed fallback), with overlap clamped/bounded by agreed model parameters. Under agreed qualifying controlled activation conditions, at least one spark must originate at a selected cube and at least one finite transmission must identify source and destination; receiving response occurs as appropriate (FR-12). Every trail and signal terminates within agreed lifetime. At most one transmission active at a time across visitor/ambient modes; additional communication is sequential; no recursive unbounded chains or accumulation of pending signals. On exit/interruption/restart, cancel or settle transient effects in a bounded way consistent with state; completion does not append ambient events. Exact visual routing, timing, camera/light and effect formulas are design/feasibility assignments, not numerical commitments.

### Model 2 — Recording lifecycle and Lab input selection (FR-17–19/21/22, NFR-07/08)

A recording exists only with included visitor-generated collection. Unavailable-at-entry collection is a capability availability condition, not a fictitious empty experiment. An open record may be empty or useful; "partial" is a presentation classification of usable open data when inspected, not a mandatory closed state. A capped or failure-closed record is terminal for that experiment and cannot later become completed or resume appending. Failure-closed is a logical disposition, not a commitment to an implementation enum. Normal completion requires the recording include the finishing accepted activation and all required in-scope event data with verified integrity.

```mermaid
stateDiagram-v2
    [*] --> Open: supported collection / new context
    Open --> Open: accepted events within bound
    Open --> Completed: normal recorded completion
    Open --> Capped: capacity reached first
    Open --> Open: temporary interruption / integrity preserved
    Open --> FailureClosed: irrecoverable required input loss or unverified integrity
    Open --> Open: dormancy / navigation / useful partial view
    Completed --> Open: confirmed renewal
    Capped --> Open: confirmed renewal
    FailureClosed --> Open: confirmed renewal / collection available
    Open --> Open: confirmed renewal replaces record
```

No further collection or ambient appends in Completed/Capped/FailureClosed; renewal creates a replacement record rather than reopening a closed record. Separate context starts independently, subject to F-01.

| Rule | Proposed semantics |
| --- | --- |
| R1 — accepted activation | If recording open, accept the complete required logical event record only if it fits remaining bound; preserve order. Do not partially append a record, evict older records or silently lose input. |
| R2 — capacity vs completion | If the finishing activation and every required event fit exactly at the bound and complete recording, close Completed; exact fit on a nonfinishing activation closes Capped immediately. If even the first complete required record cannot fit, close Capped with no usable input and offer labeled sample under FR-19. If required data cannot fit, preserve previously admitted complete records and close Capped, visibly indicating the limit. Visual activations may continue independently outside the recorded sequence. Any delayed required event causally associated with finishing activation must be accounted for before declaring Completed: unresolved required data cannot silently disappear; exhaustion follows cap handling and irrecoverable missing data follows R5. SD-04 must specify bounded completion ordering/admission, including whether any delayed signal data is required at all; SD-05 validates feasibility. Exact cap units remain open. |
| R3 — usable partial | Dormancy/interruption/leave Home preserve open record; Lab can inspect a read-only logical snapshot of current usable data. Continuing Home may add events to the same record; returning Lab must derive results from current data, not an obsolete snapshot. No experiment history. |
| R4 — explicit renewal | Confirmation when useful data would be replaced; cancel preserves everything. Confirm removes old current data/results and resets visual progression; starts an empty record if collection is available, otherwise explains unavailable collection and offers sample where Lab included. Prior results must not reappear through restored documents. |
| R5 — failure | If denied/unavailable at entry, explain and offer labeled sample where Lab included. A transient interruption may retain Open status and permit continuation only after verifying that all required events and their order/timing remain intact (no missing accepted input). No assumed recovery or fabricated event. If required data is irrecoverably lost or integrity cannot be established, close permanently as FailureClosed and preserve only the verifiably trustworthy contiguous prefix, disclosing the interruption and missing/unverified data. A usable trustworthy prefix is eligible as explicitly failure-closed partial; otherwise explain failure and offer labeled sample. Subsequent recovery of recording capability does not reopen or complete this experiment; visual interaction/navigation may continue independently. Only explicit renewal under R4 starts a new record if available. A failure discovered in a previously closed record invalidates its claimed classification as necessary; it cannot be presented as completed if required data integrity is lost, nor reopened. FR-22/NFR-07 violation in supported collection is a qualification failure, not an approved bypass. |
| R6 — session isolation | Same active context navigation/refresh preserves valid current data, new/duplicate/opener/closed-restored context starts fresh by default; no cross-session identity/history. Validate actual origin/tab/browser behavior before G3 (F-01). |

Input selection (FR-19) is deterministic: if collection included and current usable data exists, select that data and its truthful classification (completed, partial, capped partial or failure-closed partial); otherwise use labeled predefined sample with applicable limitation disclosed. Candidate eligibility: at least one accepted activation with valid logical origin, ordered and valid relative timestamp in a supported bounded observation window, consistent record/classification and required fields; an outcome of zero backlog is legitimate, not reason to substitute a sample. Minimum useful volume/window and timing limits require owner/technical confirmation before G3. Idle time gaps with intact event order are distinct from missing required events; an undisclosed missing-event gap is never admissible, and failure-closed data must be a validated contiguous prefix. Do not silently omit unusable events from a selected dataset; if insufficient, explain sample provenance. No visitor data collected for sample-only Lab.

**F-01 stale-state invariant:** only the current context's valid current experiment and visual progression may be presented after page restoration. A restored prior view must reconcile with current lifecycle before displaying data or accepting input; no stale experiment after renewal, no reopened capped or failure-closed record, no ambient event capture, and no foreign data from another context/origin. Conceptual record validity/reconciliation, not a proposal for persistent tracking identifiers or a specific storage mechanism. SD-04 defines ownership/interfaces and SD-05/06 checks actual browser origin/tab/refresh/history/denial behavior; if not supportable, follow approved conditional scope/fallback and owner decision. Preserve FR-16 even if recording omitted.

### Model 3 — Minimal data and provenance (FR-17–22, NFR-05/08/10)

Logical field definitions, not a schema, serialization format or storage choice. A single accepted-activation definition is shared by visual progression and optional recording; no per-frame instrumentation or full replay.

| Data group | Minimum candidate information | Meaning / justification |
| --- | --- | --- |
| Accepted activation record | Sequence position; elapsed time relative to recording origin (unit to confirm; candidate ms); logical module origin | Record order and relative timing for counts, arrival bins and distinct origins. No device, person, geography, absolute wall-clock timestamps or persistent identifiers. |
| Optional meaningful propagation/signal event | Kind, relative time/order, source/target or affected count when needed, association with accepted activation | Include only if a retained observation or specified analysis needs it (FR-17); not every cube/frame. Exclude ambient activity; no inferred signal labelled observed. Exact set pending SD-04/G3. |
| Current record metadata | Recording status, capacity/capped flag, validity/eligibility, timing origin/context semantics (not a cross-session identifier), model/definition version where meaningful | Distinguish completion/cap/failure, bound size, maintain interpretation; no history. |
| Sample | Immutable illustrative input and origin label | Predefined, not a previous visitor dataset or measured network. Same validation/model rules. |
| Model scenario | Dataset input snapshot, fixed initial conditions, tick duration/horizon, capacity and model version | One capacity changes; all other conditions identical. No visitor profiling or remote processing. |
| Result view | Recorded observations; derived counts/arrival aggregates; simulated processed/backlog; assumptions, limitations, classification, related evidence | Explicit provenance by labels/units (not colour alone). Discard stale result on record change/renewal; calculate again or mark unavailable, not stale. |

Candidate relative experiment clock independent of renderer refresh; order is authoritative for equal timestamps, time should not move backward across accepted entries. Decide continuous elapsed session time vs explicitly justified alternative in SD-04/05, including gaps, refresh, hidden return and bounded duration. Do not invent timestamps across unsupported restoration. Model time buckets are separate from animation time and actual network time.

| Presented quantity | Provenance / candidate definition |
| --- | --- |
| Accepted activation count | Derived count of recorded accepted activations (not current visual n; capped/partial may differ). |
| Distinct selected origins | Derived unique logical module origins; not count of all affected cubes. If affected-module totals retained, label distinct vs repeated separately and establish definition. |
| Elapsed timing / observed input | Recorded relative timestamps and input identities; source is interactive system, not physical network data. |
| Arrivals per model tick | Derived from selected activation records by deterministic binning; one accepted activation = one modeled job (candidate mapping, not a real signal packet). |
| Processed jobs, backlog and peak backlog | Simulated via explicit capacity model below. No claim to measure network performance. |

### Model 4 — Candidate bounded capacity comparison (FR-20/21, NFR-10)

Use the simplest deterministic discrete-time queue that answers the research question: how different processing capacities change modeled backlog under identical input. Not network simulation, retry/idempotency engine, routing, concurrency model, actual latency or distributed infrastructure.

Candidate assumptions: fixed positive tick duration Δ (seconds), accepted arrival count a[k] in half-open bin [kΔ, (k+1)Δ), integer capacity c >= 0 jobs/tick, initial backlog q[-1] = 0, arrivals available for service in same tick, FIFO interpretation if needed (no per-job identity required for aggregate counts), fixed positive integer horizon H (number of ticks), k=0..H-1 common to both scenarios. Use a shared observation origin and identical duration/horizon for comparison, including idle bins; exact Δ, permitted capacities, H/window and time/record limits to be confirmed before G3. Convert recorded relative timestamps and Δ into consistent exact units under a documented deterministic rule (SD-04); use the half-open interval rule, so an event at HΔ is outside the horizon. Extend the common horizon within agreed bounds to include all selected arrivals, or declare the comparison unavailable for that dataset with a clear explanation; preserve any otherwise usable current observations rather than silently substitute a sample. If no usable current input exists under FR-19, use the labeled sample. No silently truncating selected data. No unbounded iteration through long inactive gaps: define bounded admissibility/representation or justified sparse calculation with equivalent semantics. Report remaining backlog at common horizon; no implicit draining to zero.

For each tick:

- available[k] = q[k-1] + a[k]
- processed[k] = min(available[k], c)
- q[k] = available[k] - processed[k]

Invariants: nonnegative integers, processed[k] <= c and available[k]; total arrivals + initial backlog = total processed + ending backlog. For identical arrivals and initial conditions, increasing capacity cannot increase backlog at any corresponding tick (additional verification property). Peak backlog is maximum **after service** over the shared horizon, not pre-service demand. Same input, model version, clock/bin rule, initial conditions and parameters produce identical outputs independent of display FPS. No randomness required for comparison; any randomness in visual spark eligibility is not a source of model arrivals beyond accepted activation data.

**Independent hand-derived reference (illustrative sample, not visitor observations or measured performance):** four 1-second bins with arrivals 3, 0, 2, 0; initial backlog zero. Compare c=1 and c=2 jobs/tick.

| Tick | Arrivals | Processed c=1 | Ending backlog c=1 | Processed c=2 | Ending backlog c=2 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 0 | 3 | 1 | 2 | 2 | 1 |
| 1 | 0 | 1 | 1 | 1 | 0 |
| 2 | 2 | 1 | 2 | 2 | 0 |
| 3 | 0 | 1 | 1 | 0 | 0 |
| Total / final | 5 | 4 | 1 | 5 | 0 |

After-service peak backlog: 2 (c=1) versus 1 (c=2). Conservation: 5=4+1 and 5=5+0. At c=0 no jobs processed and remaining backlog equals total arrivals; empty arrivals leave zero backlog; exact bin boundary included in next tick, equal timestamps maintain input order. Compare same data without forcing a difference when capacity is sufficient. These are proposed reference expectations, not executed tests or verified implementation. SD-04 specifies clock/unit conversion, horizon inclusion and eligibility policy, cap/completion ordering and recovery responsibilities. Carry exact-fit nonfinishing input, first event too large, required delayed signal at finish if included, zero arrivals, long idle gaps, equal timestamps and event at HΔ into SD-04 contract cases; SD-05 investigates only unresolved decision-relevant feasibility questions under separate authorization, and SD-07 groups these cases into verification evidence. Confirm actual clock, capacity limits and horizon before G3; NFR-10 qualification runs after G3.

### Accepted SD-03 decisions and assignments

| ID | Accepted disposition |
| --- | --- |
| DM-01 | Adopt the domain vocabulary and logical relationships without prescribing classes/services; independent professional content and sample-only Lab preserved. |
| DM-02 | Retain four visual states, separate presentation availability and finite effects; accepted inputs alone advance count. Carry threshold/timing/effect bounds into SD-04/05. |
| DM-03 | Separate recording from visual completion; treat open usable data as partial without closing, cap and irrecoverable/unverified integrity failure as terminal, distinguish final input/cap ordering and current-record reconciliation. Failure-closed usable prefix is explicitly incomplete; no resumption after loss, only renewal. Carry F-01 as unresolved. |
| DM-04 | Prefer minimal accepted-activation data with optional justified events; provenance, truthful sample/current selection, eligibility and relative-clock semantics to confirm before G3. |
| DM-05 | Evaluate the bounded deterministic queue with the proposed tick convention, conservation invariants and independent reference scenario; no real distributed system claim. Final parameters and verified implementation remain pending. |

Revision response to independent PR #6: M-01 addressed in Model 2/R4–R6; I-01 addressed in Model 1; I-02 addressed in Models 2–4 with remaining concrete choices assigned to SD-04/05. F-01 remains open. The owner-provided focused review of `2ea76d7` confirmed specification-level closure of M-01/I-01/I-02; Angel accepted DM-01–05 on 2026-12-25. F-01 is not resolved by this acceptance.

SD-04 defines responsibilities/interfaces, ownership of state, admission/cap closure ordering, clock and lifecycle details, with no technology commitment. SD-05 asks only decision-relevant bounded feasibility questions with separate owner authorization, including F-01 and rendering/clock/resource constraints. SD-06/07 covers failure/privacy/accessibility and risk-based verification; group state transitions, invalid inputs, data lifecycle and model reference cases rather than one test per row. No code, dependencies, builds, new agents, automation, stack choice or G3 approval. Independent review and owner acceptance of SD-03 complete; SD-04 is authorized, not yet accepted.


## SD-04 — Responsibilities, interfaces and lifecycle

**Disposition:** Accepted v0.5 by Angel on 2026-12-25 following independent PR #7 review of `08cd74a` (owner-provided report: zero blockers/material findings, I-01/I-02 incorporated, F-01 retained); accepted SD-03 v0.4 at `9b0816b`, G2 requirements v1.0 unchanged. Author-side preflight: repository instructions, pinned FND-002, roadmap, independent owner-provided PR #6 report and accepted models inspected; remote main verified, Phase III/M3 authorized, G1/G2 approved, G3/G4 pending. No local worktree inspection, runtime evidence, feasibility spike or implementation. Independent review verified specification consistency and mathematical horizon policy, not parameter suitability or runtime feasibility.

**Question:** What owns each authoritative decision and state, what information must cross responsibility boundaries, and how do interruption, recovery and disposal work without speculative architecture?

### Responsibility allocation and dependency direction

Retain the four capability groups from SD-01. The following map refines their internal logical responsibilities, not a count of packages, classes, services, event handlers, or deployment units. A responsibility can be a simple function or a coherent part of the same module. Final physical structure depends on evidence and G3.

| Responsibility | Owns / produces | Must not own or require | Trace |
| --- | --- | --- | --- |
| Professional content and navigation | Published identity, case/evidence links, About, Contact, directly addressable destinations and essential accessible page controls | Immersion progress, records, simulation or optional asset success as prerequisite to navigation | FR-01–08, NFR-01/03/11/12 |
| Immersive behaviour | Validity of deliberate enabled activation and logical origin, one accepted activation per action, authoritative four-state visual progression/count, inactivity/reset and finite effect decisions | Experimental eligibility, capacity, storage or Lab results; graphics object identity as domain authority | FR-09–16, DM-01/02 |
| Presentation and input adaptation (within applicable page/immersion) | Convert supported controls to candidate actions and present authoritative state; scene resources, camera, animation scheduling, accessibility equivalents and motion controls | A second progression count, independent definition of accepted events, or experiment recording from frames/mesh effects | FR-08/10–16, NFR-01–06 |
| Current experiment lifecycle (only if collection included) | Admission, order, relative clock, valid current record, capacity, closure/classification, warning/replacement and reconciliation of experimental data | Authority to accept/reject visual actions, rendering resources, prior experiment history, Lab-derived results as recorded data | FR-17/19/22, DM-03/04, NFR-05/07/08 |
| Lab investigation (if included) | Select a truthful usable current dataset or sample; derive observations and compute one reproducible capacity comparison; explain input, assumptions, results and contextual Work evidence | Mutating/reopening current record, forcing Home traversal, requiring renderer or collection for sample path, contacting external processing services | FR-18–21, DM-04/05, NFR-08/10 |
 
```mermaid
flowchart TD
    C["Essential pages & navigation"] -->|"optional entry, never prerequisite"| I["Immersive presentation / input"]
    I -->|"candidate action"| B["Immersive behaviour"]
    B -->|"state + finite effects"| I
    B -->|"accepted activation / completion, if collection included"| E["Current experiment lifecycle"]
    C -->|"optional direct entry"| L["Lab investigation"]
    E -->|"validated current read-only view"| L
    S["Predefined sample"] -->|"if no usable current input"| L
    L -->|"contextual Work evidence"| C
```

Arrows describe information and visitor paths, not imports or a required transport. Essential navigation owns no mandatory optional dependency. Presentation consumes behavioural decisions, not the reverse; behaviour may use a logical origin proposed by the input adapter, validated against current geometry/control semantics. Recording observes accepted actions without governing visual admission. Lab consumes a bounded view, never a write interface. Local coordination of the included responsibilities may be direct calls in an appropriate order; no general event bus, service locator, plugin framework, middleware chain or cross-page messaging infrastructure is justified. Prefer direct cohesive calls or local state transition functions; a general shared state store would need concrete evidence of necessity. Keep static professional content editing isolated from runtime logic (NFR-11), without prescribing a CMS or a content class hierarchy.

### Logical contracts and authoritative state

Contract names below are descriptive operations, not exported APIs or method signatures. Use the accepted SD-03 vocabulary; no duplicate validation rules or serialized copies as independent authorities.

| Boundary / operation | Inputs and outputs | Required semantics |
| --- | --- | --- |
| Candidate input → behaviour | Deliberate action, logical origin, enabled/current presentation context; accepted action or rejection, next visual state and bounded effect decisions | Apply expired inactivity reset first if due; reject invalid/origin-outside/disabled/hidden input, hover/hold/navigation/ambient. An accepted action advances count exactly once and is the same logical occurrence supplied for optional capture. Identical deliberate repeated actions are distinct; duplicate delivery of one action is not a new activation. No caller-side reimplementation of thresholds. |
| Behaviour → presentation | Authoritative state/count-derived illumination and finite effect decisions, activity/motion status | Render/equivalent accessible representation from the decision; no animation callback can advance count. Renderer failure cannot discard current record, or prevent independent navigation. Stop unnecessary activity and release owned resources at exit; reconcile visual state independently even with no collection. |
| Behaviour → experiment (conditional) | Accepted activation with logical origin and acceptance-time observation (not later write/animation time), ordered/expressed relative to the recording clock; explicit visual completion boundary | Same occurrence, not a second accepted-input filter. Admission at record boundary (R1/R2), not graphics frame. Rejected, capped or failed capture cannot undo accepted visual progression. Recording outcome and applicable warning visible through existing controls; no further append after closure. |
| Current experiment → Lab | Validated read-only current view, ordered events and truthful status/limitations, or no usable current input | Read current authoritative data before presenting or computing; no mutation, persistent history, stale replacement or silent substitution of usable input. Invalidation on record changes; recompute or mark prior results unavailable. |
| Selected dataset → capacity comparison (inside Lab) | One validated input, initial backlog, explicit tick duration/horizon, capacity and model version; derived arrivals, processed/backlog and peak | Pure deterministic calculation independent of display timing; same fixed input/initial conditions/units/horizon under all capacity choices. No graphics-derived arrivals, external network, hidden draining or extra simulation. Return meaningful invalid-input limitation rather than a plausible wrong result. |
| Renewal coordination | Deliberate restart, current record usefulness/limitations and confirmation if applicable; success or explicit unavailable/failure | Cancel changes neither model nor record. Confirm resets visual state, invalidates obsolete views/results and replaces prior record if included; do not claim replacement complete if old record can reappear. No recording warning/management obligation for immersion-only release. |

**Authoritative ownership:** immersive behaviour owns progression and completion meaning; presentation owns transient graphics/resources, not business state; the experiment lifecycle owns its data, sequence and record status; Lab owns derived results (discardable). Session continuity may retain a minimal visual completion/renewal state even in an immersion-only configuration (FR-16); do not derive it from a record's Completed or Capped status. Where a saved representation is necessary, restored page-local state is not an independent source of truth. No choice of persistence or identifier technology in this activity.

### Interaction and completion ordering

```mermaid
sequenceDiagram
    participant V as Input/presentation
    participant B as Behaviour
    participant R as Recording (optional)
    V->>B: Candidate deliberate action
    B->>B: Reconcile eligibility, reset if due
    alt Accepted action
        B->>B: Advance once; decide effects / completion
        opt Visitor recording included
            B->>R: Same accepted occurrence + completion boundary
            R->>R: Admit complete required record or close/disclose
            R-->>B: Recording disposition (does not veto visual action)
        end
        B-->>V: Visual state and effect decisions
    else Rejected action
        B-->>V: No activation advance or capture
    end
```

Sequence is logical ordering, not a synchronous I/O prescription: do not block visible response on storage, Lab calculation or unnecessary work (NFR-03/04). A finishing activation cannot close as Completed before the required record is admitted. Capture reports truthful outcome independently; a failure must not cause the occurrence to be accepted twice. If asynchronous completion is required, the recording lifecycle owns the bounded in-flight disposition and reconciles before reporting Completed; no indefinite wait or partial required record masquerading as complete. If a page exits before required data settles, the same integrity/cap/failure rules apply. If Lab is entered while finishing capture remains pending, present truthful pending/incomplete status and any usable trustworthy prefix, never premature Completed; reconcile when the current capture settles. Confirmed renewal invalidates prior capture authority: a late success cannot append to or complete the replacement, and a late failure cannot invalidate the replacement. Cancellation leaves the current authority unchanged. Pending is a transient disposition, not a new permanent domain state.

**Initial capture proposal:** retain only the minimum accepted-activation observation (ordered relative time and logical origin) because it answers the agreed capacity question and supports count/distinct-origin observations. The visual signal and propagation remain meaningful effects, but no separate signal record is needed for this comparison. No required delayed signal append for this initial proposed collection scope; if a later approved analysis demonstrates necessity, specify its bounded causal association, capacity admission and completion contract before adding the field. Do not silently omit a required observation. Additional signal counts/affected-cube metrics are not promised from unrecorded data. FR-11/12 behaviour remains mandatory when immersion included.

### Relative time and comparison eligibility (DM-04/05)

Candidate recording clock: integer elapsed milliseconds from the first recorded accepted activation (first timestamp zero); continuous elapsed experiment time including idle intervals, hidden time and in-site navigation, until closure/replacement. No absolute date or personal/time-zone data in experiment observations; order breaks equal-time ties. A refreshed/restored context must reproduce the same logical time basis without inventing timestamps, reversing time or compressing unknown gaps; quantization and time-source feasibility (including closure/restore, clock adjustment and precision) remain F-01/SD-05 work. An invalid/unverifiable timing event follows R5, not fabricated data. Visual inactivity/effect clock is separate. Do not persist a cross-session identity or track the visitor for timing.

A usable current dataset for FR-19/20 contains at least one valid accepted activation, valid logical origins, ordered nonnegative integer relative times and a trustworthy classification; a usable capped/failure-closed prefix is eligible on identical terms. A simulated zero backlog is a valid outcome. Dataset eligibility depends on the integrity and suitability of the selected input. The sample uses the same input semantics and explicit sample provenance. Empty input is a useful model boundary case, not a usable visitor dataset.

**Proposed horizon policy:** use observation through the last recorded activation, including all elapsed idle bins from the common origin. Let t-max be the largest valid recorded timestamp in ms; choose a positive integer tick width Δ-ms and H = floor(t-max / Δ-ms) + 1, so every accepted event is included, even exactly on a bin boundary. Do not include unobserved idle time after the last activation or implicitly drain the queue. At least one tick is present for a single activation at zero. Capacity units are jobs/tick; disclose Δ (and equivalent rate only if clearly labeled) and H. A visitor varies only c, not the time basis. For a zero-arrival mathematical test choose a positive explicit H independently.

To bound work without rejecting otherwise usable long-gap observations, propose a deterministic common tick width: prefer a configured base Δ0-ms; if needed choose an integer multiple of Δ0-ms sufficient to keep H within a configured positive H-max. For nonempty input the smallest such multiple is max(1, ceil((t-max + 1)/(H-max × Δ0-ms))), using exact integer arithmetic or an equivalent overflow-safe comparison. Always recompute H and verify all selected observations fit, with no silent truncation. This is a proposed trade-off: coarse bins lose temporal resolution, so explain the selected width and that comparisons across different datasets/tick widths are not directly equivalent; each scenario uses the identical width, horizon and arrival mapping. The reference scenario in SD-03 remains an explicitly fixed four-tick illustrative model including its final idle tick; it is not a visitor-derived horizon. Exact base width, maximum tick count, safe timestamp domain and capacity choices require evidence before G3. SD-05 must show the supported recording domain always maps into a bounded valid comparison with meaningful time resolution; if not, revise the admission/clock/horizon design or conditional scope with owner approval rather than offer unusable FR-20 inputs as normal. No unsupported silent timestamp cap or removal of accepted data.

### Lifecycle, reconciliation and failure boundaries

| Lifecycle trigger | Visual behaviour / presentation | Recording and Lab responsibilities (if included) |
| --- | --- | --- |
| Direct entry / new context | Essential content ready independently; fresh visual Dormant state on Home. Optional resources initialized only when needed; sample Lab needs no 3D. | Start independent current experiment if capable. Direct Lab entry without usable input selects sample. No prior-context restoration. |
| Home active / inactivity | Process accepted actions; finite effects settle; incomplete inactivity resets under Model 1. Pause/stop/hide continuing nonessential motion per NFR-02 without advancing count. | Preserve open usable records and correct timestamps; ambient frames never captured. A valid deliberate action is recorded only within open capacity, using its acceptance-time observation. |
| Temporarily hidden / reduced motion / rendering failure | Suspend unnecessary rendering while hidden; no hidden activation. On visible return reconcile inactivity and current state first. Reduced motion or unavailable renderer uses agreed accessible equivalent activation where enabled and independent navigation; no fabricated activations. | Keep valid data; no renderer dependency. Clock semantics preserve elapsed gap. Failure of supported retention is qualification failure. |
| Leave Home / direct same-context return / refresh | Stop owned scheduling/effects, detach owned input bindings and release unnecessary graphics resources; return completed or calm incomplete. Candidate refresh follows same rule; remember completed state independently of experiment collection. | Preserve applicable current record across navigation/refresh; Lab reads/reconciles current input and shows correct provenance. No per-page copied authority. On any restored page, validate before use. |
| Transformed | Disable further surface activation; bounded sequential ambient communication while enabled/visible; navigation always available. | Complete only if required data intact and admitted; cap/failure stays terminal. No ambient capture. |
| Explicit renewal | Warn only if replacing useful experiment data; cancel unchanged; confirm resets Dormant and disposes obsolete effects. | Replace current record, invalidate derived views, start empty if available. If replacement/persistence cannot be verified, report unavailability and prevent old data from being presented as the new record; supported retention/renewal failure is qualification failure. |
| Context closure / new context / unexpected denial | No expectation of a teardown callback occurring; new context must not inherit prior visual attempt by default. | Enforce intended NFR-08 isolation without relying solely on a close callback. On denied entry offer labeled sample; on irreversible integrity loss close and disclose per R5. Essential access unaffected; no unsupported claim of isolation. |

F-01 ownership: the included lifecycle coordination must reconcile the current active-context visual completion/renewal state and, independently, the current record validity/status before a restored Home accepts input or a restored Lab displays data. A prior document/cached view cannot reactivate a closed recording or resurrect replaced data. Validate freshness again before committing capture or displaying an asynchronous result if the context changed; obsolete pending work must not overwrite newer authority. Do not use persistent visitor identity, history, remote coordination or a generic synchronization protocol. Exact reconciliation mechanism, browser storage semantics, opener/duplicate/history/refresh/closed restore, shared-origin paths, loss handling and isolation remain unverified. SD-05/06 determines whether supported FR-16/22 and NFR-07/08 can be satisfied; if not, conditional release scope or owner-approved design reconsideration, not a weakened requirement.

### Contract cases and proportional verification assignments

These are examples for later verification design, not a test-file list or executed evidence. Reuse the accepted SD-03 reference scenarios and group related contracts; no test for each diagram arrow.

| Case group | Expected evidence / owner |
| --- | --- |
| Input and state | Valid/rejected/repeated deliberate actions, exact inactivity deadline, hidden vs leave, intermediate count and finishing action; one canonical acceptance, finite effects and no time-driven advance. Behaviour/presentation; SD-07 browser and logic verification. |
| Recording integrity | Exact-fit finishing vs nonfinishing, first record too large, capped visual continuation and renewal, temporary intact interruption vs missing required event; no silent eviction or completion after loss. Delayed required signal case only if such data is included. Group finishing activation → pending capture → Lab entry or confirmed renewal → late success/failure; verify truthful pending/incomplete display, preserve trustworthy prefix, and ensure neither late outcome mutates or invalidates replacement. Experiment contract; SD-07 uses grouped boundary examples. |
| Time/model | Equal times, a bin boundary including last event, single input, zero arrival reference, long inactive gap, selected horizon and deterministic common bin width; identical arrivals for each c, conservation and capacity monotonicity. Lab contract; SD-05 feasibility of time/bounds; SD-07 independent reference and boundary checks. |
| Release independence and recovery | Essential only; essential + immersion without collection; sample Lab without immersion; combined optional capabilities with/without recording. Restored pages, refresh, duplicated/opener or new contexts, denial/renewal/stale results, graphics failure, reduced motion and direct evidence/navigation. Include only supported configured combinations; verify F-01 before committing collection and FR-16 independently. |
| Change/resource isolation | Add/update qualified case without unrelated behaviour changes; repeated Home leave/return/renewal and incomplete recording cycles respect agreed resource/record bounds; no duplicate state ownership or unnecessary architecture. SD-05 establishes feasibility budgets and SD-07 evidence plan. |

### Accepted SD-04 decisions

| ID | Accepted disposition |
| --- | --- |
| RI-01 | Adopt cohesive logical ownership and one authoritative state per responsibility; preserve independence of essential pages, immersion, collection and sample Lab. No physical module count or technology chosen. |
| RI-02 | Adopt direct local contracts for canonical accepted input, visual state/effects, conditional capture, truthful read-only dataset selection and deterministic calculation. No generic event infrastructure; preserve visible response independent of capture. |
| RI-03 | Propose minimum initial activation-only capture, relative continuous integer-ms timing and conditional closure/failure ordering. Required signal/propagation fields only if an approved analysis justifies them; F-01 clock feasibility open. |
| RI-04 | Propose deterministic common horizon/bin width from complete selected visitor input, bounded comparison and explicit resolution trade-off; exact clock/bounds/capacities subject to SD-05 evidence before G3. No silent loss or comparison exclusion of otherwise supported usable input. |
| RI-05 | Adopt lifecycle/reconciliation ownership, disposal and renewal contracts, stale-state prevention and capability-specific recovery; retain F-01, including independent FR-16. Verification cases assigned to SD-05/06/07 without claiming execution. |

Independent PR #7 review of `08cd74a` confirmed zero blockers/material findings, verified the adaptive horizon mathematics, and recommended two improvements. I-01 corrected simulated-backlog provenance; I-02 clarified pending finishing capture, Lab entry, renewal and obsolete late outcomes without adding permanent state. Angel accepted RI-01–05 and v0.5 with these clarifications on 2026-12-25; F-01 retained. SD-05 bounded feasibility planning authorized; executable spikes individually require separate authorization. Identify bounded decision-relevant feasibility work (stack/static delivery, rendering/performance, accessibility, session/clock/isolation and costs as appropriate); seek explicit spike authorization with question/scope/budget/evidence/disposition before running any spike. No implementation, scaffolding, dependencies, storage choice, final stack, CI configuration, new agent or G3 approval.


## SD-05 — Bounded feasibility planning and investigation

**Disposition:** Plan v0.6 accepted in principle by Angel, 2026-12-25, following independent governance review of [PR #8](https://github.com/LegnaPetiteTour/portfolio-website/pull/8) at `dddaa5c` (owner-provided report: zero blockers, zero material findings; I-01–I-03 incorporated below). SD-05 itself remains open until consequential feasibility evidence and dispositions are available. Accepted SD-04 v0.5 at `d50bf70`; G2 requirements unchanged. Author-side preflight inspected AGENTS.md, README, roadmap, pinned FND-002, accepted SD-01–04 and owner-provided independent PR #7 report; verified remote main, Phase III/M3, G1/G2 approved, G3/G4 pending. The original planning preflight did not observe a local worktree, new measurements, spike execution or installation; the subsequent independent plan review is recorded above. Owner accepted the plan and ceilings, not execution; each executable investigation below requires separate explicit authorization (including its environment, budget and any temporary dependency installation).

**Question:** Which remaining uncertainties can change the architecture, supported release scope, parameters or operating budget, and what minimum evidence would justify those choices before G3?

### Decision order and investigation boundary

Use accepted AD-01–07, AT-01–06, DM-01–05 and RI-01–05. Essential product delivery is independent of the optional investigations; a conditional capability failing feasibility must not defeat a qualified essential release. No redesign of already verified domain mathematics or duplicate proof of approved requirements. Historical RA-05/XP-001/XP-002 are reference evidence only; do not resume their development, import their code as baseline, or assume comparable runtime measurements. Product qualification and reproducible application foundation remain post-G3; a successful fixture cannot qualify the eventual application.

| ID | Consequential question | Accepted maximum active effort | Decision enabled |
| --- | --- | ---: | --- |
| FS-01 | Can ordinary prebuilt direct-entry documents with selective optional assets provide the essential path without disproportionate authoring/build complexity? | 2 h | Static multi-page authoring shortlist and fallback; no SPA unless demonstrated need. |
| DR-01 | What static host/origin, cost/effort and delivery constraints affect the choice? | 1 h documentary research | Host/origin and owner operating baseline recommendation, not procurement or deployment. |
| FS-02 | Can active-context continuity, isolation, clock and renewal be supported truthfully, including visual-only return (F-01)? | 3 h | Supported optional collection/immersion continuity scope, candidate origin/storage/clock direction or defer/reconsider. |
| FS-03 | Can representative cube behaviour/fidelity and accessible equivalents fit a bounded device/resource envelope? | 3 h | Rendering candidate and supported scene/profile constraints, or simplify/defer conditional immersion. |
| FS-04 | Can the chosen timestamp domain/cap and bounded horizon support a meaningful reproducible Lab comparison within resource budget? | 1.5 h, only if unresolved after FS-02 | Exact model/clock/capacity/limits proposal or reconsider Lab input scope; reuse reference calculations rather than repeat algebra. |

Total accepted maximum active effort 10.5 h (9 h if executable FS-04 unnecessary), excluding this planning, independent review, equipment/access delays and subsequent SD-06–08. These are individual effort ceilings accepted in principle, not a deadline, execution authorization, actual effort, or revision of roadmap estimates. M3 initial 8–12 h estimate needs reconsideration with observed effort at its review; no automatic extension. No paid resources, deployment, accounts, remote data or new tools assumed. Stop at cap with partial evidence and unresolved status; require owner approval for a bounded extension/change. **Accepted investigation sequence:** FS-01 (2 h) → DR-01 (1 h) → FS-02 (3 h) → FS-03 (3 h) → conditional executable FS-04 (1.5 h). FS-01 screens essential delivery first; DR-01 establishes relevant host/origin constraints before interpreting FS-02 isolation results. FS-02 isolates the highest-priority optional continuity risk independently of authoring choice. FS-03 is subject to its own authorization and feasibility scope; FS-04 follows FS-02 clock/admission evidence and may be resolved by documentary/hand analysis without code. No sequencing change authorizes execution or live hosting checks.

### Shared feasibility protocol

Before each authorization identify the minimum decision-changing comparison, highest-risk representative available environment, trigger for introducing another candidate, evidence required for a positive finding, and stop/inconclusive conditions (I-02); identify exact scope, candidates and controlled variables; execution location, available device/browser/network/system versions, temporary package versions/license checks and installation approval if needed; planned measurements, expected evidence and budget. Use disposable synthetic fixtures in a separate temporary working directory or explicitly authorized isolated spike branch; do not scaffold the production repository or modify existing projects, main, package manifests, CI, live sites or settings. No real visitor data, credentials, deployment or externally transmitted experiment input. Temporary dependencies only when expressly authorized and necessary; record versions, setup/run instructions and source hash for reproducibility. Source fixtures are disposable by default. Before disposal (I-03), retain a minimal sanitized reproducibility package linked from this section: exact synthetic inputs, environment and dependency versions, configuration parameters, measurement methodology, execution procedure, raw observations, sufficient fixture description, limitations and failure conditions. A source hash identifies an existing artifact but cannot reconstruct discarded code. Where the package is insufficient to reproduce a decision-critical result, obtain separate owner disposition on retention of the minimum necessary fixture before disposal; any production reuse requires separate design review after G3. No blanket policy that spike code is production code. Report observed environments, raw measurements/runs where meaningful, limitations/failures, result and design consequence; use a single authoritative evidence location, not parallel reports. No result becomes pass by averaging away failures or excluding an unmeasured required profile. These short time boxes are decision screens, not an estimate that all candidate protocol runs will fit: prioritize the risk-revealing minimum profile first, and if the remaining required evidence will not fit, stop, record the gap and request a bounded extension or scope disposition before G3.

**Representative environment proposal:** owner identifies available Mac/desktop and real mobile hardware, OS and browser versions, GPU/display refresh, viewport/input, CPU/power conditions and controlled network; choose minimum desktop and mobile profiles with rationale (not simply fastest available device). Candidate compatibility matrix NFR-06 still includes desktop Chrome/Safari/Firefox/Edge and iOS Safari/Android Chrome; browser-specific continuity and storage denial evidence needed for any supported configuration. If real mobile or another relevant platform unavailable, mark unverified; before G3 obtain evidence or seek explicit supported-matrix/scope disposition, not silent substitution by emulation. Record observer overhead, warm/cold state, cache/storage conditions and method/tool limitations; distinguish lab proxy, local fixture evidence and eventual production requirements. Record exact device/browser availability before FS-01/02/03 starts; local execution by owner/Codex where physical device access is necessary. No test rig installation or device purchase implied.

### FS-01 — Static delivery and authoring screen

**Hypothesis:** prebuilt documents, semantic links and selective optional scripts satisfy AD-01/02/07 with less lifecycle and boot coupling than a client-routed shell. Establish the plain HTML/CSS baseline first, then evaluate Astro static (leading candidate) against equivalent content and navigation. Introduce Vite multi-page plus a minimal shared layout only if it resolves a consequential uncertainty; investigate enhanced navigation only if ordinary document transitions demonstrate a relevant limitation. No UI frameworks/client routers or server required unless new evidence changes the question.

**Scope:** equivalent synthetic Home, Work summary, directly addressable case and one navigation destination with shared layout/content and inert optional script; no real portfolio, 3D or Lab. Compare same markup/content/assets and representative interaction, same browser/network settings. Demonstrate direct entry/reload/back/links, disabled/failed optional script, keyboard focus/semantic navigation and no optional fetch on unrelated page; inspect generated HTML and network. Change one case and shared navigation; record affected source locations, duplication, required tooling/commands, build output and dependency exposure. Plain HTML baseline may use deliberate duplication as measurement, not proposed maintenance practice. If tooling access/installation cannot be authorized, documentary comparison only and flag unverified runtime/build evidence.

**Evidence/decision:** record representative cold-entry LCP/CLS and input-visible proxy if instrumentable using NFR-03 candidate five independent cold runs/five repetitions per tested profile/route, individual values, median and misses (at least the same 4/5 cold-entry runs per profile/route meet both LCP <=2.5 s and CLS <=0.1; separately at least 4/5 critical-interaction repetitions per profile show visible response <=200 ms); approximate local fixture performance is not field INP or whole-site qualification. Assess actual transferred bytes, optional script isolation, essential accessibility screen and ease of content change; mandatory independence must hold. Prefer simplest candidate actually satisfying constraints; if equal or inconclusive, record why choose a leading candidate/what remains open rather than layer both build tools. Only evaluate narrowly enhanced navigation if FS-02 shows an ordinary document transition problem; no SPA spike without separate decision. Production clean build/CI still M4.

### FS-02 — Session isolation, renewal and clock (F-01)

**Hypothesis:** a minimal local active-context representation can support same-context refresh and direct document navigation without restoring prior-context data, and preserve independent visual-return semantics. This is an empirical question, not a sessionStorage guarantee. Compare memory-only baseline (expected refresh risk) and candidate browser session storage; no persistent cross-context identity, remote coordination, browser fingerprinting, or backend. Explore narrowly enhanced navigation only if needed, and not as a presumed isolation fix.

**Scope:** isolated two-page HTML fixture with synthetic accepted inputs, bounded record/closure marker, independent visual completion marker, controlled elapsed-time values and renewal; no scene, Lab UI or generic persistence framework. Use controlled local origins (same-origin distinct paths and separate origins) as needed; no shared production origin probing or real visitor storage. Capture browser storage/request inspections and observed actions.

| Case group | Required decision evidence |
| --- | --- |
| Same active context | Enter Home, record, leave to Lab and return, refresh both pages; restore completed or calm incomplete visuals independently without collection; open/partial/capped/completed records maintain applicable current state and ordered timing. |
| Other contexts/origins | New tab with/without opener, duplicate tab, closed-tab restore, fresh context; same-origin sibling project path vs isolated origin; verify no unintended old/foreign data displayed or accessible to another project under the proposed hosting boundary. A key prefix is not security isolation. |
| Restored documents/renewal | Back/forward and cached document restoration after cap/renewal, finishing capture pending then Lab entry or renewal with late success/failure; read current authority before accepting or displaying, no stale re-opening or mutation of replacement. |
| Denial and interruption | Denied/unavailable storage at entry, controlled write/retain failure during supported collection, renderer unavailable (simulated failure); truthful prefix/terminal status, disclosed limitations, essential/sample navigation; supported retention violation fails, not a fallback pass. |
| Repeated incomplete recording cycles (I-01) | When visitor-generated collection is pursued, investigate recording growth across repeated incomplete experiments without restart under NFR-05; record peak/settled evidence where supported and explicitly mark missing evidence. This obligation stays in FS-02 even if executable FS-04 is omitted. |
| Clock | Compare acceptance-time relative elapsed ms across page/refresh/idle/hidden, equal timestamps and clock adjustment/precision conditions (controlled or simulated where possible); verify monotonic order, correct elapsed gap within agreed measurement uncertainty, no invented timestamps; safe integer range and bounds evidence. |

**Evidence/decision:** per candidate and supported browser context report observed/expected, discrepancy and consequence; no pass from a single browser. Proposed host must provide actual origin isolation; loopback surrogate does not prove production configuration. Document limitations, including any browser inability to distinguish duplicate/closed restore under privacy constraints. If intended isolation cannot be achieved proportionately, defer visitor collection and preserve labeled sample, and separately demonstrate FR-16 for any included immersion or seek explicit owner-approved scope change. No workaround based on cross-session tracking, silent loss or disabling privacy requirements. F-01 may be narrowed with evidence, not closed here by hypothesis. Exact mechanism and privacy assessment in SD-06, remaining untested configurations explicit at G3.

### FS-03 — Representative rendering, accessibility and resource screen

**Hypothesis:** a bounded geometric cube surface using shared/instanced rendering where justified, restrained lighting/materials and finite effects supports conceptual fidelity and the candidate NFR-04/05 envelope. Three.js first candidate; historical familiarity not proof. Compare Babylon.js or simpler geometry/effects only if a consequential limitation appears; separate authorization for work beyond the cap. Do not build final landing page, navigation animation, full narrative, Lab, custom engine, generalized ECS or shader/effect library.

**Scope:** synthetic representative cube grid with adjustable resolution, dramatic neutral charcoal/white illumination and depth/shadows, still Dormant state, controlled test sequence for local concentric deformation, overlap, sparse sequential finite signal and progressive count-driven illumination; completed ambient and pause/stop/hidden/exit/restart resource boundaries. Candidate parameter ranges recorded (grid count/spacing, displacement and overlap bound, thresholds/inactivity, lifetime, lighting/shadow/device pixel ratio) with owner visual direction comparison; no final palette/geometry or exact interaction parameters promised. Minimal semantic equivalents for keyboard/touch/pointer, reduced motion and unavailable renderer; accessible independent path and non-colour cues. Compare a lower-complexity scene setting before changing engines; vary one relevant setting at a time where possible.

**Evidence/decision:** for agreed minimum profiles run NFR-04 representative three independent active-scene runs of at least 60 s, ≥20 accepted input-visible observations per run (extend for observations or mark insufficient). Preserve exact average ≥30 fps, ≥95% intervals ≤1000/30 ms and p95 input-visible ≤200 ms target per run; 60 fps aspiration only. Candidate p95 method nearest-rank, rank ceil(0.95n) in sorted observations; record method and input-to-visible capture uncertainty (frame callback/timing proxy alone is not presentation evidence). Show all individual runs, frame intervals/slow frames, timing samples, scenario/device settings; no unqualified claim from warm desktop alone. Measure applicable transfer, CPU/GPU and memory/resource counts to extent supported; 10 repeatable navigation/return and activation/interruption/restart cycles per NFR-05, peak/settled resources and settling interval; repeated incomplete recording cycles without restart are explicitly assigned to FS-02 when collection is pursued (I-01), independent of executable FS-04. Record missing metrics rather than assume stability; propose peak/settled budgets and growth tolerance from observed evidence before G3, not arbitrary thresholds. Confirm visual fidelity with owner, motion/accessibility/fallback screen (full WCAG audit and actual implemented journeys later); qualitative screenshots/video not substitutes for timing measurements. If targets/fidelity conflict, identify bounded simplification, unsupported profiles or defer optional immersion; any material change requires explicit owner approval. This is a scene-feasibility fixture, not qualified landing behaviour.

### FS-04 — Bounded numerical investigation (conditional)

**Hypothesis:** a small deterministic local calculation on the supported recorded time domain returns meaningful, reproducible comparison results at bounded cost. The independent reviews verified the recurrence, example and adaptive horizon arithmetic; do not repeat that exercise solely to generate tests.

**Scope:** use exact SD-03 reference scenarios and SD-04 horizon rule on synthetic inputs with proposed FS-02 timestamp precision/maximum supported range, record/event cap, Δ0, H-max and capacity range; compare same dataset/initial conditions at c=1 and c=2 (also c=0, empty mathematical boundary, equal timestamps, boundary t=HΔ, very long idle gap, maximum valid input, capped/trustworthy failure prefix). Verify integer/exactness/overflow behavior and deterministic bounded work; no full Lab UI, statistical modeling, server or charts library. If numbers and complexity are demonstrably safe from documentary/hand analysis plus FS-02 clock evidence, propose no executable FS-04; actual algorithm qualification remains post-G3. Otherwise authorize a single minimal local calculation fixture separately. I-01: omission of executable FS-04 does not omit the decision evidence for included Lab scope. Record the documentary/hand-analysis disposition for numerical bounds, overflow and meaningful comparison resolution across the supported timestamp domain, together with FS-02 timestamp precision/elapsed-time continuity and repeated incomplete recording-cycle evidence where collection is pursued. If consequential computational uncertainty remains, obtain separate executable FS-04 authorization; actual production algorithm qualification is post-G3.

**Evidence/decision:** use independent expected reference outputs and conservation/monotonicity properties, measured computation time and resource size under agreed representative input cap/profile if execution needed. Propose actual record/event bound, permitted time domain, Δ0, H-max, capacity choices and exact arithmetic; check all supported usable observations fit, no silent truncation, one fixed Δ/H within comparison and meaningful resolution/rate labeling as bins widen. If an extreme gap gives analytically useless resolution, establish a justified alternative model/admission constraint or conditional scope decision before G3, not silently drop input or weaken FR-19/20. Group actual boundary and failure verification in SD-07, not test-file count.

### DR-01 — Documentary hosting, cost and operating screen

Use previously shortlisted GitHub Pages and Cloudflare Pages static hosting, existing references T9–T12 and current primary documentation at the time of research. Review actual intended URL/origin (shared project path vs separate origin), HTTPS, static routes/subpath, preview/release/rollback and limits, provider logs/terms/privacy and dependency license obligations; reconcile FS-02 origin constraints. No deployment, domain purchase, account change or service procurement. Produce itemized CAD one-time/recurring estimate incl. domain renewal, hosting/service limits, tooling and maintenance hours, assumptions, ranges, ceiling/review triggers to propose for owner NFR-13 approval (uncertain prices or entitlements explicit, no claimed free cost). Actual configuration and privacy disclosure verified SD-06/07/G4 as assigned; release pipeline design SD-07 only. Qualified case EXP-001 or alternative remains separate M5 release obligation.

### Evidence disposition and next authorized action

Record each ID's authorization/date, exact environment, boundary and time box in this section as agreed; link observed report/results once, then disposition supported, supported with explicitly bounded limits, inconclusive, or not feasible. None of these labels constitutes G3 or release approval; unresolved mandatory condition must be resolved or returned to owner before G3, optional deferral preserves approved independence. No artificial requirement to run every candidate or extend a spike simply because it did not pass.

| ID | Status | Next decision |
| --- | --- | --- |
| FS-01 | Evidence disposition accepted by Angel, 2026-12-26: supported with bounded limitations | Retain plain HTML/CSS reference and Astro candidate; NFR-03 responsiveness unresolved, no Vite/SPA work absent demonstrated need. |
| FS-02 | Proposed, not authorized; F-01 open | Owner separately authorizes browser/context fixtures; host-origin assumptions from DR-01. |
| FS-03 | Proposed, not authorized | Owner separately approves representative scene, device/profile availability and temporary renderer installation if needed. |
| FS-04 | Conditional execution, not authorized | Obtain documentary/hand-analysis evidence disposition after FS-02; separately authorize execution only if consequential uncertainty remains. |
| DR-01 | Documentary review authorized 2026-12-26; findings proposed, owner disposition pending | Confirm origin assumptions and NFR-13 cost/effort ceiling/review triggers; no operational commitments. |

**Next authorized action:** review the DR-01 documentary findings and obtain owner disposition on origin constraints and proposed NFR-13 operating baseline. FS-02 requires its own explicit bounded authorization before execution. The accepted plan and ceilings are not blanket authorization for subsequent investigations. Re-estimate M3 using observed effort at milestone review; no automatic extension. Keep SD-05 open through actual evidence/dispositions; SD-06 follows only after acceptance of the appropriate feasibility outcome. No final stack, application scaffold, production dependency, CI, additional agent/automation or gate approval.

### FS-01 execution authorization

**Owner decision:** Angel explicitly authorized the bounded FS-01 investigation on 2026-12-25 (America/Toronto), following an owner-provided local read-only preflight dated 2026-12-25. Accepted investigation-plan baseline: `e2f8443` ([merged PR #8](https://github.com/LegnaPetiteTour/portfolio-website/pull/8)); preflight reported clean local `main` at `d50bf70` behind remote. Synchronize by fast-forward only to the approved record before execution; stop on local changes, divergence or unexpected remote scope. No results are asserted.

| Authorization parameter | Bound |
| --- | --- |
| Active effort | Maximum 120 minutes; provisional setup/baseline/Astro/measurement/evidence allocations 15/20/30/35/20 min. Stop and report partial evidence if insufficient; no automatic extension. |
| Execution environment | Owner's MacBook Pro, Apple M1 Max (arm64, 10-core CPU, 32-core GPU, 64 GB), macOS 27.0.1; Node.js 24.18.0 and npm 11.18.0. Versions are preflight-reported, recheck before execution. Chrome 159.0.8154.113 primary; Safari 27.0.1 supplementary. Record actual viewport, display refresh, power, cache state, tool availability and observer overhead. |
| Workspace | Unique private disposable directory under `/private/tmp`, outside the portfolio repository. Loopback-only static delivery; same local server/configuration and equivalent content/assets for both candidates. No production repository changes during execution, live sites, deployment, real visitor data, paid services, global installs or credentials. |
| Candidates / tooling | Plain HTML/CSS first; pinned `astro@7.5.3` static output and necessary transitive dependencies only. Preflight reports MIT package license and compatible engines; verify package metadata, actual installation/build and dependency/license exposure; preserve lockfile and versions. Installation requires any separate network/tool permissions needed; stop or fall back to documentary comparison if unavailable. Use existing browser instrumentation; no new measurement packages. Vite is only a conditional comparator if a consequential uncertainty remains; installing it or adding tooling requires separate explicit bounded approval. No SPA/client router, UI framework, 3D scene or Lab. |
| P-01 | Native desktop Chrome, unthrottled CPU/network, local delivery, desktop viewport, independent cold-cache runs. Record exact settings. |
| P-02 | Highest-risk initial measurement profile: Chrome DevTools mobile viewport emulation, 4× CPU slowdown, 1.6 Mbps download, 150 ms configured network latency, cold-cache runs. Document exact viewport, upload setting, throttling method and limitations; emulation is a proxy, not physical mobile qualification. Safari supplementary functional screening; real mobile and stable Firefox/Edge coverage remain unverified. |
| Minimum functional evidence | Same four synthetic pages (Home, Work summary, direct case, another destination), semantic navigation and case/shared layout content; selective inert script. Verify direct entry/reload/Back, keyboard/focus, essential path with disabled/failed optional script and no optional asset request on unrelated pages. Inspect generated HTML, actual transferred resources and tool/dependency overhead; change one case and shared navigation and compare affected source locations/duplication/commands. |
| Measurement evidence | Prioritize Home and direct case entry on constrained P-02, then P-01; five independent cold runs per measured route/profile and five representative critical-interaction repetitions per profile as instrumentable. Record all LCP/CLS observations and joint pass count (same 4/5 meet LCP <=2.5 s and CLS <=0.1); separate 4/5 visible-response repetitions <=200 ms. Record individual results, medians, misses, method and uncertainty. No field INP claim or production qualification; unmeasured required profiles remain unverified. |
| Stop / disposition | Stop at effort cap, unexpected baseline or tooling/permission blocker, inability to obtain comparable evidence, scope drift or unresolved consequential uncertainty needing additional resources. Mandatory essential independence must hold; compare simplest sufficient choice, not predetermined Astro selection. Report supported, supported with bounded limits, inconclusive or not feasible, with rationale; no gate or architecture approval. |
| Reproducibility and handoff | Preserve sanitized decision-critical inputs, settings, source description, versions/lockfile, commands, raw observations, hash and limitations; do not discard fixture if evidence cannot reproduce results, obtain owner disposition first. Return evidence package for review and record its disposition separately; no automatic code promotion or next-spike authorization. |

SD-05 and F-01 remain open; G3/G4 pending. This authorization does not select a production stack or authorize DR-01, FS-02, FS-03 or FS-04 execution.

### FS-01 evidence disposition

**Accepted by Angel, 2026-12-26 (America/Toronto): supported with bounded limitations.** Two distinct synthetic static-delivery investigations at authorized baseline `616db93` ([PR #9](https://github.com/LegnaPetiteTour/portfolio-website/pull/9)) ran on the preflight-reported M1 Max / macOS 27.0.1 / Node 24.18.0 / npm 11.18.0 / headless Chrome 159 environment. Separate archival inspection of the local executor's evidence (not a browser rerun or separate governance-agent review) verified manifests, source/output equivalence, raw observations, calculated medians and functional records. First run elapsed ~11–12 min including waits; second ~4 min. Both fit the 120 min investigation ceiling based on reported elapsed run intervals; separately metered total active engineering effort unavailable. No production files/stack promoted.

Original private evidence archives retained separately in the owner's evidence collection (not published in this public repo):

| Archive | SHA-256 | Internal files verified | Distinct measurement |
| --- | --- | ---: | --- |
| `FS-01.zip` | `640fa4af16da815ba58efacf4e053cfda7a102f7f821fe3031c54f6302d6d645` | 41/41 | Native in-page disclosure, pointer input to second animation callback; 390×844 DPR 2 constrained mobile surrogate. |
| `FS-01-VzOmjzrb.tar.gz` | `e6fb9eb137d831ccb008b68c5c65784cc9e008db3fb52d7434b6e3605afa3279` | 29/29 | Keyboard link activation to destination FCP; 390×844 DPR 3 surrogate, original desktop UA/keyboard. |

Both archives include reconstruction instructions, raw observations, candidate source/output, dependency lockfile, instrumentation and checksums. Archive hash verifies identity, not correctness alone. No source or dependency promotion. Same four semantic static pages per run (minor HTML doctype/void-tag differences normalized; identical CSS/JS within each run); essential navigation and scripted failure/denial screens supported, not a WCAG audit. All eight loading groups per run passed same 5/5 LCP/CLS thresholds, 40/40 each (80/80 across distinct runs, not pooled statistical experiment). All CLS observations zero within observed windows. Headless Chrome, synthetic tiny pages, warm browser/OS processes, power change, maintenance contention during one constrained repetition, short observation windows and unverified Safari/stable Firefox/Edge/physical mobile prevent production qualification.

| Interaction proxy, median ms (HTML / Astro) | P-01 desktop | P-02 constrained |
| --- | --- | --- |
| Native in-page disclosure (ZIP) | 42.3 / 48.0; 5/5 each | 42.5 / 44.7; 5/5 each |
| Navigation to destination first paint with content (TAR) | 16.8 / 12.7; 5/5 each | 338.4 / 342.2; 0/5 each |

Methods measure different outcomes; neither is field INP or physical display presentation. One representative cold case entry under P-02 showed HTML response start ~151 ms, CSS request ~165 ms, CSS response ~315 ms, FCP ~356 ms. Consistent with sequential simulated latency, not isolated causation. Keep NFR-03 responsiveness unresolved; identify proportionate evidence on immediate feedback vs destination arrival, resource sequencing and supported device/profile before G3, with separate bounded authorization if executable; no target reinterpretation or automatic SPA fallback. Actual production journeys remain post-G3 qualification.

Plain HTML/CSS is the simplest reference (no build dependencies). Astro 7.5.3 retained as shared-authoring candidate: a navigation change affected one shared layout vs four repeated source locations, with build overhead (~1.6–1.7 s initial build wall time) and reported 188 installed packages / 283 lock entries / ~165 MiB local dependency footprint. No material browser payload or performance advantage established; transitive license declarations include MPL/LGPL; no security/legal clearance. No independent Vite or SPA work without evidenced consequential necessity and owner approval. Preserve both archives and limitations as original evidence. No repeat of the whole FS-01 investigation required. SD-05 remains open, F-01 session isolation remains open, G3/G4 pending.

### DR-01 documentary findings

**Authorized by Angel, 2026-12-26, following FS-01 disposition; documentary review only, 1 h maximum.** Primary documentation and public standard-domain pricing reviewed 2026-12-26. Findings below are proposed for owner disposition, not a host, domain, subscription, architecture or budget approval. No account, deployment, settings, billing or purchase accessed or changed. No live hostname, entitlement, cost, DNS or deployment test performed.

#### Origin, delivery and operations

Browser origin is scheme + hostname + port; paths do not isolate projects ([MDN same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Same-origin_policy)). Use HTTPS and a dedicated origin if visitor-generated collection is in scope; even a distinct hostname does not prove the active-top-level-context, duplicate-tab/opener, restore or clock requirements. FS-02 must test both same-origin sibling paths and separate loopback origins; no real visitor data or production-origin probing. Host selection cannot resolve F-01 by itself. Example URLs are prospective, not verified live or available.

| Concern | GitHub Pages | Cloudflare Pages (static only) |
| --- | --- | --- |
| Default URL | Project site `https://legnapetitetour.github.io/portfolio-website/`; shares scheme/host/port with other account-level Pages paths; **not** sufficient isolation for visitor collection. Dedicated custom hostname is an alternative, subject to owner-approved domain, actual configuration, and isolation checks. [Overview](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages) | `https://<project>.pages.dev/` provides a project-specific prospective origin; custom hostname optional. Apex domain needs Cloudflare DNS zone/nameservers; subdomain can use CNAME subject to validation. [Custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/) |
| Static delivery | Free eligibility documented for public repositories, compatible with prebuilt documents. Account entitlement unverified. Project-base paths require prefix-aware links/assets and direct-route/404 checks. Custom-domain HTTPS enforcement supported when DNS/certificate correct. [HTTPS](https://docs.github.com/en/pages/getting-started-with-github-pages/securing-your-github-pages-site-with-https) | Prebuilt assets, extensionless routes, custom 404; include top-level 404 to avoid default SPA fallback masking missing routes. Enforce HTTPS/canonical origin and inspect preview paths. [Serving Pages](https://developers.cloudflare.com/pages/configuration/serving-pages/) |
| Relevant published limits | Published site 1 GB, soft monthly bandwidth 100 GB, deployment timeout 10 min, soft 10 builds/h (custom Actions workflow exception). Terms restrict commerce/transaction-oriented services; professional résumé/portfolio with evidence links is intended, no transactions/SaaS. [Limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits) | No charge per static asset request (no Functions); free 500 builds/month, one concurrent, 20 min timeout; 20,000 files, 25 MiB per asset. No implied unlimited service or support commitment. [Pricing](https://developers.cloudflare.com/pages/functions/pricing/) / [limits](https://developers.cloudflare.com/pages/platform/limits/) |
| Release/preview/rollback | Custom Actions artifact deployment with explicitly triggered release and environment/branch protection; CI build/verification separate from release. Standard hosted runners public repository free subject to limits; no paid runners/storage assumed. Preview locally/qualified artifact before release; no native per-PR public preview assumed. Rollback by redeploying previously retained verified static artifact/revision; verify SD-07/G4. [Publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site), [custom workflows](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages), [Actions billing](https://docs.github.com/en/actions/concepts/billing-and-usage) | Disable automatic production deploys if Git-integrated, default previews public so disable or explicitly control access. Direct upload can decouple build/release; prefer retained verified static artifact; built-in rollback only for retained production deployments (30-day retention with 100 latest/current exceptions). No preview secrets. [Branch controls](https://developers.cloudflare.com/pages/configuration/branch-build-controls/), [previews](https://developers.cloudflare.com/pages/configuration/preview-deployments/), [rollback](https://developers.cloudflare.com/pages/configuration/rollbacks/) |
| Provider logs/privacy | Pages explicitly documents visitor IP logging for security. Do not say no personal data is processed. Actual retention/configuration and disclosure to verify SD-06/07/G4. [Pages overview](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [privacy](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) | Policy documents processing end-user IP/traffic/routing data including potential customer logs; precise project-level log visibility/retention unverified. Policy update effective 2027-01-15; recheck before G3/release. Free service can terminate under self-serve terms. [Privacy](https://www.cloudflare.com/privacypolicy/), [terms](https://www.cloudflare.com/terms/) |
| Product lifecycle | Existing public Git repository and Pages docs support professional information site; fewer additional accounts/integrations, conditional dedicated hostname. | Material lifecycle uncertainty: current Pages documentation (Nov 2026) directs **new** Git-connected projects to Workers Builds and new static/CLI deployments to Workers Static Assets. Pages directions still document creation; future availability/new-project eligibility not verified. Do not silently replace with Workers; if warranted, obtain owner-approved narrow documentary shortlist adjustment (static-only, no Worker execution). [Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/), [direct upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) |

**Proposed direction:** GitHub Pages leads for essential/sample-only delivery simplicity, provided path routing is qualified. For visitor collection, shared default GitHub origin is disqualified as isolation boundary; prefer a dedicated custom hostname on GitHub Pages if justified and approved, or an isolated static-host project origin if available and appropriate. Cloudflare Pages remains a conditional comparison, not selected given new-project guidance. Required FS-02 isolation tests are independent of a host selection. No claim that CDN choice fixes the FS-01 navigation delay; real delivery/caching performance remains unmeasured. No analytics or experimental input transmitted to provider; ordinary service traffic still processed. Do not load third-party telemetry or put experiment state in request URLs; review actual logging and privacy disclosure in SD-06/G4. No real user input in preview/release artifacts.

#### NFR-13 proposed cost and effort envelope (CAD, not approved)

Assumptions: public portfolio repository, static-only assets, existing local tooling/free eligible standard CI/hosting, no paid backends, databases, additional SaaS, premium domains or new accounts/paid entitlements assumed; professional email/MS365 is independent. No domain ownership or availability verified. Indicative non-premium `.com` registration/renewal example Namespro CAD 22.71/year ([price table](https://www.namespro.ca/Pricing.asp?sec=1)); a CAD 60 upper planning allowance is a contingency for registrar/renewal variation, not a verified second quote. Prices subject to change; verify taxes/fees/renewal at procurement decision. No endorsement or purchase. Budget scenarios use Canadian-dollar pricing directly; no currency conversion required.

| Cost or effort item | Provider hostname | Optional dedicated standard domain |
| --- | ---: | ---: |
| Hosting static free-tier (conditional eligibility) | CAD 0 expected | CAD 0 expected |
| Domain initial registration / annual renewal | CAD 0 | CAD 23–60 pre-tax planning range each year incl. first year; no premium name assumed |
| DNS/HTTPS, standard CI, existing dev tools | CAD 0 incremental assumed | CAD 0 incremental assumed; check actual DNS/CI entitlements & artifact storage |
| Additional paid services / backend / analytics | CAD 0, excluded | CAD 0, excluded |
| First-year / recurring direct spend | CAD 0 expected | CAD 23–60/year before applicable tax/fees |
| Owner maintenance effort (both) | 1–2 h/month estimated | 1–2 h/month estimated |
| Initial release setup/recovery/verification effort | 2–4 h estimated within later M4/M8 planning, not additive commitments | 3–5 h estimated including DNS/cert verification within M4/M8, revisit at G3 |

**Proposed ceiling/review triggers:** CAD 0 committed now; optional dedicated domain and aggregate annual cash ceiling CAD 75 incl. taxes/fees only as planning proposal requiring explicit owner approval before procurement; no other paid service. Maintenance ceiling 2 h/month (24 h/year) outside initial milestone setup, actual effort recorded. Review before G3, before release, annually before renewal and on provider terms/availability/price change (including 2027-01-15 Cloudflare privacy change), any paid dependency or estimate beyond ceiling, 70% of documented resource limits (site size, bandwidth/build/file counts, where observable), evidence of origin/privacy failure, or sustained maintenance beyond limit. Stop/return to owner rather than silently purchase or weaken requirements; verify actual CI/hosting entitlements, limits, storage, fees and disclosure before release. Estimations are not measured costs, guarantees or procurement authority.

**Proposed DR-01 disposition:** supported with bounded limits for documentary screening; owner confirmation pending for the origin constraints, cost/effort ceiling and whether to retain Cloudflare Pages or authorize limited review of successor static-assets offering. No deployment, paid commitment, account changes or final technology selection. FS-02 execution remains unauthorized until its own separate owner-approved envelope. SD-05 and F-01 open; NFR-03 responsiveness remains unresolved; G3/G4 pending.
