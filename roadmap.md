# Portfolio Website — Delivery Roadmap

**Owner:** Angel  
**Baseline:** 2026-12-24 — delivery decisions endorsed; estimates provisional.  
**Governing standard:** [AGENTS.md](AGENTS.md), pinned FND-002.  
**Current phase, gate status and next task:** [README.md](README.md) (authoritative).

## Milestones and estimates

Estimates are active project hours, not deadlines; re-estimate after G2/G3, when feasibility evidence changes, and at milestone reviews. At G2 approval, the original remaining M3–M8 estimates total 52–82 active hours (about 7–14 working weeks at 6–8 hours/week, including conditional capabilities). Re-estimate after the design and feasibility work; excludes completed Phases I/II and may expand through research, content preparation, visual refinement or competing obligations. No deadline or spending commitment.

| Milestone | Outcome / completion evidence | Prerequisite | Initial remaining effort |
| --- | --- | --- | --- |
| M1 Discovery | Accepted vision, research, concept and scope; G1 | — | Complete |
| M2 Experience and requirements | Prioritized functional/non-functional requirements and acceptance criteria; G2 | G1 | Complete |
| M3 Architecture and engineering readiness | Technology alternatives, justified models, feasibility, verification and delivery plan; G3 | G2 | 8–12 h |
| M4 Development foundation | Reproducible workspace, clean build/smoke check, initial CI verified, safeguards and recovery plan | G3 | 4–6 h |
| M5 Essential portfolio | Home, Work, About, Contact and accessible direct navigation; meaningful case evidence | M4 | 8–12 h |
| M6 Immersion (conditional) | Bounded landing behaviour and fallback verified | M5; feasibility | 16–24 h |
| M7 Lab (conditional) | Meaningful local inputs, one controlled capacity comparison and provenance validated | M5; feasibility; meaningful M6 input or sample | 8–16 h |
| M8 Qualification and release | Verification evidence, audit, limitations, recovery and G4 owner decision before production | M5; included M6/M7 scope | 8–12 h |

Deliver essential portfolio independently from optional immersion and Lab. Defer conditional functionality rather than publish empty or unqualified features. Track meaningful milestones/issues in GitHub when useful; do not duplicate status or create one issue per trivial change. Each issue identifies objective, traced decision/requirement, scope, dependencies, acceptance evidence and estimate.

## Delivery decisions and readiness

| ID | Accepted direction |
| --- | --- |
| DP-01 | Milestones and revisable estimates, as above. |
| DP-02 | GitHub Flow: stable main, short-lived feature/fix/refactor/docs/spike branches and pull requests for substantive changes. No permanent develop branch. Bootstrap documentation precedes protections. |
| DP-03 | GitHub Issues/Milestones for meaningful work; keep roadmap authoritative for delivery sequence. |
| DP-04 | Design CI/CD before implementation; configure after G3 with the chosen stack. |
| DP-05 | Reproducible VS Code workspace: runtime version, dependency lockfile where applicable, shared commands, useful settings, formatting/static analysis, debugging and no checked-in secrets. |
| DP-06 | Automated meaningful checks and explicit release authorization; no automatic production deployment initially. |
| DP-07 | Milestone audit of architecture, code, tests, docs, performance, security and scope. |
| DP-08 | Minimal authoritative documentation; roadmap owns estimates, README status, concept/requirements/technical design their respective decisions. |

Before first feature implementation: G2 and G3 approved, M4 complete, initial clean build and smoke verification reproducible, CI checked, branch protection/required checks evaluated, and deployment/recovery approach agreed. Design the pipeline in technical-design.md; verify actual workflow after stack selection. Proposed sequence: local review → short-lived branch → PR → clean install, appropriate static checks, behaviour tests and production build → review and merge → qualified artifact/preview if warranted → explicit release authorization → production and rollback/verification. Configure safeguards suitable for a solo maintainer; never invent a reviewer or set a required second approval without an eligible reviewer. Separate CI evidence from human visual/accessibility validation.

## Governance pilot

