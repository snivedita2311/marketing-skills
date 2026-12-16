# Marketing Skills

Reusable Agent Skills for B2B SaaS marketing.

## Skills

- [Brief-to-Belief](skills/brief-to-belief/SKILL.md) researches reader questions, reviews existing coverage, and recommends an angle you can substantiate.
- [Content Writer](skills/content-writer/README.md) turns a chosen angle into an outline and drafts the article after you explicitly approve the current outline.
- [Content Reviewer](skills/content-reviewer/README.md) reviews a draft and returns anchored strategic feedback, exact suggested corrections, and verification gaps.

## Install in Codex

Open a checkout of this repository in Codex. The links under `.agents/skills/` let Codex discover the skills stored in `skills/`.

To use a skill in another project, copy its complete folder from `skills/` into that project's `.agents/skills/`. To use it across local projects, copy the folder into `~/.agents/skills/`.

## Use the editorial workflow

1. Invoke `$brief-to-belief` with a topic and intended audience. Company, product, and named competitors are optional.
2. Give the chosen angle and sources to `$content-writer`. Review and explicitly approve the current outline, then ask for the draft.
3. Give the draft, brief, and approved outline to `$content-reviewer` for feedback.

```text
$brief-to-belief

Topic: When should a growing SaaS company replace spreadsheet-based
customer onboarding with a dedicated tool?
Audience: Heads of Customer Success at B2B SaaS companies with 50–200 employees.
```

## Repository layout

The source for each skill lives under `skills/<name>/` and starts with a `SKILL.md`. References, templates, and test plans are included where the skill uses them. Edit the files in `skills/` and keep the Codex links pointed at those folders.
