# Codex handoff

Install this bundle into the intended GitHub repository as a reusable `content-reviewer` Agent Skill.

1. Inspect the existing repository and any companion `content-writer` skill. Confirm the target repository and branch if not already specified.
2. Read all bundle files. Preserve the editorial policy, the user's edits, the ten review lenses, the four-pass review, exact anchors, separate strategic comments/corrections, priority taxonomy and review-only boundary.
3. Install `content-reviewer/` under `.agents/skills/` unless the repository has an explicitly supported alternate location. Do not overwrite the writer skill or other existing files. Keep reference links relative to the skill. Do not add a platform-specific commenting tool or invent dependencies.
4. Use `$skill-creator` or the applicable skill validator if available. Validate frontmatter, file names, references and discovery. Run the behavioral cases in TEST-PLAN.md; report observed outcomes and limitations. Fix structural issues without diluting editorial rules.
5. Integrate README/usage and test documentation in the repo without overwriting unrelated docs. Keep the Editorial Feedback Library empty until actual approved feedback is supplied; reference the shared Writing Taste Library if present without copying conflicting versions.
6. Show the diff and test results. Commit and push only to the intended repository/branch with appropriate authorization, following repository conventions. Report commit hash and URL, or explain any access/push blocker. Do not publish drafts or modify reviewed content.

Suggested commit message: `Add content-reviewer editorial review skill`
