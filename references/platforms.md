# Platforms

Read this at step 2 of the opening flow and before delivering the brief.

**Status:** this skill was designed for the platforms below but **has not been tested on any of them.** Platform features change, so verify against current documentation.

## Claude app and website (chat)
- Start: type `/thread-guard` or say "use thread-guard", provided the skill is installed. If slash invocation does not work for the user, "use the thread-guard skill" is the fallback.
- Files: if file creation is available, create `thread-guard-summary.md` and the brief as files or documents. Offer them for download.
- If file creation is not available: keep the summary in your own notes, show it when asked, and give the brief as one copyable markdown block.
- New chat: the user starts a new chat, pastes or attaches the brief, and sends.

## Projects
- A chat inside a Project can use the skill like any other chat.
- You cannot save a file into the Project's knowledge directly. Hand over the brief for the user to add themselves, or paste into a new chat inside the Project.
- A brief made outside a Project can be pasted into a chat inside one, and the reverse.

## Mobile app
- Same as the chat app. Phone screens are small, so keep warnings to one line and the check format to four lines.

## Claude Code
- You can write files into the working folder: `thread-guard-summary.md` and `thread-guard-brief-YYYY-MM-DD.md`.
- Mention `/compact` (shrinks the history in place) and `/clear` (starts clean, then reload the summary file) as alternatives to a new session. Do not invent other commands.
- If the user has a built-in context indicator, say that indicator is the real authority and yours is an estimate.

## Platforms without skill support
1. Paste the body of SKILL.md into the custom instructions or project instructions.
2. Paste or upload the four reference files and tell the assistant to consult them where SKILL.md says so.
3. Expect weaker behaviour for file creation and for staying active over very long chats.

## Compatibility language
- Say "designed for" and "should work", never "works everywhere".
- List "tested on" only for platforms actually tested. Today that list is empty.