EGA-001 is a repository-scoped pilot, not a new laboratory-wide standard. See [AGENTS.md](AGENTS.md) for invocation and authority, [agent definition](.codex/agents/engineering_governance.toml), and [audit skill](.agents/skills/engineering-governance-audit/SKILL.md). Owner reported successful local VS Code Codex discovery and independent preflight on 2026-12-24 at revision `7e5a057`: clean main, ED-06 ready, no writes or tests performed. The local review reported HTTP 403 retrieving the pinned FND-002 reference and no technically enforced read-only mode; it used the local operational rules. These are owner-reported observations, not independently inspected local logs. The pinned reference was independently retrievable via the GitHub connector on 2026-12-24; the local access gap remains unresolved. A subsequent owner-reported local PR #1 change review at revision `49a0342` retrieved the pinned methodology successfully and identified four material concerns and one improvement (requirements completeness, acceptance criteria and conditional lifecycle coupling); no gate violation or write was reported. Owner subsequently reported independent PR #2 review at `87ca154` (four material findings and one improvement) and re-review at `0d14e38` (all five resolved; no remaining material findings or blockers; three refinements assigned to ED-08). The pinned methodology was retrieved in these reviews and no writes were reported. Owner reported the PR #3 milestone review at `ed64d09`: zero blockers, one material owner interpretation M-01 and two improvements I-01/I-02; the owner resolved these at G2. Repeated useful change reviews are now owner-reported; local read-only enforcement and scheduled review execution remain unverified before promotion across projects. Weekly Miktos Engineering Health Review automation activated 2026-12-24: Fridays at 17:00 America/Toronto, first scheduled run 2026-12-25, read-only review of this repository via ChatGPT with concise findings in the existing conversation. No first run has been observed yet. Further scheduled or event-triggered audits require justified scope and authorization; no automatic repository writes. Application CI/CD remains pending G3.

## Phase III design sequence and proposed quality controls

The owner authorized Phase III at G2 and requested stronger ongoing controls for code quality, architecture/requirement alignment, documentation, scope drift, gate discipline and effective verification. SD-01 is the next authorized activity; the following sequence is a planning proposal to refine before technical commitments.

| Activity | Outcome |
| --- | --- |
| SD-01 | System context, boundaries and architecture drivers |
| SD-02 | Architectural/technology alternatives and trade-offs |
| SD-03 | Necessary domain, behavioral and data models |
| SD-04 | Responsibilities, interfaces and lifecycle |
| SD-05 | Bounded feasibility questions, performance and resource evidence (spikes individually authorized) |
| SD-06 | Security, privacy, accessibility and failure behavior |
| SD-07 | Verification, code quality, governance controls, CI/CD and reproducible workspace |
| SD-08 | Technical design consolidation and G3 independent review |

### Proposed engineering quality controls (design in SD-07, configure after G3/M4)

Retain EGA-001 for scope, gates, evidence and milestone audits. The existing weekly automation remains the scheduled health review; no redundant weekly report. Evaluate one additional independent technical-quality reviewer only when implementation exists and a distinct responsibility is demonstrated: architecture boundary violations, avoidable duplication/complexity, test gaps and weak assertions, dependency/maintainability risks, and documentation drift. Use a separate reviewer from the change author and evidence-based findings with exact locations; no autonomous merges, scope changes or gate approvals. Introduce specialized performance/accessibility/security review only for justified risk and actual evidence.

| Trigger | Proposed control |
| --- | --- |
| Significant session / new milestone | Governance preflight: authorized scope, prerequisites, open decisions, next task. |
| Substantive PR | Deterministic CI: clean reproducible install/build, appropriate formatting/static analysis, meaningful tests, changed-code coverage signals, dependency/security and link/secret checks where applicable. Independent review: stated requirement, design boundaries, scope creep, changed documentation, risks and evidence. |
| Milestone / G4 | Evidence of all applicable approved requirements, negative/boundary/failure paths, critical visitor journeys, accessible alternatives, performance/resource budgets, Lab correctness/privacy where included; review obsolete tests/docs and recovery. |
| Weekly | Existing read-only health review checks status drift, unresolved findings and changes in risk; report only material changes and next action. |

Coverage means every included requirement and material risk has suitable verification evidence, not a fixed test count or 100% line coverage target. Select unit tests for independent logic/invariants, integration tests for meaningful boundaries, browser journeys for essential outcomes, manual/device checks for visual and accessibility evidence. Track uncovered or unverified requirements; use coverage reports to investigate gaps, not as a proxy for correctness. Baseline quality metrics and blocking thresholds only after stack/architecture evaluation and representative evidence; no arbitrary complexity/coverage thresholds. Automate stable objective checks; agent opinions warrant human disposition, not automatic failure or approval. Keep one evidence source (CI/PR findings, technical design and README as appropriate), avoid duplicating reports or creating agents without incremental value. No new agent or automation configured by this planning record.

## References

- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [VS Code source control](https://code.visualstudio.com/docs/sourcecontrol/overview/)
- [Codex custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Codex skills](https://learn.chatgpt.com/docs/build-skills)
