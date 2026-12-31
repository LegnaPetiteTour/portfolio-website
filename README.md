# Portfolio Website

An interactive professional portfolio exploring software engineering, systems integration and the relationship between energy, information and connectivity.

## Purpose

Present engineering work through a distinctive, accessible experience that leads visitors to credible project evidence. The website represents its author's professional identity; Miktos Lab is the originating research environment, not the website's brand.

## Current phase

**Phase III — System and software design**  
**Initiated:** 2026-12-24  
**Phase I:** Complete — [Product Vision v1.0](product-vision.md) and [Research and Analysis / G1 decision](research-and-analysis.md#g1--discovery-and-concept-decision).  
**Phase II — Experience and requirements design:** Complete — [requirements v1.0 / G2 decision](requirements.md#g2--experience-and-requirements-decision).  
**Activity 01 — Experience concept and narrative (ED-01):** Accepted — [Concept and Experience](concept-and-experience.md).  
**Activity 02 — Information architecture (ED-02):** Accepted — primary navigation: Work, Lab, About, Contact ([decisions](concept-and-experience.md#ed-02--information-architecture)).  
**Activity 03 — Visitor journeys (ED-03):** Accepted — [decisions](concept-and-experience.md#ed-03--visitor-journeys).  
**Activity 04 — Creative and visual direction (ED-04):** Accepted — [decisions](concept-and-experience.md#ed-04--creative-and-visual-direction); palette remains adjustable.  
**Activity 05 — Interaction design (ED-05):** Accepted — [decisions](concept-and-experience.md#ed-05--interaction-design).  
**Activity 06 — Functional requirements (ED-06):** Accepted 2026-12-24 — [FR-01–FR-22 and acceptance criteria v0.2](requirements.md).  
**Activity 07 — Non-functional requirements (ED-07):** Accepted 2026-12-24 — [NFR-01–NFR-13](requirements.md#ed-07--non-functional-requirements); targets subject to feasibility confirmation.  
**Activity 08 — Requirements validation and G2 preparation (ED-08):** Accepted 2026-12-24 — [validation and G2 decision](requirements.md#ed-08--requirements-validation-and-g2-preparation).  
**Phase III activity SD-01:** Accepted 2026-12-25 — [system context and architectural drivers](technical-design.md#sd-01--system-context-and-architectural-drivers).  
**Phase III activity SD-02:** Accepted 2026-12-25 as investigation direction — [architectural alternatives and technology evaluation](technical-design.md#sd-02--architectural-alternatives-and-technology-evaluation); F-01 feasibility risk retained.  
**Phase III activity SD-03:** Accepted 2026-12-25 — [domain, behavioural and data modelling v0.4](technical-design.md#sd-03--domain-behavioural-and-data-modelling); F-01 remains open.  
**Phase III activity SD-04:** Accepted 2026-12-25 — [responsibilities, interfaces and lifecycle v0.5](technical-design.md#sd-04--responsibilities-interfaces-and-lifecycle); F-01 remains open.  
**Phase III activity SD-05:** [Bounded feasibility plan v0.6 accepted in principle](technical-design.md#sd-05--bounded-feasibility-planning-and-investigation) — 2026-12-25; SD-05 remains open, evidence and dispositions pending. [FS-01 evidence disposition](technical-design.md#fs-01-evidence-disposition) accepted 2026-12-26 — supported with bounded limitations; [DR-01 documentary findings](technical-design.md#dr-01-documentary-findings) accepted 2026-12-26 — supported with bounded limitations; [FS-02 bounded execution authorization](technical-design.md#fs-02-execution-authorization-proposal) approved 2026-12-26; execution concluded by owner direction 2026-12-27; [FS-02 evidence review](technical-design.md#fs-02-evidence-review) accepted 2026-12-27 with bounded limitations; initial visitor-generated collection deferred, sample Lab and independent visual direction retained as candidates. [FS-03 bounded execution authorization](technical-design.md#fs-03-execution-authorization-proposal) approved 2026-12-27; [FS-03 evidence review](technical-design.md#fs-03-evidence-review) accepted 2026-12-31 — supported with bounded limitations, execution concluded; Three.js retained as leading rendering candidate, not selected. [FS-04 documentary assessment](technical-design.md#fs-04-documentary-and-mathematical-assessment) accepted by Angel 2026-12-31 — supported with bounded limitations for the fixed sample Lab; independent integration review pending; no executable FS-04 authorized. NFR-10 qualification pending. NFR-03/04/05 and F-01 remain unresolved. No production implementation authorized.

| Decision gate | Status |
| --- | --- |
| G1 — Purpose, research, concept and scope | Approved — 2026-12-23 ([decision](research-and-analysis.md#g1--discovery-and-concept-decision)) |
| G2 — Experience, requirements and acceptance criteria | Approved — 2026-12-24 ([decision](requirements.md#g2--experience-and-requirements-decision)) |
| G3 — System design and verification plan | Pending |
| G4 — Implementation and qualification | Pending |

**Next step:** Obtain independent review of the owner-accepted [conditional FS-04 documentary/hand-analysis assessment](technical-design.md#fs-04-documentary-and-mathematical-assessment) for the sample Lab path; proceed toward SD-05 feasibility synthesis after review, owner merge authorization and integration. Preserve original FS-03 evidence (including partial/conflicting captures) and outstanding FS-02/03 originating evidence/cleanup metadata. Executable FS-04 remains unauthorized. DR-01 origin constraints and NFR-13 planning ceilings are accepted; final host selection and procurement deferred. No other executable investigation authorized. Follow the accepted sequence FS-01 → DR-01 → FS-02 → FS-03 → conditional FS-04, with separate authorization for each executable spike. Keep F-01 open and architecture/technology selection subject to G3. Evaluate the Phase III sequence and quality-control strategy in the roadmap before technical commitments. See the [delivery roadmap](roadmap.md) for the governance pilot evidence and limitations.

## Development approach

Follow the repository's [working instructions and decision gates](AGENTS.md). Research and design precede implementation; evidence informs decisions throughout the lifecycle. See [delivery roadmap](roadmap.md) for milestones, estimates, GitHub Flow, CI/CD sequencing and the governance pilot.

Earlier work in [Miktos Lab Notebook](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook) is historical research, not the application's codebase. In particular, [XP-002](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook/tree/f9b6b49ba6ecd668d6c4352a3611f8a82811627c/03-fun-lab/personal-website/experience-prototypes/XP-002-geometric-wave-landing) provides reference evidence for geometric rendering, interactions and performance. Prior concepts and implementation decisions will be reassessed; no production stack has been selected.

## Repository scope

This repository is dedicated to the personal portfolio. Independent engineering projects keep their own identities, requirements and lifecycles. Relevant validated outcomes may be presented here as case studies or optional demonstrations.

No application code, dependencies or generated project scaffolding are introduced at this stage.
