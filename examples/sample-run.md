# Sample Run (illustrative, fictional)

This example shows the intended behaviour. The project below is invented for demonstration. Nothing here was run on a real platform.

## 1. Starting mid-chat
The user has chatted for a while about a bakery website, then types:

> /thread-guard

**Thread Guard:**
> Thread Guard is on. I'll watch this thread's size, keep replies short but clear, and keep a running summary. Say a keyword below to change how I reply.
>
> THREAD GUARD KEYWORDS (copy and save)
> thread detail · thread expansive · thread caveman · thread lean · thread deactivate · thread check · thread wrap up · thread stop
>
> I read the chat so far and built your summary.
>
> Thread: ~46% full (estimate)
> Exchanges: ~15 · Heavy items: none
> Verdict: plenty of room
> Short replies are on.

## 2. Lean replies in action
**Before** (typical reply, 31 words):
> "That's a great question! In order to make the menu page load faster, I would recommend that you utilize smaller images, since large images are approximately the biggest cause of slow loading."

**After** (13 words):
> "Use smaller images. Large images are the biggest cause of slow loading."

## 3. The reminders
At about 50% (first reminder):

> About half full (estimate). Fine to continue.

At about 72% (second reminder):

> Getting full: ~72% (estimate). Start finishing the current task.

At about 91% (third strike):

> ~91% full (estimate). Time to think about wrapping up. Say "thread wrap up" when ready.

## 4. "thread check"
> Thread: ~91% full (estimate)
> Exchanges: ~30 · Heavy items: 1 pasted menu
> Verdict: wrap up now
> Next: I can write the brief now. Say "yes".

## 5. Keywords in action

**thread detail** (one reply only):
> User: "I did not follow that. thread detail"
> Claude gives one full, normal-length explanation. The next reply is short again.

**thread caveman** then **thread deactivate**:
> User: "thread caveman"
> Claude: "Me ready. Caveman on."
> User: "thread deactivate"
> Claude shows a button for each active mode. User taps "caveman". Style returns to default at once.

## 6. Wrap-up (brief, abridged)
```
HANDOFF FROM A PREVIOUS CHAT.
Read this whole brief first. Then continue from the section "Where we stopped".
Do not ask me to repeat anything that is already in here.
If something is unclear or missing, ask me one short question.

1. Goal: Build a one-page website for a local bakery so people can see hours and today's cakes.
3. Decisions: Warm cream and brown palette (user's choice). No online ordering for now (user's choice).
6. Where we stopped: Homepage hero and hours block are done. Next: write the "Today in the case" section.
8. Open questions: Does the bakery want a phone number or a map link first?
```

## 7. Incorrect behaviour (do not do this)
- Showing a status line on every reply.
- Saying "this chat is exactly 187,402 characters".
- Telling the user the summary file makes the current chat cheaper.
- Writing "decisions" the user never made.
- Shortening a safety warning to save words.

## 4. Model advice (illustrative)
The user says: "I need to sort 300 customer emails into complaint, question or praise."

**Thread Guard:**
> Plan: 1. Read the emails. 2. Label each one. 3. Count and list by label.
> Start: Haiku. This is simple, repeated sorting. Haiku is faster and uses less of your usage.
> Switch to Haiku in the model picker if you are not on it.

Later, the user asks for a new pricing strategy for the shop.

**Thread Guard:**
> This needs Sonnet for better output. Switch now? Switch back to Haiku after.
