# Research and Analysis — Portfolio Website

**Phase:** I — Discovery and concept development  
**Activity:** 02 — Research and Analysis  
**Status:** In progress  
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

## Remaining investigations

- RA-03 — Engineering evidence analysis.
- RA-04 — Interactive experience research.
- RA-05 — Feasibility and constraints, including optional Microsoft 365 professional workspace and possible independent Microsoft Graph integration research. No portfolio dependency, subscription or integration approved by this record.
- RA-06 — Research synthesis and concept/scope evaluation before G1.
