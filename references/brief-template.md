# Brief Template

Two layouts live here:
1. **Running summary**: short, updated at checkpoints, saved as `thread-guard-summary.md`.
2. **Handoff brief**: complete, written at wrap-up, saved as `thread-guard-brief-YYYY-MM-DD.md`.

Never invent content. If a section has nothing, write "None yet." Remove secrets and write "[removed]" in their place.

---

## 1. Running summary layout

```
# Thread Guard summary
Updated: [date] · Exchanges so far: ~[n] · Size: ~[x]% (estimate)

Goal: [one line]
Decisions: [short bullets]
Done: [short bullets]
Open: [short bullets]
Next step: [one line]
Key facts: [names, numbers, files, links]
```

Keep it under about 25 lines. Update at checkpoints only: after a decision, after a deliverable, every 5 exchanges.

---

## 2. Handoff brief layout

### Paste-ready opener (always the first block)
```
HANDOFF FROM A PREVIOUS CHAT.
Read this whole brief first. Then continue from the section "Where we stopped".
Do not ask me to repeat anything that is already in here.
If something is unclear or missing, ask me one short question.
```

### Sections, in order

**1. Goal**
What the user is trying to achieve and why. Two to five sentences.

**2. Who and context**
The user's role, audience, project, constraints that shape the work. Only what was actually said.

**3. Decisions made**
Each decision with its reason, as a bullet. Mark which were the user's choice and which were Claude's suggestions the user accepted.

**4. Work done**
What was produced or established: drafts, files, code, plans, findings. Name each item and say its state (draft, final, approved, rejected). Include file names and where they are.

**5. Current state**
Where things stand right now, in a short paragraph.

**6. Where we stopped**
The exact point to continue from: the last thing finished and the very next action. This is the most important section. Be specific.

**7. Open items and next steps**
Numbered list, most important first. Mark blockers.

**8. Open questions**
Things not yet decided or confirmed. Anything uncertain from the thread goes here, not in "Decisions".

**9. Key facts**
Names, numbers, dates, links, terms, definitions, exact wording the user cared about.

**10. Preferences and style**
How the user wants replies: format, tone, length, language, things to avoid. Only what the user stated.

**11. Rejected or parked ideas**
What was ruled out and why, so the new chat does not suggest it again.

**12. Source notes**
Anything in this brief that is an estimate or a gap, and anything removed for privacy.

---

## Quality bar
- A stranger can continue with zero questions.
- "Where we stopped" names the exact next action.
- No claims that were not in the thread.
- Lean mode does **not** apply to the brief's content: be complete, then be clear.

## Delivery lines (for the final message after the brief)
"Your brief is ready. Start a new chat (inside your Project or outside it), paste or attach the brief, and send. It already tells Claude where to continue."
Claude Code add-on: "You can also run /compact, or /clear and reload the file."
