# Marketing Skills

Codex skills for B2B SaaS marketing.

## Brief-to-belief

[Brief-to-belief](brief-to-belief/SKILL.md) turns a rough SEO or thought-leadership brief into a choice about what to write. It checks published research, competitor coverage, live search results, LinkedIn, and Reddit. It ranks up to five questions and recommends one angle, with a working thesis and the next research step to test it.

## Install

Clone this repository and run these commands from its root:

```sh
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills/brief-to-belief"
cp brief-to-belief/SKILL.md "${CODEX_HOME:-$HOME/.codex}/skills/brief-to-belief/SKILL.md"
```

Running the copy command again updates your installed copy.

## Use

Invoke `$brief-to-belief` in Codex and include the topic and intended audience. Your company, product, and named competitors are optional. If you leave out the audience, the skill asks before it starts researching.

```text
$brief-to-belief

Topic: When should a growing SaaS company replace spreadsheet-based
customer onboarding with a dedicated tool?
Audience: Heads of Customer Success at B2B SaaS companies with 50–200 employees.
```
