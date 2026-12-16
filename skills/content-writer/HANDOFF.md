# Codex handoff: content-writer

This is a ready-to-install instruction-only Agent Skill, based on the latest edited Content Writer Skill page and the mandatory outline approval addition. The editorial requirements have been split into a compact SKILL.md and supporting references. No external services or scripts are required by the skill; reliable evidence depends on accessible source material or research tools.

## Install in a repository

1. Extract this archive and give Codex access to the extracted folder and the target repository.
2. Copy the entire `content-writer/` directory into `.agents/skills/` at the target repository root (result: `.agents/skills/content-writer/SKILL.md`). If the repository uses another documented skill location, follow the existing convention and verify discovery.
3. Ask Codex to validate the manifest, all relative reference paths and the workflow behavior. Use `$skill-creator` if available for validation or refinement, not to replace the editorial instructions.
4. Run the acceptance scenarios in `TEST-PLAN.md`; document observed results and limitations. Commit the intended changes and push to the requested GitHub repo/branch, subject to authentication and user authorization. Do not commit private brand data, credentials, or third-party excerpts without permission.

## Suggested Codex prompt

Install the attached content-writer skill bundle in my repository. Preserve the editorial instructions and the mandatory two-turn outline approval gate. Place the skill in `.agents/skills/content-writer/` unless the repository has an established supported alternative. Validate the manifest and references, test the scenarios in TEST-PLAN.md, and report any gaps. Do not rewrite the skill to remove or weaken the outline gate. Keep the writing taste library empty except for the entry template; do not invent my preferences. Inspect existing changes before editing, preserve unrelated work, and show me the changes. Commit the skill and push to my intended GitHub repository and branch after verifying the remote and authorization; if not specified, ask me which repo and branch to use. Do not create or publish a new public repository without my explicit direction.

## Usage examples after installation

- `$content-writer Create a thought leadership article about measuring AI support automation. Audience: VP of Customer Support. Start with the outline.`
- `$content-writer Revise the proposed H2s to focus on operational outcomes. Show the updated outline.`
- `$content-writer I approve the latest outline. Draft the article.`
- `$content-writer Proofread this existing article without changing its structure.`

## Maintenance

Update `references/writing-taste-library.md` with confirmed examples and annotations as the library grows. Use the optional brand brief template for company-specific information rather than hard-coding a company into the skill. The examples supplied are illustrative; no private or third-party taste entries are included. No license or public/private repository choice has been assumed.

Reference: https://developers.openai.com/codex/skills/ (Codex skill documentation).
