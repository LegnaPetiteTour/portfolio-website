# Concept and Experience — Portfolio Website

**Phase:** II — Experience and Requirements Design  
**Status:** In progress — ED-01 through ED-05 accepted; [requirements](requirements.md) maintained separately  
**Owner:** Angel  
**Baseline:** [Product Vision v1.0](product-vision.md) and [G1 decision](research-and-analysis.md#g1--discovery-and-concept-decision)  
**Method:** [Repository working instructions](AGENTS.md)

This document records approved experience decisions and their rationale. Requirements and acceptance criteria are defined in [requirements.md](requirements.md). G2, G3 and G4 remain pending. No implementation is authorized.

## ED-01 — Experience concept and narrative

**Disposition:** Accepted by Angel, 2026-12-23.

### Narrative premise

Energy, information and systems form the central metaphor. Human agency initiates change: an apparently inactive structure responds to an external event; communication produces relationships; collective behaviour becomes observable and invites investigation. The portfolio connects this narrative to actual engineering evidence and professional engagement.

| Act | Narrative intention | Experience concept |
| --- | --- | --- |
| I — Potential | Structure and initial conditions | Dormant graphite cubic surface; stillness, depth, directional light and subtle perspective. |
| II — Activation | Causality and state change | Visitor interaction produces localized deformation, transient concentric ripples and occasional sparks at affected cubes. Inactivity before transformation permits a return to calm. |
| III — Communication | Relationships and information flow | Sparse, transient geometric transmission routes connect activated components; restrained sequential communication rather than continuous neon activity. |
| IV — Transformation | Collective behaviour | Continued interactions lead to a progressively white surface; a few nodes continue communicating sequentially. Surface interaction concludes and professional destinations become prominent. Direct access remains available throughout. |
| V — Understanding | Engineering reasoning | Inspect the visitor-generated experimental inputs, selected system behaviours, projects, decisions and evidence; investigate bounded alternative conditions. |
| VI — Connection | Human engagement | Facilitate actual professional contact, employment and collaboration without requiring the prior acts. |

Acts I–IV form an optional finite introduction. Acts V–VI describe narrative purposes, not mandatory successive pages. Exact spark probabilities, interaction thresholds, timings, camera choreography, lighting, colours, geometry and supported devices remain for subsequent design and feasibility review.

### Experience destinations (working names)

| Destination | Narrative responsibility |
| --- | --- |
| Landing | Discover causality, activation, connectivity and transformation. |
| Work | Discover how systems are built; problem, decisions, implementation, verification, limitations and source evidence. |
| Lab | Discover how systems behave; observe current experiment events and compare a bounded modeled scenario, or use a clearly identified sample input when bypassing immersion. |
| About | Discover the engineer; professional direction, academic development, transferable skills and engineering philosophy grounded in evidence. |
| Contact | Establish an actual professional connection with minimal friction; independent of experiment state. |

Use a shared geometric, spatial and tonal language without reproducing the same interaction everywhere. Landing is atmospheric; Work is structured and analytical; Lab is investigative; About is human and restrained; Contact is direct. Visual references are conceptual only; ED-04 defines the accepted direction, not final design assets or technology.

### Return and renewal

Investigate preserving the transformed state when returning within the current session and providing an explicit option to start a new experiment. Visual dormancy and experiment reset are conceptually distinct; detailed state retention, navigation and reset semantics remain to be resolved in ED-05/requirements. Session-local experimental data by default, no visitor profiling or central collection; see RA-05.

### Accepted decisions

| ID | Decision |
| --- | --- |
| ND-01 | Energy, information, systems and human agency govern the central metaphor. |
| ND-02 | Potential → Activation → Communication → Transformation → Understanding → Connection is the narrative progression. |
| ND-03 | A finite immersive landing experience progresses from dormant graphite to activated white surface. |
| ND-04 | Work, Lab, About and Contact have distinct narrative responsibilities. |
| ND-05 | Preserve visual coherence without redundant interaction. |
| ND-06 | Optional linear introduction followed by non-linear exploration, with direct access throughout. |
| ND-07 | Investigate same-session state preservation and explicit experimental renewal. |
| ND-08 | Distinguish narrative representation, observed events, derived metrics, simulated behaviour and functional engineering implementations. |

Emotional intentions (curiosity, discovery, fascination, satisfaction, confidence, trust and openness) and intellectual intentions (structure, causality, relationships, behaviour, reasoning and investigation) are hypotheses, not observed visitor outcomes. Scope remains constrained by G1; no technology selection, prototype or release commitment is made.

## ED-02 — Information architecture

**Disposition:** Accepted by Angel, 2026-12-23, with the public-facing destination renamed **Lab** (formerly Interactive Systems Observatory in Phase I). The Lab is the portfolio's experimental experience, not the independent Miktos Lab research environment. Historical discovery terminology remains intact in the research record; scope is unchanged.

### Logical information hierarchy

Home provides immediate professional identity, direct navigation and the optional immersive introduction. The approved primary navigation order is **Work, Lab, About, Contact**. Home remains directly accessible. Lab is conditional on feasibility and subsequent gates; omit it rather than publish an empty destination if deferred.

| Destination | Information hierarchy |
| --- | --- |
| Home | Name and professional direction; optional immersive narrative; direct professional navigation. |
| Work | Curated projects → case study overview → problem/context, research/constraints, design/trade-offs, implementation, verification/results, limitations and source evidence as applicable. EXP-001 is the leading candidate subject to publication qualification. |
| Lab | Current or clearly identified sample experiment → observation → bounded scenario comparison → analysis/interpretation → related engineering evidence. Reproducible research and exports are later candidates where justified. |
| About | Professional identity/direction, engineering philosophy, academic development, evidence-linked capabilities, relevant experience, development goals and resume. |
| Contact | Direct professional email and relevant professional links; meeting/scheduling optional if adopted. No automatic requirement for a contact form, backend or account. |

The hierarchy describes content relationships, not page counts, URLs, software components or technical architecture. Work offers progressive depth for recruiters, managers, engineers and specialists without requiring separate pages for each level.

### Navigation and information ownership

- Primary navigation: direct access to the principal destinations; Home/identity control clearly identifiable. The immersive sequence is never a prerequisite.
- Contextual navigation: link Lab results to related Work evidence and About capabilities to relevant case studies; connect related destinations with meaningful labels.
- External navigation: link to independent source repositories and relevant professional resources; clearly distinguish links from in-site actions.
- Authoritative sources: About for profile and competencies; Work for project summaries; independent repositories for original technical evidence; Lab for current session-local experiment data; Contact for contact mechanisms; project documentation for product requirements and design. Summarize and link rather than duplicate.
- Alternatives: essential Home/Work/About/Contact structure remains fallback if Lab is deferred. Additional top-level Research, Skills, Education or Blog sections are not justified initially; revisit if actual content warrants.

### Accepted decisions

| ID | Decision |
| --- | --- |
| IA-01 | Home plus Work, Lab, About and Contact as candidate destinations; Lab replaces former public Observatory label. |
| IA-02 | Prioritize Work in professional navigation and content hierarchy. |
| IA-03 | Progressive technical depth within coherent case studies. |
| IA-04 | Organize Lab around observation, experimentation, analysis and evidence, including a sample path. |
| IA-05 | One authoritative source per information category; link rather than duplicate. |
| IA-06 | Combine direct primary, contextual and external navigation. |
| IA-07 | Avoid redundant primary sections and omit deferred conditional capabilities. |

## ED-03 — Visitor journeys

**Disposition:** Accepted by Angel, 2026-12-23 (UJ-01–UJ-07).

### Audience and journey models

The journeys are conceptual hypotheses informed by PV-02 and RA-01; no observed recruiter or visitor behaviour is claimed. These are paths through content, not tracked profiles, access modes or required sequences. Visitors may move freely among them.

| Journey | Typical intent and candidate path | Desired outcome |
| --- | --- | --- |
| Professional | Recruiter/manager: direct entry → About and/or Work → case overview → Contact, as desired. | Identify professional direction and credible evidence efficiently; no immersion prerequisite. |
| Technical | Engineer/manager/architect: Home or shared case link → Work → case study → implementation, verification, limitations and source → related Lab or independent repository. | Independently assess engineering reasoning and evidence. |
| Experimental | Curious visitor/collaborator/technical audience: optional introduction → meaningful events → transformation or voluntary exit → Lab → observation → scenario comparison → interpretation/related Work. | Understand how inputs produce system behaviour and how changing conditions affects outcomes. |

Home-to-Lab continuity: the completed introduction may invite the visitor to explore the experiment just created, while Work, About and Contact remain equally accessible. The Lab can use meaningful current-session input, including a partial experiment if suitable and explicitly identified; otherwise offer a clearly labeled sample. The invitation, partial-input eligibility and exact state semantics remain open for interaction design.

### Alternative paths and candidate validation tasks

| Scenario | Intended experience |
| --- | --- |
| Direct entry or shared project link | Reach the requested professional content without a compulsory introduction. |
| Interruption or voluntary exit | Preserve navigation; investigate useful partial data and same-session return, and clear explicit renewal. |
| Lab without usable experiment | Offer sample input; distinguish observed, derived and simulated outcomes. |
| Reduced motion, keyboard/touch or unavailable 3D | Maintain essential content and appropriate alternative interaction; investigate equivalent experimental access. |
| Lab deferred | Essential professional journeys remain complete and independent. |

Candidate journey-based verification: identify professional direction (PV-07's provisional 30-second indicator) and find contact; inspect case study implementation evidence; understand one bounded scenario comparison; access essential content without immersion; continue after interrupted or unavailable rendering. Formal criteria and test environments are later work.

### Accepted decisions

| ID | Decision |
| --- | --- |
| UJ-01 | Professional, technical and experimental journeys without fixed visitor profiling. |
| UJ-02 | Direct entry and visitor freedom throughout. |
| UJ-03 | Progressive technical exploration from summaries to independently inspectable evidence. |
| UJ-04 | Meaningful Home-to-Lab continuity using the current experiment. |
| UJ-05 | Clearly labeled sample when no usable current experiment exists. |
| UJ-06 | Support interruptions, deep links, alternate inputs, reduced motion and rendering fallback. |
| UJ-07 | Validate meaningful visitor outcomes rather than isolated interface elements alone. |

## ED-04 — Creative and visual direction

**Disposition:** Accepted by Angel, 2026-12-23 (VD-01–VD-07). The palette is a starting point, not a fixed production specification; colours may evolve during building and validation while preserving the accepted direction.

### Visual language and intent

Emergence through interaction expresses the ED-01 narrative: a dormant modular system responds, communicates, transforms and becomes understandable. Architectural minimalism, industrial materiality, Swiss editorial composition and scientific visualization provide a coherent visual vocabulary. Avoid cyberpunk styling, excessive neon, continuous decorative motion, gratuitous technical indicators and unnecessary rendering complexity. Engineering evidence takes precedence over spectacle.

| Candidate colour | Reference value | Purpose |
| --- | --- | --- |
| Deep graphite | `#0E1013` | Dormant environment and depth |
| Charcoal | `#24282D` | Structural surfaces |
| Steel grey | `#858D96` | Secondary geometry/information |
| Porcelain | `#F1F2F3` | Transformed surfaces and editorial areas |
| Pure light | `#FFFFFF` | Activation and luminous emphasis |
| Signal blue | `#739AB7` | Restrained communication accent |

These are exploratory reference values, not design tokens or verified contrast combinations. Refine them through visual, accessibility and feasibility evaluation; meaningful information must not rely on colour alone.

### Spatial and editorial treatment

Regular cubic geometry, matte/satin material, directional asymmetric lighting, volumetric shadows and three-quarter perspective communicate solidity and depth. Subtle camera movement supports immersion without becoming a prerequisite for using the interface. The surface is a responsive geometric system, not an ocean simulation. Exact materials, geometry, camera choreography and rendering techniques remain design/feasibility decisions.

The visual storyboard follows ED-01 Acts I–IV: calm graphite → localized ripple and activation → sparse transient communication and progressive transformation → predominantly white, with three or four modules communicating sequentially and primary destinations prominent. Surface activation concludes at transformation completion; direct navigation remains available throughout. Timing, probabilities and thresholds remain open.

| Destination | Visual treatment |
| --- | --- |
| Work | Structured editorial case studies; diagrams and evidence over decoration. |
| Lab | Scientific/technical information hierarchy; distinguish observed, derived and simulated data. |
| About | Human, restrained editorial presentation grounded in actual qualifications and experience. |
| Contact | Minimal, direct professional connection. |

Use neutral sans-serif typography, monospaced technical text where useful, structured grids, deliberate spacing and functional icons. Font selection, layout dimensions and visual references are preliminary. Motion conveys causality, propagation, activation, communication, state change or spatial depth; remove movement that serves no meaningful experiential purpose. Respect reduced-motion and accessible alternatives.

### Accepted decisions

| ID | Decision |
| --- | --- |
| VD-01 | Architectural, industrial, Swiss editorial and scientific visual identity. |
| VD-02 | Graphite-to-white narrative with restrained blue accents; reference palette may evolve during implementation. |
| VD-03 | Modular cubic geometry, dramatic directional lighting and subtle camera movement. |
| VD-04 | Four-act visual progression of the optional landing experience. |
| VD-05 | Distinct but coherent visual environments for Work, Lab, About and Contact. |
| VD-06 | Restrained typography and structured editorial composition. |
| VD-07 | Purpose-driven motion rather than decorative animation. |

Professional credibility, narrative coherence and differentiation are intended outcomes, not validated results. Accessibility, rendering performance, implementation simplicity and maintainability require subsequent evaluation. No final assets, layouts, production technology or technical feasibility claims are approved by this activity.

## ED-05 — Interaction design

**Disposition:** Accepted in the owner's agreement to proceed; consolidated 2026-12-24. IX-01–IX-09 define behaviour, not a production architecture.

### Behavioural state model

| State | Behaviour and transition |
| --- | --- |
| Dormant | Graphite surface at rest; accepted activation enters Activated. |
| Activated | Deliberate interactions produce finite localized depression/ripples, occasional sparks and sparse communication. Continued valid input reaches the transformation threshold; inactivity after residual effects dissipate returns to Dormant. |
| Transforming | Additional valid inputs progressively illuminate the surface. Completion enters Transformed; inactivity before completion returns to Dormant and resets visual progression. |
| Transformed | Predominantly white; surface activation disabled; three or four modules communicate sequentially as an ambient demonstration. Explicit restart returns to Dormant with a new experiment. |

Direct navigation is independent of state. Click/tap or equivalent deliberate accessible activation identifies an origin; repeated deliberate clicks are valid, but hover, holding, camera movement, navigation and outside clicks do not create activation events. Overlapping finite ripples are supported with bounded displacement; no full fluid simulation. Sparks may be probabilistic, while completion is interaction-count-driven rather than random. Signals have source, destination and bounded lifetime; no unbounded recursive communication. Exact thresholds, timing, visual probabilities, propagation rules and effect limits require design and verification.

Visual state and experiment lifecycle are separate. Inactivity resets incomplete visual progression but retains useful local experiment data. Leaving Home suspends unnecessary scene activity; returning in the same session restores completed transformation or a calm incomplete experience. Explicit restart replaces the current experiment; warn if useful data would be lost. No cross-session retention, experiment history or accounts by default.

### Lab interaction and observability

Capture only justified experimental input order, relative timing, module/location, bounded propagation/affected modules, signal events and state changes sufficient for the investigation. Distinguish recorded system events, derived measures and modeled outcomes. Avoid per-frame capture, profiling and central collection. The visitor-generated dataset closes at transformation completion; subsequent ambient communication is not experimental input. A useful partial dataset is labeled partial; otherwise provide a clearly identified sample.

Prioritize one bounded local system-capacity investigation: compare the same input sequence under alternative processing capacity, document model assumptions and identify backlog/outcomes as simulated. Advanced idempotency, retries, routing, backpressure, exports and R-based analysis remain potential independent investigations rather than initial commitments. Exact input eligibility, model clock, aggregation, limits and verification remain open. Accessible activation or sample path must preserve essential navigation without requiring 3D or motion; do not duplicate the full visual implementation for alternatives.

### Accepted decisions

| ID | Decision |
| --- | --- |
| IX-01 | Four primary behavioural states. |
| IX-02 | Deliberate, explicit and identifiable activation. |
| IX-03 | Bounded propagation and overlapping interactions. |
| IX-04 | Sparse sequential bounded communication. |
| IX-05 | Interaction-driven transformation with controlled visual variation. |
| IX-06 | Separate visual dormancy from local experiment retention and explicit restart. |
| IX-07 | Meaningful experimental data; one priority system-capacity investigation; ambient activity excluded. |
| IX-08 | Accessible alternatives and meaningful sample/partial input paths. |
| IX-09 | Avoid unjustified implementation complexity, persistent visitor data, per-frame recording and full-scene replay. |

No numerical threshold or model has been qualified. G2 requirements and G3 system design remain pending.

## Subsequent activities

- ED-06 — Functional requirements accepted; see [requirements.md](requirements.md).
- ED-07 — Non-functional requirements.
- ED-08 — Requirements validation and G2 preparation.
