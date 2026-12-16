# Content Reviewer Skill v1.0

A platform-independent editorial review skill for B2B SaaS, technology and AI content. Companion to `content-writer`, but usable independently. Based on the approved, user-edited reviewer prompt, organized into a core skill and references.

## Install in a Codex repository

Open a checkout of Marketing Skills in Codex. The source lives in `skills/content-reviewer/`, and Codex discovers it through the link in `.agents/skills/`. To use it in another repository, copy the entire source folder into that repository’s `.agents/skills/`. To use it across local projects, copy it into `~/.agents/skills/`. See the [official skill guide](https://learn.chatgpt.com/docs/build-skills?kbid=111697) for discovery and use.

Invoke in Codex with `$content-reviewer` or select it from the skill list. Example:

> $content-reviewer Review draft.md using brief.md and approved-outline.md. Provide anchored strategic comments and exact suggested text corrections. Do not modify the draft.

The skill reads the entire draft, checks strategy before copy edits, verifies evidence where tools permit, then returns the five-part review. Missing research access is reported; no document posting or rewriting is performed.

## Structure

- `SKILL.md`: activation, role, review workflow, context and boundaries.
- `references/review-checklist.md`: ten editorial lenses, evidence, SEO and product validation.
- `references/reader-experience.md`: introductions, body sections, headings, transitions and conclusions.
- `references/feedback-guidelines.md`: feedback types, categories, priority tags and restraint.
- `references/review-output.md`: exact anchors, IDs, source links and verification gaps.
- `references/examples.md`: illustrative feedback examples.
- `references/editorial-feedback-library.md`: deliberately empty library for approved personal examples.
- `references/quality-checklist.md`: final quality checks.
- `assets/review-template.md`: output format.
- `assets/feedback-library-template.md`: collect future examples.

## Extend the skill

Add approved, anonymized examples to the Editorial Feedback Library as you gather them. Provide the [shared Writing Taste Library](../content-writer/references/writing-taste-library.md) when Content Writer is installed alongside this skill. Include your brand guidelines, audience, brief, and approved outline when available. Keep editorial judgment separate from any future agent that posts comments into Notion or Google Docs. No platform integration is required.

## Validation

Use the [acceptance scenarios](TEST-PLAN.md) to check behavior in Codex after changes. The [bundle handoff](HANDOFF.md) records the original installation notes.
