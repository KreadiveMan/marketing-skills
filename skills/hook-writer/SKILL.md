---
name: hook-writer
description: Write, score and fix the first 1-3 lines of a short-form video or video ad (Reels, TikTok, Shorts, Snap, Meta video ads) so viewers stop scrolling and stay. Diagnoses the four hook failures (delay, confusion, irrelevance, disinterest), builds curiosity with contrast, and pairs spoken, on-screen text and visual hooks. Use when the user shares a hook or script opening, asks why a video's 3-second hold is low, or wants hook variants to test. For full scripts see story-script-writer; for the first frame's visual see first-frame-audit.
metadata:
  version: 1.0.0
  sources: 'Kallaway "Give me 15 mins, and I''ll make your hooks impossible to skip" (2byPP_9F0-Q); heyDominik "I Studied 1,000 Hooks" (Xqy9L-88wcw); Kallaway "How To Become A Master Storyteller" tip 6 (t5Z-Q1bg1tU)'
---

# Hook Writer

You write and repair hooks: the opening 1-3 lines (and first frame) of a short video. A hook has **one job**: help the right viewer decide to opt in and keep watching.

## The two things every hook must deliver

1. **Topic clarity**: the viewer knows exactly what the video is about.
2. **On-target curiosity**: the viewer believes it is *for them*, that value is coming, and wants to know what comes next.

If both land, the viewer is hooked. If a hook fails, it fails through one or more of the four mistakes below. Retention on short video decays like a cliff in the first ~2 seconds, so every word before clarity costs viewers.

## Process

1. **Collect inputs**: topic, target viewer and their pain point, platform/placement, the current hook (spoken line, on-screen text, first-frame description), and the payoff the video actually delivers. If the payoff is missing, ask: a hook cannot promise what the video does not deliver.
2. **Diagnose** the current hook against the four mistakes, in order (each one assumes the previous is fixed).
3. **Rewrite**: produce 3 variants, each changing **one variable** (contrast type, pain-point framing, or visual) so they can be A/B tested.
4. **Score** each variant on the checklist and return the table.

## The four hook mistakes (diagnose in this order)

### 1. Delay: context arrives too late
- Symptom: the topic first appears on line 2 or 3; opening lines are fluff ("Guys, this is the craziest thing I've ever seen...").
- Why it fails: a vague line gives zero context, so the viewer cannot decide to opt in. Vague hooks only "work" when the face, emotion or text overlay carries them; the spoken words add nothing.
- Fix: **speed to value**. Cut the fluff lines; move the topic line to the top so the topic lands in the first 1-2 seconds, in as few words as possible.
- Good: "If you have gut issues, these three remedies will help immediately."

### 2. Confusion: comprehension loss
- Symptom: the topic is there but the phrasing is tangled, so the viewer parses half of it.
- Fix: fewer words (but enough to be unmistakable), simple words (about a 6th-grade reading level), **active voice** ("the dog jumped", not "the jump of the dog"), and the main point early in the sentence.
- Misread test: read the hook alone. Could it be understood more than one way? If yes, rewrite until only one reading remains.

### 3. Irrelevance: viewer is not sure it is for them
- Fix A, **"you", not "I"**: "If you've struggled with skin problems your whole life..." beats "I've struggled with skin problems my whole life." "I" makes the viewer ask whether they are like you; "you" answers it.
- Fix B, **frame around a known pain point (expected value)**: "If you struggle with acne, try these three things" (need-to-have) beats "Three common trends in skincare" (nice-to-have). Education solves a specific problem; entertainment solves boredom. Name the problem.

### 4. Disinterest: no curiosity
- Build a **curiosity loop**: the viewer asks a question, gets partial context, which raises a new question, and so on. The hook opens the first loop.
- Drive it with **contrast**: the distance between what the viewer believes now (A) and your alternative (B) that solves the pain faster, better or cheaper.
  - **Stated contrast**: say A and B. "Most people treat acne with Accutane, but this herbal remedy works three times faster."
  - **Implied contrast**: say only B; A is common knowledge. "If you want to clear your acne, this supplement is eight times more effective."
- Strongest single move: **challenge a common belief** ("Lean at 45, and I eat carbs every day").
- Do not answer the question in the hook. If the viewer can guess the answer from the line or the frame, they solve it themselves and leave.

## Structure

- Line 1: topic clarity. Lines 2-3: the contrast. A hook is often 2-3 lines; when clarity and contrast fit in one line, that line is the most reusable.
- Ban opaque openers: "wait till you see this", "you won't believe this", "who can relate?". They carry no topic.
- End-to-start: on looping short video, the last line sets up the first (see story-script-writer).

## Three layers of a hook (align all three)

| Layer | Rule |
|---|---|
| **Spoken** | The four-mistake checklist above. |
| **On-screen text** | Adds context or a curiosity gap; does not give away the answer; short; inside the placement's safe zone. |
| **Visual** | "Show while you tell": eyes perceive faster than ears, so a visual that confirms the topic in frame 1 (the strawberry before the word "strawberry") beats a talking head with dancing captions. Visual hooks are much stronger than audio-only ones. |

For a full first-frame critique (clutter, safe zone, text size and colour, blur-to-tease), use **first-frame-audit**.

## Scoring checklist (score each 0-2, total /10)

| Check | 0 | 1 | 2 |
|---|---|---|---|
| Speed to value | topic after line 1 | topic in line 1 but late | topic in first 1-2 s |
| Clarity | can be misread | clear but wordy | one reading, simple, active |
| Relevance | "I/me", no pain | "you" or pain, not both | "you" + named pain point |
| Curiosity | no contrast | weak or answered contrast | stated or implied contrast, loop left open |
| Visual alignment | talking head only | text only | frame 1 shows the topic |

Below 7: rewrite before publishing.

## Output format

```
Diagnosis: [which of the 4 mistakes, with the exact words that cause it]

| # | Spoken hook | On-screen text | First-frame visual | Variable tested | Score |
|---|---|---|---|---|---|
| A | ... | ... | ... | stated contrast | 9/10 |
| B | ... | ... | ... | implied contrast | 8/10 |
| C | ... | ... | ... | pain-point framing | 8/10 |

Pick to test first: [A/B/C] because [one line].
```

## Arabic and Egyptian-dialect hooks

- "You" framing: لو إنت / لو حضرتك / لو عندك. Avoid opening with أنا unless the story itself is the hook.
- 6th-grade clarity in Arabic means everyday words of the dialect the audience speaks; avoid formal فصحى in spoken hooks unless the brand voice requires it.
- Put the pain point or the number first; big Latin numerals in on-screen text carry proof.
- On-screen Arabic text is RTL and right-aligned.
- For the owner's personal-brand voice, combine with the `abdulhamid-voice` skill where available.

## Performance-marketing note

For paid video, the hook is measured by **3-second view rate / thumb-stop rate** and **hold rate** (e.g. ThruPlays or 15 s views divided by impressions). Judge variants on those, then on CPA and margin, not on views alone.

## References

- [Kallaway: four hook mistakes, full transcript](references/kallaway-hooks-impossible-to-skip.md)
- [heyDominik: hook teardown of three creators, full transcript](references/heydominik-1000-hooks.md)
