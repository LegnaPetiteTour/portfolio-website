# Concept and Experience — Portfolio Website

**Phase:** II — Experience and Requirements Design  
**Status:** In progress — ED-01 through ED-03 accepted; ED-04 underway  
**Owner:** Angel  
**Baseline:** [Product Vision v1.0](product-vision.md) and [G1 decision](research-and-analysis.md#g1--discovery-and-concept-decision)  
**Method:** [Repository working instructions](AGENTS.md)

This document records approved experience decisions and their rationale. Requirements and acceptance criteria will be defined separately when justified. G2, G3 and G4 remain pending. No implementation is authorized.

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

Use a shared geometric, spatial and tonal language without reproducing the same interaction everywhere. Landing is atmospheric; Work is structured and analytical; Lab is investigative; About is human and restrained; Contact is direct. Visual references are conceptual only; no final design or technology is approved.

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

## Remaining activities

- ED-04 — Creative and visual direction.
- ED-05 — Interaction design.
- ED-06 — Functional requirements.
- ED-07 — Non-functional requirements.
- ED-08 — Requirements validation and G2 preparation.
