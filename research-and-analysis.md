# Research and Analysis — Portfolio Website

**Phase:** I — Discovery and concept development  
**Activity:** 02 — Research and Analysis  
**Status:** Complete — G1 approved 2026-12-23  
**Baseline:** [Product Vision v1.0](product-vision.md)  
**Method:** [Repository working instructions](AGENTS.md)

This document records relevant evidence, findings, implications and open questions. It is extended as investigations are reviewed. Findings do not constitute requirements, architectural selections or G1 approval.

## RA-01 — Industry and audience analysis

**Research date:** 2026-12-22  
**Disposition:** Findings accepted by the owner; retain product vision without modification at this stage.

### Question and method

What evidence of competence is relevant to software engineering, backend and integration candidates? Compare selected Canadian and Swiss employer descriptions with competency frameworks and hiring guidance. Use more experienced roles as progression references, not immediate eligibility claims. This purposive, qualitative sample is not representative of the labour market. No recruiter interviews were conducted.

### Employer evidence

| Employer / region | Role and experience | Selected evidence |
| --- | --- | --- |
| [Solace, Ottawa](https://emplois.ca.indeed.com/viewjob?jk=36e1ea319c7a012e) | Junior software developer | Java or TypeScript foundations, REST, experimentation, collaboration; testing, messaging and CI/CD desirable |
| [Capco, Toronto](https://job-boards.greenhouse.io/capco/jobs/8418203) | Backend developer, 3+ years | Java, Spring Boot, backend reliability and integration |
| [Scotiabank, Toronto](https://jobs.scotiabank.com/job/Toronto-Software-Engineer%2C-Global-Payments-Technology-%28Backend-Java-Developer%29-ON/604531517) | Backend software engineer, 5+ years | Java, Spring Boot, Kafka, SQL, REST, code reviews and troubleshooting |
| [Telesat, Ottawa](https://ca.linkedin.com/jobs/view/integration-specialist-at-telesat-4501398890) | Integration specialist, 5+ years | Programming, secure APIs, event streaming, integration patterns and root-cause analysis |
| [Tecost, Fribourg](https://www.tecost.ch/fr/jobs) | Junior engineer | Java EE, SQL, requirements, design, implementation, deployment, testing, documentation |
| [Audensiel, Valais](https://www.audensiel.com/developpeur-java) | Java developer, 2+ years | Requirements modelling, application design, unit and integration testing |
| [Digital Solutions, Valais](https://www.digital-solutions.io/postes-a-pourvoir/developpeur-java-angular-valais/) | Java developer, 5+ years | Java, Spring Boot, Hibernate, GitLab, application development and deployment |
| [API SA, Geneva](https://ch.linkedin.com/jobs/view/ing%C3%A9nieur-int%C3%A9gration-ing%C3%A9nieure-int%C3%A9gration-at-api-sa-4337634285) | Integration engineer, 5+ years | Middleware, Java, Camel, Kafka, SQL, API management and resilience |

Job descriptions were retrieved on the research date. Solace, Telesat and API SA descriptions are job-board copies; availability and requirements can change. Geneva is a technical comparison, not a relocation recommendation.

### Competency and hiring references

- [SFIA 9 software engineering competencies](https://sfia-online.org/en/sfia-9/sfia-views/software-engineering-competencies/?path=%2Fglance) and [responsibility levels](https://sfia-online.org/en/sfia-9/responsibilities): distinguish professional capabilities from responsibility, autonomy and influence. [Solution architecture](https://sfia-online.org/en/sfia-9/skills/solution-architecture) is defined at levels 4–6. Use levels 2–3 only as a near-term development reference, not an assessment or certification.
- [Microsoft technical interviews](https://careers.microsoft.com/v2/global/en/hiring-tips/technical-interviewing) and [early-career interviews](https://careers.microsoft.com/v2/global/en/hiring-tips/student-interviewing): examine foundational knowledge, reasoning, implementation, testing and capacity to learn.
- [Amazon software development interview topics](https://www.amazon.jobs/content/en-gb/how-we-hire/interview-prep/software-development-topics): practical coding and system design assessment.
- [GitHub professional profile guidance](https://docs.github.com/en/account-and-profile/tutorials/using-your-github-profile-to-enhance-your-resume): select relevant projects; make code, setup and verification easy to inspect.
- [UK Government software developer capability framework](https://understand-digital-data-roles-skills.service.gov.uk/role/software-developer/): distinguishes junior component delivery and learning under guidance from increasingly autonomous professional responsibilities.

These references describe particular frameworks and employers; they do not establish that every employer uses the same criteria.

### Competency-to-evidence mapping (candidate)

| Competency / SFIA reference | Candidate portfolio evidence |
| --- | --- |
| Requirements engineering (REQM) | Problem definition, requirements, acceptance criteria |
| Software design (SWDN) | Component responsibilities and justified design decisions |
| Development (PROG) | Readable, reproducible Java implementations |
| Systems design (DESN) | System models and communication flows |
| Systems integration (SINT) | Functional interfaces and interoperable applications |
| Data modelling (DTAN) | Data models, constraints and persistence |
| Functional testing (TEST) | Verified behaviours and failure scenarios |
| Non-functional testing (NFTS) | Measured reliability and performance characteristics |
| Solution architecture (ARCH) | Alternatives, trade-offs and system-level reasoning, without implying professional architect status |

[Miktos Lab Notebook](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook) records EXP-001 as an experiment in local database-backed idempotent operation creation, with 27 passing JUnit tests, 20 additional successful concurrency-test executions, rollback verification and simulated response-loss and persistence recovery. It is a candidate case study, not proof of production readiness or distributed exactly-once execution. The recorded results were reviewed, not independently rerun; RA-03 will assess underlying evidence.

### Findings and implications

| ID | Finding | Implication |
| --- | --- | --- |
| F-01 | Engineering fundamentals recur within the selected roles. | Prioritize demonstrated implementation competence. |
| F-02 | Integration combines software, data, communication and reliability. | Prefer meaningful related projects to unrelated technology demonstrations. |
| F-03 | Professional responsibility increases with autonomy and accountability. | Distinguish current skills, development goals and long-term architecture aspirations. |
| F-04 | Selected hiring guidance evaluates reasoning, implementation and verification. | Present engineering decisions and evidence alongside results. |
| F-05 | Several sampled roles require formal education and professional experience. | Academic development and portfolio projects complement rather than replace industry experience. |
| F-06 | Professional profile guidance favours relevant, understandable and inspectable projects. | Prioritize clarity, direct access and progressive technical depth. |
| F-07 | No reviewed source establishes that immersive storytelling improves employment outcomes. | Investigate its contribution through comparison and usability evaluation. |

### Question disposition

- RQ-01 (recruiter information needs): partially supported; direct research absent.
- RQ-02 (engineering maturity evaluation): supported by selected employer guidance.
- RQ-03 (project credibility): supported by professional profile guidance.
- RQ-04 (academic knowledge into practice): partially supported; RA-03 evidence audit required.
- RQ-05 (junior versus experienced responsibility): supported by sampled roles and competency frameworks.
- RQ-06 (interactive demonstration value): unresolved; RA-02 and RA-04.

### Conclusion

Retain the approved vision: engineering judgment and demonstrable competence first; research and meaningful projects second; immersive storytelling in support. A candidate visitor journey offers direct professional access and optional immersive exploration to the same evidence. This is not yet an approved experience design or implementation.

## RA-02 — Comparative portfolio analysis

**Research date:** 2026-12-22  
**Disposition:** Initial findings accepted by the owner as design research; no implementation or visual design approval.

### Question and method

Which presentation approaches convey professional identity, technical credibility, system behaviour and functional evidence? Review public reference content across six distinct examples. These are purposeful comparisons, not ranked competitors or templates to reproduce. No standardized browser, accessibility, performance or recruitment-outcome tests were conducted.

| Reference | Observed approach | Implication for the portfolio |
| --- | --- | --- |
| [Bruno Simon](https://bruno-simon.com/) | Navigable 3D portfolio, source code and development material | Immersion can demonstrate technical capability; do not require exploration for professional access. |
| [Brandur Leach — Idempotency keys](https://brandur.org/idempotency-keys) | Technical analysis of transaction boundaries, failure conditions and recovery | Explain engineering decisions and limitations; provide concise entry points. |
| [Simon Willison — Datasette](https://datasette.io/) and [source](https://github.com/simonw/datasette) | Functional tool, examples, tutorials, demonstrations and code | Enable progressive exploration and optional use of independent systems. |
| [Bartosz Ciechanowski — Mechanical Watch](https://ciechanow.ski/mechanical-watch/) | Manipulable visualizations revealing component behaviour | Make internal system relationships visible where useful. |
| [Josh W. Comeau — Interactive Guide to Flexbox](https://www.joshwcomeau.com/css/interactive-guide-to-flexbox/) | Interactive technical explanations; acknowledges small-screen constraints | Interaction should clarify a concept; verify supported devices and alternatives. |
| [Julia Evans](https://jvns.ca/) | Organized technical writing on networking, databases and other subjects | Clear explanation is professional evidence; use communication strengths in service of engineering. |

### Findings and implications

| ID | Finding | Implication |
| --- | --- | --- |
| F-08 | Immersive environments can demonstrate creative technical capability. | Retain the original landing narrative as a candidate. |
| F-09 | Technical explanations provide context for engineering decisions. | Prefer meaningful case studies over project galleries alone. |
| F-10 | Functional demonstrations provide an additional way to inspect technical work. | Investigate selected interactive engineering experiments. |
| F-11 | Progressive visualization can reveal system mechanisms. | Consider visualizing system relationships and information flow. |
| F-12 | Interactive experiences introduce device and usability trade-offs. | Preserve direct access and investigate fallbacks. |
| F-13 | Technical communication complements implementation evidence. | Present concise, clear explanations of engineering problems. |

Retain the approved product vision. Draw on these principles without reproducing any specific website. RA-04 must evaluate the value and usability of interaction; comparative observation does not establish improved hiring outcomes.

## RA-03 — Engineering evidence analysis

**Research date:** 2026-12-22  
**Disposition:** Findings and decisions D-01–D-05 accepted by the owner; publication qualification remains outstanding.

### Evidence and limitations

- [Miktos Lab baseline](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook/tree/654052c8d14c400d29703dde6b9be02ed2bdb97d): EXP-001 specification, design, implementation, tests and findings were inspected. Java/SQLite persistence, normalized requests, retry/conflict handling, transactions, constraints and rollback support a bounded local idempotency experiment. Historical records report 27 passing tests, 20 further concurrency-test runs and an independent-process probe. These results were not rerun in RA-03. The 27 declared test methods include a trivial setup test; test volume is not independent evidence of quality. Strict XML parsing of the pinned POM found a leading newline before its declaration; correct and verify in a clean build before publishing, without claiming Maven failed. Complete outstanding reproducibility/closure work and disclose limits (no distributed exactly-once or production readiness claim).
- XP-001: retain as foundational historical exploration; documented 24 automated and 13 manual checks were not rerun. Accessibility, mobile qualification and GPU resource reclamation have not been established.
- [XP-002 historical checkpoint](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook/tree/f9b6b49ba6ecd668d6c4352a3611f8a82811627c/03-fun-lab/personal-website/experience-prototypes/XP-002-geometric-wave-landing): preserve rendering and interaction lessons, not the implementation baseline. README's earlier checkpoint and 261 tests do not qualify subsequent changes. Recorded single-run callback timings are not GPU or display frame-rate evidence. Reconcile historical claims before any public case study.
- Autonomous energy and information systems remain conceptual; integration, distributed reliability and production operation are development areas, not demonstrated competencies.

### Findings and accepted decisions

| ID | Finding / implication |
| --- | --- |
| F-14 | EXP-001 is the leading candidate case study (D-01). |
| F-15 | Qualify reproducibility and close outstanding issues before presenting verified claims (D-02). |
| F-16 | Assess tests, architecture and documentation by decision value and risk reduction rather than count (D-04). |
| F-17 | XP-001 is an internal learning reference (D-03). |
| F-18 | XP-002 is historical evidence; extract lessons and avoid inheriting complexity or stale claims (D-03). |
| F-19 | Distinguish established evidence from integration/distributed-system development goals. |
| F-20 | Research autonomous energy/information systems and optional Microsoft 365 integration independently (D-05); neither is an initial release prerequisite. |

No modifications to Miktos Lab or qualification runs were performed in this investigation.

## RA-04 — Interactive experience research

**Research date:** 2026-12-22  
**Disposition:** Findings F-21–F-27 accepted by the owner; detailed experience design and implementation remain unauthorized.

### Research and implications

- [NN/g usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/) and [progressive disclosure](https://www.nngroup.com/articles/progressive-disclosure/): provide clear feedback, user control and immediate access to frequent tasks; progressively reveal technical detail.
- [Bret Victor — Explorable Explanations](https://worrydream.com/ExplorableExplanations/): interactive models can support understanding of a system's behaviour.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) and [animation from interactions](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions): provide keyboard-accessible navigation and reduced-motion alternatives; 2.3.3 is AAA and a useful design principle regardless of eventual conformance target.
- [Core Web Vitals](https://web.dev/articles/vitals): candidate reference benchmarks LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1 at the 75th percentile (mobile and desktop separately); formal targets later.

Candidate experience: activation (dormant graphite cubic surface and click-induced concentric ripples), connection (sparks and transient geometric signal trails), transformation (white surface and restrained communication among a few cubes), understanding (selected engineering work and profile), opportunity (professional contact). The immersive path remains optional; direct navigation to professional information is accessible from entry. Work progressively exposes problem, research, design, implementation, verification and limitations; optional exploratory or experimental interactions serve technical explanations. About and Contact prioritize clarity. Detailed sequences, visual design, scope, architecture and acceptance criteria remain for later gates.

| ID | Finding / implication |
| --- | --- |
| F-21 | Interaction must serve a narrative, exploratory or experimental purpose. |
| F-22 | Immersive and direct journeys should coexist. |
| F-23 | Progressive disclosure supports different levels of technical interest. |
| F-24 | Narrative consistency does not require uniform visual or technical treatment. |
| F-25 | Selected demonstrations can help explain engineering concepts and behaviour. |
| F-26 | Accessibility and performance constrain interactive design. |
| F-27 | The narrative should facilitate genuine professional engagement. |

No visitor studies, device testing or performance/accessibility qualification of the proposed experience were performed; employment effects remain unestablished.

## RA-05 — Feasibility and constraints

**Research date:** 2026-12-22  
**Disposition:** Preliminary findings F-28–F-37 accepted by the owner; unresolved technical questions retained. This is documentation-based feasibility research, not measured qualification, stack selection, scope approval or authorization for a spike.

### Candidate concept — Interactive Systems Observatory

**Disposition:** Owner endorsed the revised direction; feasibility, release scope, requirements and implementation remain subject to the decision gates. This replaces the earlier visitor-analytics proposition; the object of study is the system, not the visitor.

**Purpose:** The visitor's interaction with the immersive surface generates an experimental dataset from which system behaviour can be observed, explained, analyzed and explored under alternative conditions. The portfolio remains primarily a professional engineering showcase. Narrative participation is optional; direct professional access remains available.

**Candidate journey:** Activate the surface; observe ripples, sparks, communication and transformation; optionally inspect the resulting experiment; compare scenarios or explore a relevant engineering case; access professional work, profile and contact independently. The experience should connect abstract interaction to meaningful engineering evidence without requiring every section to share a simulation.

**Candidate data and investigations:**

- Inputs: affected surface coordinates or cube identities, interaction order and relative timing.
- System behaviour: ripple extent and displacement, distinct affected cubes, overlapping waves, spark generation, signal routes, communication and state transitions. Record only justified measurements at proportionate granularity, not every rendered frame by default.
- Evaluation: observed events, derived metrics and explicitly simulated outcomes must remain distinguishable. Do not represent simulated network delivery, capacity or routing as measurements of a real distributed system.
- Candidate experiments: compare the same logical operation and retry (idempotency, with a possible link to qualified EXP-001); compare arrival and processing rates (queueing, congestion, backpressure); investigate path selection and recovery. These are examples for feasibility review, not commitments.
- Reproducibility: investigate bounded replay of input sequences with controlled parameters and randomness; compare outcomes using documented assumptions. Consider exportable experimental data and reproducible R/Quarto analysis where justified. RStudio, a public dashboard, real-time streaming and external services are not required.
- Privacy: investigate keeping experiment state local and ephemeral by default, with reset and optional explicit export. No visitor profiling, traffic analytics, geography, cross-session tracking, contact-data linkage or centralized collection is part of this concept. Evaluate actual hosting/logging and export boundaries separately before release.
- Accessibility: visitors who bypass the immersive sequence can use a clearly labeled predefined experiment or equivalent accessible controls; essential navigation is independent of experiment state.

**Feasibility question:** Can one small, coherent experience generate inspectable system events and support one useful scenario comparison without excessive rendering, state, instrumentation, storage, verification or maintenance complexity? Compare aggregate-only observations, a bounded local event record and separate simulation use, including the option to defer the Observatory. Assess supported devices, event volume, determinism, performance, accessibility and implementation effort. No technology, schema, replay engine, backend, additional page, data collection or release commitment approved by this record.


### Feasibility findings

| ID | Finding / implication |
| --- | --- |
| F-28 | Static, browser-executed delivery is a viable candidate in principle; actual compatibility and performance remain unverified. |
| F-29 | Evaluate instanced geometry and render-on-demand for the calm/active surface. Three.js is a strong candidate, Babylon.js an alternative; Canvas 2D may provide a simplified alternative. Native WebGL and Unreal introduce greater complexity for the intended browser experience. No stack selected. |
| F-30 | Prefer meaningful system events and shared behavioural definitions over duplicated instrumentation or per-cube/per-frame records. Compare animation instrumentation, independent model and a bounded hybrid approach. |
| F-31 | Prefer one bounded local experiment to premature distributed infrastructure. Candidate: compare signal arrival and processing capacity, with documented queue assumptions and distinct observed versus simulated values. |
| F-32 | Scenario comparison requires controlled inputs, initial conditions, model parameters/version, relevant randomness and a simulation clock independent of display refresh. Full scene replay can be deferred. |
| F-33 | Browser-based descriptive analysis can complement independently authored reproducible R/Quarto reports; no R server required for static publications. |
| F-34 | Investigate WCAG 2.2 AA and reduced motion; direct keyboard-accessible navigation, non-colour-only cues, device/frame/input/resource measurements, context/fallback behaviour and privacy review constrain design. |
| F-35 | Microsoft 365 is optional independent professional infrastructure; Graph integration is separate research requiring justified least-privilege access. |
| F-36 | Static hosting and local computation may avoid dedicated server expenses; compare GitHub Pages and Cloudflare Pages within applicable limits. Development/maintenance time remains a primary constraint. |
| F-37 | Observatory must grow incrementally and not obstruct delivery of essential professional content. |

### References and constraints

- [Three.js instanced mesh](https://threejs.org/docs/pages/InstancedMesh.html), [on-demand rendering](https://threejs.org/manual/pages/rendering-on-demand.html), [MDN WebGL practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices): investigate batching, visual quality, inactive rendering, resource disposal and device variability.
- [MDN requestAnimationFrame](https://developer.mozilla.org/en-US/docs/Web/API/Window/requestAnimationFrame), [Math.random](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Math/random), [Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API): separate model and rendering time; preserve random decisions or control randomness; introduce workers only if profiling justifies overhead.
- [Quarto dashboards](https://quarto.org/docs/dashboards/): static publication is possible; optional backend is not necessary for initial analysis.
- Accessibility/performance references and candidate benchmarks are in RA-04. [Canadian privacy regulator's data minimization guidance](https://www.priv.gc.ca/en/privacy-topics/privacy-laws-in-canada/the-personal-information-protection-and-electronic-documents-act-pipeda/p_principle/principles/p_collection/): session-local experiment state reduces data exposure; review actual hosting, logs, export and applicable obligations before release; no compliance claim.
- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [Cloudflare Pages limits](https://developers.cloudflare.com/pages/platform/limits/) and [static asset pricing](https://developers.cloudflare.com/pages/functions/pricing/): investigate eligible static hosting, provider terms, quotas and custom domains before selection.
- [Microsoft Canada business pricing](https://www.microsoft.com/en-ca/microsoft-365/business/with-teams-plans-and-pricing), [Graph permissions](https://learn.microsoft.com/en-us/graph/permissions-overview): Business Basic with Teams CAD 9.50/user/month paid yearly (CAD 114/year before tax, annual auto-renewal), Standard CAD 19, Premium CAD 29.80 on the same basis as researched 2026-12-22. Basic includes web/mobile Office apps, domain email and Teams; desktop Office not included. Reconfirm at procurement; no subscription or integration approved. Domain registration and any server charges remain unquoted.

### Outstanding evidence

Visual fidelity on supported hardware, actual frame timing and input response, dormant behaviour and resource lifecycle, bounded event volume and model/renderer agreement, reproducible comparisons, accessible non-immersive path, data provenance/privacy, hosting suitability and workload/cost remain unresolved. EXP-001 publication qualification remains outstanding (RA-03). No new prototypes, benchmarks, recruiter tests or accessibility audits were performed.

## RA-06 — Research synthesis and concept evaluation

**Disposition:** Accepted by Angel on 2026-12-23 together with G1. This synthesis reviews RA-01–RA-05; it adds no measured performance, audience or qualification results.

### Alternatives and selection

| Concept | Benefits | Trade-off and disposition |
| --- | --- | --- |
| A — Conventional engineering portfolio | Direct access, evidence, achievable scope | Limited experiential differentiation; retain as independently valuable fallback. |
| B — Immersive portfolio | Distinctive narrative and visual identity | Interaction risks remaining decorative; retain useful narrative principles. |
| C — Participatory engineering portfolio | Professional evidence plus meaningful narrative, exploratory and experimental interaction | Conditional feasibility and scope discipline required; selected. |
| D — Comprehensive engineering simulation platform | Extensive research and integration potential | High complexity and operational risk; defer to independent research/future evolution. |

Qualitative comparison against PV-07 prioritizes engineering credibility and professional positioning, then UX/accessibility, technical quality, sustainability and visual differentiation. No empirical comparative scores or hiring-outcome claims are supported. Concept C combines credible engineering projects with an optional immersive narrative and Interactive Systems Observatory. The visitor's experimental inputs provide a connection between experience and engineering investigation, without profiling the visitor.

### Approved discovery scope

| Level | Disposition |
| --- | --- |
| Essential professional product | Profile and engineering direction; curated work; at least one qualified case study (EXP-001 leading candidate); inspectable technical evidence/source links; direct accessible navigation; professional contact; responsive presentation. Independently deliverable even if advanced experiences are deferred. |
| Distinctive initial experience | Conditional on subsequent experience/requirements and feasibility approval: one coherent dormant-to-active graphite/white geometric narrative, controlled ripples and bounded signal communication; observe meaningful session-local experimental events and compare one bounded scenario; accessible alternative or predefined example. No promise of full scene replay or production network functionality. |
| Future or independent work | Advanced simulations/replay, additional experiments, R publications, autonomous energy/information projects, real backend and Microsoft Graph integrations, multilingual experiences and other extensions. Microsoft 365 professional operations remain independent and optional. |

First Observatory candidate: use a documented bounded representation of the visitor's inputs to compare simulated arrival rates and processing capacity, inspect backlog and explain assumptions. Preserve data provenance and distinguish observed events, derived metrics and simulated outcomes. This remains a design candidate, not an implementation commitment.

### Consistency review and unresolved evidence

- Direct access and optional immersion coexist; visual consistency does not require uniform implementation. Use one coherent behavioural source where appropriate; avoid duplicating logic, unnecessary instrumentation or visitor profiling.
- Independent projects retain their lifecycles; Miktos Lab is not the portfolio's identity. XP-001/XP-002 are historical references. EXP-001 must still be qualified, including reproducibility and limitations, before presenting verified claims.
- The Observatory refines the existing PV-05/PV-06 exploratory and experimental capabilities; no substantive amendment to Product Vision v1.0 is required.
- Phase II resolves detailed narrative, visitor journeys, content/information architecture, event semantics, experimental boundaries, supported environments, prioritized requirements and acceptance criteria. Phase III resolves stack, model/renderer responsibilities, resource limits, bounded feasibility evidence, deployment/cost and verification plan. Privacy and accessibility must be evaluated before release. Recruiter usability and hiring-outcome effects remain unverified.
- No production implementation, dependencies, scaffolding, procurement or feasibility spike is authorized by this gate.

### G1 — Discovery and concept decision

**Outcome:** Approved  
**Date:** 2026-12-23  
**Decision owner:** Angel  
**Evidence:** [Product Vision v1.0](product-vision.md), RA-01–RA-06 in this record and the [governing standard](AGENTS.md).

| ID | Approved decision |
| --- | --- |
| G1-01 | Retain Product Vision v1.0 and professional employment-oriented purpose. |
| G1-02 | Accept the consolidated research and its stated limitations. |
| G1-03 | Adopt Concept C — Participatory Engineering Portfolio. |
| G1-04 | Prioritize the essential professional product; immersion and one bounded Observatory experiment remain subject to validated feasibility and subsequent gates. |
| G1-05 | Keep advanced simulations, independent applications and professional infrastructure outside mandatory initial delivery. |
| G1-06 | Preserve accessibility, privacy, engineering credibility, maintainability and proportionate complexity. |
| G1-07 | Authorize Phase II — Experience and Requirements Design. G2, G3 and G4 remain pending. |

Unresolved risks are retained above and in RA-03/RA-05. Reopen G1 if material purpose or scope changes. README identifies the next authorized activity.
