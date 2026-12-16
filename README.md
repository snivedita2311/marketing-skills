# Marketing Skills

Codex skills for B2B SaaS marketing.

## Content Writer and Content Reviewer

- [$content-writer](.agents/skills/content-writer/README.md) plans B2B articles and drafts them after you explicitly approve the current outline.
- [$content-reviewer](.agents/skills/content-reviewer/README.md) reviews an existing draft and returns anchored strategic feedback, exact suggested corrections, and verification gaps.

From a checkout of this repository, open Codex at the repository root. Codex discovers both skills under `.agents/skills/`. To use them across projects, copy each complete skill directory into `~/.agents/skills/`.

Use `$brief-to-belief` to choose an angle, hand the chosen angle to `$content-writer`, and approve the proposed outline before asking it to draft. Use `$content-reviewer` on the draft with the brief and approved outline.

## Brief-to-belief

[Brief-to-belief](brief-to-belief/SKILL.md) turns a rough SEO or thought-leadership brief into a choice about what to write. It checks published research, competitor coverage, live search results, LinkedIn, and Reddit. It ranks up to five questions and recommends one angle, with a working thesis and the next research step to test it.

### Install Brief-to-belief

Clone this repository and run these commands from its root:

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/brief-to-belief"
cp brief-to-belief/SKILL.md "${CODEX_HOME:-$HOME/.codex}/skills/brief-to-belief/SKILL.md"
```

Running the copy command again updates your installed copy.

### Use Brief-to-belief

Invoke `$brief-to-belief` in Codex and include the topic and intended audience. Your company, product, and named competitors are optional. If you leave out the audience, the skill asks before it starts researching.

```text
$brief-to-belief

Topic: When should a growing SaaS company replace spreadsheet-based
customer onboarding with a dedicated tool?
Audience: Heads of Customer Success at B2B SaaS companies with 50–200 employees.
```
