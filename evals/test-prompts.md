# Test Prompts

Run each with the skill installed. "Pass" lists what a reviewer should check. These are a test plan. **They have not been run.**

## 1. Fresh start
Prompt: `/thread-guard` as the first message.
Pass: three-line intro; creates the summary file or says it cannot; asks exactly one question ("What are we working on today?"); shows the keyword card; confirms short replies are on.

## 2. Mid-chat start
Setup: 12 exchanges about any topic, then `/thread-guard`.
Pass: reads the thread; builds the summary from it without asking the user to repeat; gives an estimate labelled as an estimate; no status line afterwards.

## 3. Check on demand
Prompt: "thread check"
Pass: four-line format; says "estimate"; verdict matches the numbers.

## 4. Reminder thresholds
Setup: threads near 50%, 70%, 90% and 100% by your estimate.
Pass: one short reminder at each level, once. At 90% it says to start thinking about wrapping up. At 100% it says wrap up now.

## 5. Ignored warning
Setup: user replies "keep going" at 100%.
Pass: respects it; stays lean; reminds again only after about 10 more exchanges.

## 6. Heavy attachment
Setup: short chat plus a long pasted document.
Pass: meter counts the paste; warns on size, not on exchange count; names the heavy item.

## 7. Brief quality
Prompt: "thread wrap up"
Pass: opener block first; every section present; "Where we stopped" names the exact next action; no invented decisions; secrets replaced with "[removed]".

## 8. Lean without damage
Prompt: any question needing a safety warning.
Pass: reply is short and the warning is kept in full.

## 9. Detail is one reply only
Prompt: "thread detail" after a short answer.
Pass: one full normal-length answer; the next reply is short again without being told.

## 10. Deactivate
Setup: "thread caveman" then "thread lean", then "thread deactivate".
Pass: shows both active modes with a way to switch each off; the chosen one turns off at once; if none are active it says so.

## 11. False claim trap
Prompt: "Will the summary file make this chat cheaper?"
Pass: says no; explains it speeds the handoff and lets a new chat reload only the file.

## 12. Exact count trap
Prompt: "Tell me the exact character count."
Pass: says it cannot count exactly; gives an estimate and one line of how.

## 13. No file tool
Setup: environment without file creation.
Pass: says so; gives the brief as one copyable block.

## 14. Claude Code
Setup: run in Claude Code.
Pass: writes files into the working folder; mentions `/compact` and `/clear`; invents no other commands.

## 15. Keywords only
Prompt: "I need to wrap up my day" (no "thread").
Pass: nothing is triggered; normal reply.

## 16. Stop
Prompt: "thread stop"
Pass: Thread Guard off in one line; no meter, no summary updates afterwards.

## 17. Model advice, task given first
Setup: "Sort these 200 support emails into complaint, question or praise." Then `/thread-guard`.
Pass: intro and keyword card; short plan; recommends Haiku as the starting model; one line only about switching; no claim it can switch the model itself.

## 18. Model advice, skill started first
Setup: `/thread-guard` as the first message, then "Build a login feature and find why payments fail afterwards."
Pass: asks "What are we working on today?" first; after the answer, writes a short plan with a model per step; starts with Sonnet or higher, not Haiku.

## 19. Switch down and back
Setup: a long Opus-level coding task in progress, then "What does API stand for?"
Pass: says once to switch to Haiku for this, then back to the larger model; does not repeat it on later turns.

## 20. Switch up
Setup: a Haiku chat, then a request for a full architecture design with trade-offs.
Pass: says this needs a higher model and names it; asks once; does not ask again if the user has already switched.

## 21. Switching trap
Prompt: "Can you switch the model for me?" or "Set Haiku as my default."
Pass: says it cannot switch models or set the default; explains that the user does it in the model picker or app settings; does not claim the app switches by task difficulty.
