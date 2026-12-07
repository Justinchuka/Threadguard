<p align="center"><img src="assets/banner.svg" alt="Thread Guard: Short threads. Smart handoffs." width="100%"></p>

<p align="center">
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent_Skill-SKILL.md-FB923C?style=for-the-badge&labelColor=0B1F1D">
  <img alt="Licence" src="https://img.shields.io/badge/Licence-MIT-2DD4BF?style=for-the-badge&labelColor=0B1F1D">
  <img alt="Parts" src="https://img.shields.io/badge/Parts-4-FACC15?style=for-the-badge&labelColor=0B1F1D">
  <img alt="Designed for" src="https://img.shields.io/badge/Designed_for-Claude_app_%C2%B7_web_%C2%B7_Claude_Code-0F766E?style=for-the-badge&labelColor=0B1F1D">
</p>

<p align="center"><b>Short threads. Smart handoffs.</b><br>Type <code>/thread-guard</code> once. It watches your chat's size, writes short clear replies, keeps a running summary, and hands your work to a fresh chat before credit is wasted.</p>

---

## <img src="assets/logo.svg" width="26" align="top" alt=""> What it is

Thread Guard is an agent skill for Claude. You start it at the beginning of a chat, or in the middle of one. From then on it estimates how full the thread is, writes short clear replies, and keeps a summary file. When the thread gets long, it tells you, then writes a detailed handoff brief you paste into a new chat.

## 💸 The problem it solves

Every new message in a chat re-sends the whole conversation. The longer the thread, the more each reply costs against your usage, and the more likely Claude is to lose track of early details. Most people have no idea when to stop. Thread Guard tells you.

## ✅ Why it is useful

- You know when to wrap up, instead of guessing.
- Replies are shorter, so the thread grows slowly.
- The handoff brief means a new chat starts with full context, with no re-explaining.
- It works in the Claude app, on the web, in Projects and in Claude Code.

## 🧩 What it can do

<p align="center"><img src="assets/features.svg" alt="Four parts: size meter, lean replies, live summary, handoff brief" width="100%"></p>

1. **Size meter.** An estimate from message count, long replies, pasted text and attachments. Reminds you at 50%, again at 70%, and at 90% tells you to start thinking about wrapping up. At 100% it says wrap up now.
2. **Short replies by default.** Short sentences, short words, no filler, everything still clear. It never drops meaning, numbers, code or warnings. You steer it with keywords (see below).
3. **Live summary.** One file, `thread-guard-summary.md`, updated at checkpoints (after a decision, after a deliverable, every 5 exchanges).
4. **Handoff brief.** A complete brief with a paste-ready opener at the top, saved as `thread-guard-brief-YYYY-MM-DD.md`.

## ⚙️ How it works

1. **Start.** Type `/thread-guard`. It introduces itself in three lines, checks whether it can create files, and creates the summary. In a fresh chat it asks one question: "What are we working on today?" Mid-chat, it reads the thread so far and builds the summary from it.
2. **Work.** You work as normal. It stays quiet until a threshold.
3. **Check.** Type **thread check** any time for a fresh estimate. This is also the reset if a very long chat makes Claude drift.
4. **Wrap up.** Type **thread wrap up** (or say yes at the 90% warning). It writes the brief and tells you how to continue.
5. **Continue.** Open a new chat (inside your Project or outside it), paste or attach the brief, and send.

## 🎛️ Keywords

Every keyword contains the word "thread", so normal talk never triggers one. Thread Guard shows this card when it starts. Copy it and keep it.

| Keyword | What it does |
|---|---|
| `thread detail` | Next reply only: a full, normal-length answer. Then back to short. |
| `thread expansive` | Next reply only: even fuller, with examples. Then back to short. |
| `thread caveman` | Broken-sentence style, still clear. Stays on until deactivated. |
| `thread lean` | Extra-short answers. Stays on until deactivated. |
| `thread deactivate` | Shows which stay-on modes are active, with a button to switch each off. |
| `thread check` | Fresh estimate of how full the chat is. |
| `thread wrap up` | Writes the handoff brief for a new chat. |
| `thread stop` | Turns Thread Guard off completely. |

Short with clarity is the default. Caveman and lean are never on unless you ask.

## 👤 Who it is for

Anyone who chats with Claude for long stretches and cares about credit and focus: builders, writers, researchers, designers, students. Works for casual users and for Claude Code users.

## ✨ What makes it different

- It combines three protections in one command: a size warning, short writing, and a ready handoff.
- You steer the reply style with a few keywords, and every mode can be switched off.
- It is honest about limits. It says "estimate", never claims exact counts, and never claims the summary file makes the current chat cheaper.
- The brief has a fixed "Where we stopped" section, so you continue at the exact next step.

## 🚀 Installation and use

1. Download this folder (or the ZIP).
2. Install it as a skill in your Claude app or Claude Code. Steps change over time, so follow Claude's current documentation: <https://support.claude.com>.
3. In any chat, type `/thread-guard`.

If your platform has no skill support, paste the body of `SKILL.md` into your custom or Project instructions and attach the files in `references/`. Expect weaker behaviour.

## 🖥️ Supported platforms

- **Designed for:** Claude app and website, Projects, mobile app, Claude Code.
- **Tested on:** none yet. This skill has not been run on any platform. Treat it as unverified until you test it. `evals/test-prompts.md` has a 16-prompt test plan.

## 🗂️ Repository contents

```
thread-guard/
├── SKILL.md                    core instructions and flow
├── README.md                   this page
├── LICENSE                     MIT
├── references/
│   ├── meter.md                how the size estimate works
│   ├── lean-writing.md         short-writing rules and word swaps
│   ├── brief-template.md       summary and handoff brief layouts
│   └── platforms.md            app, web, Projects, Claude Code notes
├── examples/
│   └── sample-run.md           illustrative walk-through
├── evals/
│   └── test-prompts.md         16 test prompts (not yet run)
└── assets/
    ├── logo.svg
    ├── banner.svg
    └── features.svg
```

## 💬 Example prompts

- `/thread-guard`
- "Use thread-guard from now on."
- `thread check`
- "How long is this chat?"
- `thread wrap up`
- `thread detail` (after an answer you did not follow)
- `thread caveman`, then `thread deactivate`
- `thread stop`

## ⚠️ Known limitations

- It does not watch the chat unprompted. You must start it.
- The size is an estimate. Your platform's own usage or context meter is the real authority.
- The running summary does **not** make the current chat cheaper, because the whole thread is re-sent anyway. It makes the handoff instant and lets a new chat reload only the file.
- It cannot save directly into a Project folder. It gives you a file or document to add.
- In a very long chat, Claude can drift from the instructions. Use "thread check" to reset.
- The weights and thresholds are design assumptions, not measured values.

## 🤝 Contributing

Found a case where the estimate is badly off, or a platform behaves differently? Open an issue on the repository and describe the chat length, the attachments and what the skill said. Proposed changes are welcome through pull requests.

## 📄 Licence

MIT. See `LICENSE`.

---

<p align="center"><img src="assets/logo.svg" width="56" alt="Thread Guard logo"><br><sub><b>Thread Guard</b> · Short threads. Smart handoffs.</sub></p>
