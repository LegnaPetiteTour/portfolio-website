# Portfolio Website — Technical Design

**Version:** 0.1 — SD-01 accepted  
**Owner:** Angel  
**Phase:** III — System and software design  
**Baseline:** [Requirements v1.0 / G2 decision](requirements.md#g2--experience-and-requirements-decision), [Product Vision v1.0](product-vision.md), [concept and experience](concept-and-experience.md), [roadmap](roadmap.md); main revision `47113b7`.  
**Status:** SD-01 system context and architectural drivers accepted by Angel on 2026-12-25; SD-02 authorized. No architecture, stack, feasibility spike or production implementation approved; G3 remains pending. README owns current project status.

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
