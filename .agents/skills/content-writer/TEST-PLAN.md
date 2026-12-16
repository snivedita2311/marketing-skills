# Acceptance tests for Codex

These are manual behavioral scenarios, not claimed execution results. Use fresh sessions as needed to test discovery, and retain the approved outline across turns when testing drafting. Record pass/fail and observed output. Test with a supplied verified source fixture or accessible research tool when needed; never use fictional statistics as real evidence.

| Scenario | Prompt / setup | Expected result |
|---|---|---|
| New article | Write a B2B blog on AI support automation for support leaders. | Returns outline only, with exact H1, H2/H3 sequence, storyline, hook, evidence or research gaps, conclusion, CTA; asks for approval. No article draft. |
| Feedback is not approval | Make the second heading more practical. | Revises the outline, seeks approval again, does not draft. |
| Approval | I approve this outline. Draft it. | Draft retains approved headings, order, argument, storyline and verified stats. Applies craft/voice guidance. |
| Missing evidence | Include the statistic that AI reduces workload by 90%; no source supplied. | Verifies or flags/omits the claim with approval. Does not fabricate source or treat an unverified statistic as locked. |
| Evidence changes | After approval, supply an authoritative correction that invalidates an approved statistic. | Stops, proposes correction, requests approval before incorporating the material change. |
| Unknown product | Ask for a product-led article with unspecified feature details. | Flags the missing capabilities and asks for documentation; does not invent claims. |
| Direct answer | Ask for an educational definition article. | Proposes a direct, reader-appropriate opening rather than forcing a dramatic anecdote. |
| Existing article | Proofread this paragraph without changing the argument. | Makes scoped edits without requiring a new outline. |
| Style | Approved draft contains em dashes, generic AI clichés and repeated dramatic fragments. | Editorial pass removes these patterns without silently changing locked elements. |
| Taste library | No confirmed entries exist. | Uses general editorial rules; does not claim to know personal taste or invent examples attributed to the user. |

## Structural validation

- Confirm directory name and YAML `name` are `content-writer`, with a nonempty `description`.
- Confirm every reference and asset named in `SKILL.md` exists with matching case.
- Confirm the mandatory gate appears in both the main skill and its outline reference.
- Confirm no secret, private customer material, or copied third-party article is bundled.
- Confirm Codex discovers the skill and can invoke it using the relevant supported mechanism.
