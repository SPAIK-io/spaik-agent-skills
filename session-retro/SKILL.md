---
name: session-retro
description: Critical retrospective on a presentation, session, or workshop you gave — walks through the transcript or notes chronologically, judges each part on what worked and where interaction stalled, and writes the lessons back into the materials you maintain for that session type. Trigger on "retro on today's session", "what can we learn from that workshop", "how did the slides land", "presentation retro", or after any delivered presentation, kickoff, training, or client workshop.
---

# Session Retro

Close the learning loop after a session you delivered: from transcript to concrete improvements to lessons that land in your materials. This is about **your own delivery quality** — how the session performed, not what you learned about the audience.

## Step 1 — Get the source material

Ask the user for a transcript or detailed notes of the session. Accept either pasted text or a file path. If multiple sessions could be meant, ask which one — do not guess.

Also ask for (or locate) the deliverable that was used: the deck, agenda, exercise, or script. The retro compares what was planned against what actually happened, so you need both.

If there is no transcript and only thin notes, say so and scale the retro down to what the evidence supports. Do not invent audience reactions.

## Step 2 — Judge critically (be hard, no politeness retro)

Walk through the transcript chronologically, side by side with the deliverable:

- **Interaction moments**: where did real conversation start, where did it go quiet? Which slide, question, or exercise triggered the audience?
- **Drop-off points**: where did the audience get defensive, get bored, or drift onto something other than the intended topic?
- **Time allocation**: too long on X, too short on Y (e.g. "spent twenty minutes on background that nobody questioned").
- **Promised vs. delivered**: were commitments made on the spot that need to be captured and followed up?
- **Per slide** (when a deck was used): did this slide do the job it exists for? A slide that got no reaction and drove no decision failed, even if it looked good.

Default posture: be critical, look broadly. A retro that only produces compliments is a failed retro. Every verdict needs evidence from the transcript — a quote, an exchange, or a conspicuous silence.

## Step 3 — Propose improvements

Concrete and kept separate:

1. **For the next time with this audience** — follow-ups, corrections, things promised, misunderstandings to repair.
2. **For the format itself** — deck structure, exercise design, timing, ordering. These are the reusable lessons.

## Step 4 — Write lessons back into your materials

Ask what material the user maintains for this session type: a checklist, a template deck, a runbook, a prompt, a skill file. Append the format lessons (from category 2 above) to a `LEARNINGS` section of that file — create the section at the end of the file if it does not exist yet. One line per lesson, dated, specific enough that the next run actually changes behavior:

```
## LEARNINGS
- 2026-07-07: Demo before theory — the group only engaged after seeing it live. Cut intro slides 2-4 to one.
- 2026-07-07: The "current process" question ran 25 min; timebox to 10 and park details for follow-up.
```

Present the batch of lessons to the user for approval before writing — one approval for the whole batch is enough. If no maintained material exists, deliver the lessons as a list the user can store wherever they keep such notes.

## Step 5 — Wrap up

- Commitments found in step 2 → list them explicitly as follow-up actions with owners, and offer to draft the follow-up message.
- Facts learned about the audience or client themselves (their situation, priorities, objections) are out of scope here — point the user to their own client-notes process for those.

## Output format

```
RETRO — [session, date]
Worked:          [2-4 points with transcript evidence]
Stalled:         [2-4 points with transcript evidence]
Follow-up:       [actions for this audience, with owners]
Format lessons:  [→ which material, which lesson]
```
