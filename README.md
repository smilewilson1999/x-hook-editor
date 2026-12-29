# X Hook Editor

![X Hook Editor — Worth sending. Write the useful part first. A silver paper plane on a black background.](assets/banner-paper-plane.jpg)

**Write the useful part first.** An open-source agent skill that helps you turn a real idea into a specific, honest X post someone might save or share. It does not post for you.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add smilewilson1999/x-hook-editor
```

Or place the repo's `SKILL.md` in an `x-hook-editor` folder in your agent's skills directory. You can also give [SKILL.md](SKILL.md) directly to your AI. No runtime dependencies or X credentials are required by the skill.

## Try it

> Use x-hook-editor to revise my draft. Show three distinct opening lines, choose the strongest honest one, and deliver one final post. Preserve my voice and factual claims.

The skill writes the payoff, tries three opening mechanisms, checks comprehension and usefulness for readers who don't know you, then evaluates relevance, specificity, integrity, payoff and voice. It selects an appropriate format and checks whether a reader has a real reason to save or share the result. It rejects unsupported proof and unfulfilled promises. Subjective editorial scores are not a virality predictor.

### A worked example

**Input:** “AI makes it easy to create internal tools. Collaboration is important.”

**Three possible openings:**
- “The second-user test for an AI-built app:”
- “A dashboard only its creator knows how to refresh isn't a team tool.”
- “Can your teammate run the workflow without calling you?”

**Edited post:**
> Can your teammate run an AI-built tool without calling you?
>
> Give them a real task and watch silently. Can they start, check the result and recover when something fails?
>
> If they only need the weekly answer, share the result instead.

This is a proposed test, not a claim somebody already performed it. See [editorial test cases](EVAL.md) for additional examples and guardrails.

## Audit recent posts

> Use x-hook-editor to audit my last ten original posts. Compare similar formats and ages where possible, identify up to three drafts with fixable editorial weaknesses, and revise them. Mark missing analytics as unknown; don't diagnose reach from view counts alone.

## Evaluate it yourself

For posts you choose to publish, compare reach, bookmarks and saves per 1,000 views when available, matched by age and similar format. Track the opening family and payoff. Results can vary by topic, distribution and audience; one post doesn't establish that the skill caused a change.

## Credit

Inspired by [Ryan (@WritesToProfit)'s December 26, 2026 study](https://x.com/writestoprofit/status/2136871914521944146). He reports examining 250 high-performing posts from accounts with fewer than 10,000 followers. We use the broad patterns as inspiration and add an independent editorial workflow; the original sample contains only winners, not a controlled comparison.

Also informed by [Vlad Svitanko's field guide](https://x.com/vladsvitanko/status/2137172933818876190) and the [published X ranking code](https://github.com/xai-org/x-algorithm). We adapt reader-centered principles rather than treat fixed engagement thresholds or algorithm claims as established rules.

[MIT License](LICENSE).
