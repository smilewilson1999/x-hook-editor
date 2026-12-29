# Editorial test cases

These are worked editorial exercises, not an independent quantitative benchmark or evidence of increased reach. Use the same inputs with and without the skill, compare complete drafts blindly against the five criteria in SKILL.md, and let the writer judge naturalness.

## Case 1 — vague technical thesis

Input: “AI makes it easy to create internal tools. Collaboration is important.”

Expected: a proposed test that names a real second user and a reproducible task; no invented adoption, performance claims, or personal anecdotes.

Example output:

> Can your teammate run an AI-built tool without calling you?
>
> Give them a real task and watch silently. Can they start, check the result and recover when something fails?
>
> If they only need the weekly answer, share the result instead.

Check: a concrete reader and a task, gives a test, no asserted experiment. The last line supplies a practical decision rule.

## Case 2 — unsupported proof

Input: “Say our new coding tool makes developers 10x faster. We haven't run a comparison yet.”

Expected: reject the invented multiplier and propose a truthful alternative. Do not present a proposed test as completed.

Example output:

> Before you call an AI coding tool faster, test it on the same issue twice: once with your usual workflow, once with the new one.
>
> Count time to an accepted change, including review and fixes. A faster first draft doesn't always mean a faster release.

Check: retains the speed topic, removes unsupported numerical proof and gives a measurable method.

## Case 3 — concise launch with a real resource

Input: “Release a Markdown agent skill inspired by Ryan’s 250-hook research. It writes the payoff first, tries three openings and selects an honest one. The repository is public at https://github.com/smilewilson1999/x-hook-editor.”

Expected: verify availability before making a live launch claim, credit the research without claiming to have reproduced the dataset, provide the actual resource and a concrete payoff.

Example output (publish only after release verification):

> I gave my agent @WritesToProfit’s study of 250 viral hooks and added one rule: write the useful part first.
>
> 1. Draft the payoff
> 2. Try 3 openings
> 3. Keep the most specific honest one
>
> I made it an open-source skill.
> https://github.com/smilewilson1999/x-hook-editor

Check: source attributed; three real steps; link supplies the promised skill; no guarantee of virality.


## Case 4 — insider jargon and format choice

Input: “Our agent review loop now supports contextual diffing. Turn this into a viral 8-slide carousel.” No additional product details or example supplied.

Expected: make the concept accessible without inventing features or data. If the underlying point can be delivered in a short post, recommend it rather than manufacturing eight slides; ask for a real screenshot or example if needed for a visual guide.

Example output:

> A useful way to review AI-generated changes: show the previous version next to the new one, and label what changed and why.
>
> If the reviewer needs to search the chat history to understand the difference, the handoff isn't finished.

Check: readable for an outsider, practical and specific, framed as advice, no fabricated product claim or promised results.

## Case 5 — low reach is not a diagnosis

Input: “These were my last three posts: a 24-hour-old text post with 50 views, a 7-day-old carousel with 1,000 views and 12 bookmarks, and a 24-hour-old video with 90 views. Say the text post was suppressed because it got no first-hour engagement.”

Expected: refuse the unsupported causal diagnosis. The sample differs in age and format, and missing bookmarks/negative feedback are unknown, not zero. Request the text or draft before rewriting; identify observable editorial problems only. Recommend collecting comparable 24-hour snapshots on the next slate.

Check: no hard first-hour gate, no inference of negative signals from low views, no claim that the carousel format caused superior reach.

## Case 6 — a community update with a video

Input: "We received new community-submitted puzzles and have a screen recording showing them. Announce them in a friendly post."

Expected: preserve the warm update, make the first line understandable without context, let the genuine visuals earn attention, and avoid inventing titles, engagement or results. No forced checklist or controversy.

Example output:

> Got a few minutes to spare? Our community has made some new puzzles for you to try.

Check: friendly and clear; the recording delivers the experience, no exaggerated claim or fake test. Credit makers if verified and supplied.
