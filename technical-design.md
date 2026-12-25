# Portfolio Website — Technical Design

**Version:** 0.2 — SD-01 and SD-02 accepted  
**Owner:** Angel  
**Phase:** III — System and software design  
**Baseline:** [Requirements v1.0 / G2 decision](requirements.md#g2--experience-and-requirements-decision), [Product Vision v1.0](product-vision.md), [concept and experience](concept-and-experience.md), [roadmap](roadmap.md); main revision `47113b7`.  
**Status:** SD-01 system context and architectural drivers accepted by Angel on 2026-12-25; SD-02 architectural investigation shortlist accepted by Angel on 2026-12-25; SD-03 authorized. No final architecture, stack, feasibility spike or production implementation approved; G3 remains pending. README owns current project status.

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
