# Repository working instructions

## Governing standard

Apply the Miktos Lab [Research and Engineering Standard (FND-002, v1.0)](https://github.com/LegnaPetiteTour/Miktos_Lab_Notebook/blob/7a72d0159ec701f162162bca3124489c129d0e6d/00-foundation/methodology.md). This pinned reference provides the complete methodology; the operational rules below apply locally.

The project owner approves decision gates. Consult README.md for the current phase and next authorized task. Do not assume a proposal, an AI response or a passing test constitutes approval.

## Lifecycle

| Gate | Required outcome before advancing |
| --- | --- |
| G1 — Discovery and concept | Purpose, target audiences, evidence, candidate concept and scope accepted. |
| G2 — Experience and requirements | Narrative, visitor journeys, interaction design, scope, requirements and acceptance criteria accepted. |
| G3 — System design | Architecture, technology trade-offs, necessary models, feasibility and verification plan accepted. |
| G4 — Qualification | Implementation verified against requirements; evidence, risks and limitations reviewed; release or iteration accepted. |

No production implementation, application scaffolding or dependencies before G3 approval. Explicitly authorized feasibility spikes are permitted earlier only with a bounded question, scope, budget, evidence and disposition. Reopen relevant gates when material assumptions change.

## Working rules

- Begin with the question, requirement or decision the work supports. Explore alternatives and distinguish assumptions, hypotheses, proposals, approved decisions and observed results.
- Prefer the simplest coherent solution that satisfies requirements. Justify abstractions, dependencies, architecture and defensive mechanisms. Avoid speculative extensibility and duplicate logic.
- Create diagrams, documents and tests only for useful decisions, behaviour or evidence. Keep one authoritative location per fact. Use version history rather than copying old records.
- Use small, reversible changes. Verify meaningful behaviour and regressions; for visual software use browser, performance and accessibility checks where appropriate. Never claim unobserved results.
- Review code, architecture, tests and documentation at milestones; simplify and reconcile before expanding.
- Preserve historical prototypes as evidence, not automatic implementation baselines.
- Maintain accessible direct navigation, including keyboard and reduced-motion alternatives; immersive experiences must not obstruct access to professional information.
- Keep private or confidential information, secrets, credentials and restricted material out of this public repository.
- Update README.md when phase, gate outcomes or next authorized tasks change. Record significant decisions with evidence and owner approval; do not add process overhead for its own sake.

These rules also apply to AI-assisted work. If scope or authority is unclear, resolve that before proceeding.
