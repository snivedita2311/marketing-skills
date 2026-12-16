# Content Writer

A reusable Agent Skill for B2B SaaS, technology, and AI articles. It supports thought leadership, educational SEO, how-to guides, comparisons, product-led pieces, and edits to existing articles. Its editorial standard is to earn the reader's attention one line at a time through a specific point of view, credible evidence, and a worthwhile payoff.

## Install in Codex

Open a checkout of this repository in Codex and select `$content-writer`. The source lives in `skills/content-writer/`, and Codex discovers it through the link in `.agents/skills/`. To use the skill in another repository, copy the entire source folder into that repository's `.agents/skills/`. To use it across your local projects, copy the folder into `~/.agents/skills/`. Use one installation per scope and avoid duplicate copies visible to the same project. Open a new Codex chat or restart Codex if the skill does not appear.

The skill has no scripts or required connectors. Give it direct source links or access to research tools when the article depends on external evidence.

## Use the skill

1. Invoke it with the audience, reader question, goal, available evidence, and any brand or product documentation.

   > $content-writer Plan a thought leadership article for VPs of Customer Support on measuring AI support automation. Help the reader decide what to measure before rolling it out.

2. Review the proposed title, headings, storyline, evidence, and CTA. Feedback produces a revised outline for approval.
3. Explicitly approve the current outline in the same chat when you're ready to draft.

   > I approve the latest outline. Draft it.

For a new article, the skill stops at the outline until you explicitly approve it. If a factual correction or another material change affects an approved outline, review the proposed revision before drafting resumes. For proofreading an existing article, state the scope and provide the text.

## File structure

| File | What to change there |
| --- | --- |
| [SKILL.md](SKILL.md) | Editorial philosophy, workflow, approval gate, and routing to references |
| [Outline and approval](references/outline-and-approval.md) | Outline requirements and what approval locks |
| [Writing craft](references/writing-craft.md) | Title, opening, main sections, headings, paragraphs, transitions, examples, and conclusion |
| [Voice and tone](references/voice-and-tone.md) | Voice preferences and phrasing to avoid |
| [Writing modes](references/writing-modes.md) | Approach and payoff for each article type |
| [Evidence and positioning](references/evidence-and-positioning.md) | Sourcing, product claims, and search discoverability |
| [Editorial checklist](references/editorial-checklist.md) | Final review and fidelity to the approved outline |
| [Illustrative examples](references/examples.md) | Before-and-after samples that demonstrate the editorial guidance |
| [Writing Taste Library](references/writing-taste-library.md) | Blank entry template for your own examples and annotations |
| [Brand brief](assets/brand-brief-template.md) and [outline](assets/outline-template.md) | Reusable templates |
| [Handoff](HANDOFF.md) and [test plan](TEST-PLAN.md) | Original bundle notes and acceptance scenarios |

## Extend the skill

Edit the reference closest to the change you want. For example, update voice preferences in the voice guide, or add a mode in the writing modes guide. When adding a reference or asset, link it from `SKILL.md` and say when to use it. Keep the approval gate in sync between `SKILL.md` and the outline reference, and rerun the relevant scenarios in the test plan.

To build the Writing Taste Library, copy the entry template for each example you choose. Record the source, which passage you liked or disliked, why, and when the principle applies. Keep entries proposed until you confirm them. The bundled illustrative examples serve as craft examples.

[Agent Skills specification](https://agentskills.io/specification) · [Codex skills documentation](https://learn.chatgpt.com/docs/build-skills)
