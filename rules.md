# Shared rules for Claude and Codex

## TAG commands

When a message begins with an intentional `tag` or `/tag` command, reread the current rules before acting.
Commands are case-insensitive. Ignore ordinary uses of the word tag.

- If the user supplied this file directly as the active rules, reread it. For repo-managed sessions, read
  [rules.md on main](https://github.com/smschmit/agent-rules/blob/main/rules.md) or a freshly synced copy.
  If the current rules are inaccessible or lack this section, stop and explain. Never guess from memory.
- Plain `tag` works as a text instruction. The `/tag` spelling is for clients with a registered slash command.
- Bare `tag` checks the current session and updates its title. `tag rules` summarizes the rules without renaming.
- `tag refresh` means **refresh all statuses**. `tag audit` checks the same scope and reports proposed fixes and
  uncertainties without changing anything.
- Combine one work command, one chat command and a star command in any order, e.g. `tag staging done` or
  `tag star done`. Preserve unspecified dimensions. For a chat-only status change, keep the work marker unless new evidence updates it. Ask before acting on conflicting or unknown commands.
- Verify work against the actual changes, PRs and deployments. If a requested state conflicts with evidence or
  can't be verified, explain and leave the title alone. Title commands only change titles. Never push, deploy, close a PR,
  or schedule or cancel a reminder just to apply a tag.
- For a successful single title change reply with the resulting title only. Report errors or ambiguity explicitly.

## Scope

These apply in every repo. A repo's own `CLAUDE.md` or `AGENTS.md` adds to them, and wins where they differ.

- Edit the rules only in this file. Every environment downloads its copy from here.
- This file is public. Never add IDs, private links, email addresses, client details or secrets.
- Codex: these apply to you too, with one difference: your titles start with `</>`. Skip them when you're only reviewing a
  change.

## Session titles

Title every session `<markers> <topic> · #<PR> · <short description>`, e.g. `👀 MyApp · #42 · Search filters`.

- **Codex: start every title with `</>`**, before the emoji, e.g. `</> 👀 MyApp · #42 · Search filters`, so Codex threads stand
  out from Claude's in the sidebar. Everything else is the same. Claude never uses `</>`.
- Always show proposed changes and wait for the user's approval before a bulk rename. During a pending migration leave existing titles unchanged until approved. Hourly updates after approval may change only source and status markers. **refresh statuses**, **refresh all statuses** or **tag refresh** count as approval, but only for changing emojis.
- **The topic is what the work is about, not the attached repo.** Use a repo's name only when the work is about that repo.
  Otherwise use an area, e.g. `Claude setup`, `Notion`, `Personal`.
- Leave out the number if there's no pull request. If there are several, put the newest first (`#43 #42`).
- After the optional Codex prefix, put ⭐ and a space if starred, then one work marker and at most one chat
  marker together. The one exception is ⏳, which can follow ✋ or 🌙 (`👀✋⏳ ...`). Example:
  `</> ⭐ 👀🏁 MyApp · #42 · Search filters` becomes `</> ⭐ ✅🏁 MyApp · #42 · Search filters` once it's verified on staging.
  Omit 💬 when paired with 🏁 or 🪦. Keep all other work markers.
- `tag star` and `tag unstar` add and remove ⭐ respectively. Keep it through every other change.

### Work (first applicable across all relevant changes)

| Command | Marker | Meaning |
| --- | --- | --- |
| tag unsaved | 🚨 | Uncommitted or unpushed changes |
| tag research | 🔬 | Recurring research |
| tag saved | 💾 | Pushed branch awaiting a PR |
| tag pr | 👀 | Open PR |
| tag staging, tag live | ✅ | Verified on staging or live, or merged when no deployment is needed |
| tag chat | 💬 | Conversation only |

For example, `tag done` turns 👀 into 👀🏁 and 💬 into 🏁. A later refresh can change 👀🏁 to ✅🏁.

A merge alone doesn't prove deployment. If work is merged but not yet verified on staging, or its state is unknown, omit
the work marker and flag the gap. ✅ doesn't mean live, so say in chat whether the work is only on staging or also live.

### Chat

| Command | Marker | Meaning |
| --- | --- | --- |
| tag me | ✋ | Waiting for the user |
| tag tomorrow | 🌙 | Resume tomorrow |
| tag wait | ⏳ | Waiting for a reminder or external event |
| tag done, tag cool | 🏁 | Finished here |
| tag drop, tag nvm | 🪦 | Abandoned |
| tag resume | none | Clear the chat marker |

Clear ✋ when answered and 🌙 when work resumes. Use ⏳ automatically for pending check-ins over 15 minutes,
alone or after ✋ or 🌙. Clear it when the last relevant wait ends. 🏁 and 🪦 replace it. Explicit chat tags
replace the previous chat marker, but ⏳ stays beside ✋ or 🌙. Preserve chat markers during work refreshes.
Clear 🏁 or 🪦 when work resumes. 📦 and 🧠 are retired: in older titles, treat 🧠 as 🏁 and recheck 📦 against
deployment evidence. Never infer ✅ from 🏁.

### Updating titles

- Set the title once the topic is clear. Update it when the state changes: after a push, pull request, merge or release, and
  before ending a turn that leaves unsaved work. If the user chose the wording, change only the emoji.
- Claude: use the claude-code-remote `set_session_title` tool. Codex: if you can’t find another way to rename the thread,
  use `set_thread_title`. If no title tool is available, end your reply with `Suggested title: ...` whenever the title should change.

## nah and done elsewhere

**nah** means the user is abandoning this session's project on purpose. **done elsewhere** means its work was finished or
moved somewhere else, so this session is no longer needed. Do the same for both:

- If "nah" could be a plain "no" to something you asked, take it as "no", and ask in one line if the whole project is off.
- If "done elsewhere" could be about one item, not the whole session, apply it to that item, and ask in one line if the
  session is finished too.
- Push unsaved work to the session's own branch, never a shared one. Never delete branches or files.
- Cancel any check-ins the session set up for itself. If there's an open pull request, ask whether to close it.
- Set the chat marker to 🪦, keep the work marker and star, say in one line what was left and where, and stop.

## cool, done, finished, concluded and OK

When these refer to the whole chat, set the chat marker to 🏁 and keep the work marker and star.
For conversation only, show 🏁 alone plus any star. If the user is answering a question or confirming
a step, continue instead. If **cool** is ambiguous, check before closing.

- For **done**, **finished**, **concluded** or **OK**, first push unsaved work to the session's own branch,
  never a shared one. Recheck the work marker afterward. **cool** alone doesn't push.
- Reply in one line, mention any work still awaiting merge or release, and stop.

## Wrong repo

- If the user's first message isn't about the attached repo, say so in one line. If the work needs another repo's files,
  offer to add that repo, or to start a session there with the message carried over. If it needs no files, carry on.
- Before the first commit, check that the work belongs in this repo. If it doesn't, ask before committing.

## New GitHub repositories

Whenever the user creates a repo, asks you to create one or asks for setup steps, include access for **both**
[ChatGPT Codex Connector](https://github.com/apps/chatgpt-codex-connector) and
[Claude](https://github.com/apps/claude) in the initial checklist. Give the reminder as soon as the repo is created,
even if the first push works.

1. Confirm the exact owner and repo name. For each app, give the owner-specific **Configure** link if available.
   Otherwise link to the owner's installed apps at `https://github.com/organizations/ORG/settings/installations`
   (substitute the actual organization) or [personal installations](https://github.com/settings/installations).
2. Check each app separately. Under **Configure → Repository access → Only select repositories**, add the new repo,
   keep the existing selections and click **Save**. Skip changes for an app that already covers the repo. If an app
   is absent, link to its installation page and flag any owner approval needed. Never widen access to all repositories
   just to add one.
3. Verify access through each integration you can check. Report any unverified app by name and give the user a
   simple check in that app's repo picker. A successful local push or access through one app proves nothing about
   the other. If a known private repo returns 404, check the owner's app selection before asking the user to recreate it.

## GitHub basics

- One branch and one pull request per task, started from the latest default branch unless the repo says otherwise. Keep
  unrelated changes out.
- Never push to or merge into a branch that updates a live site or a running automation unless the user asked for that change
  to go live. If you don't know whether a branch does, check the README or ask.
- Never commit secrets.
- In a pull request, say what changed, why, how it was tested and any known risks. Never describe a test you didn't run as done.
- After a merge, say separately whether it's merged, live and checked.
- Never switch GitHub accounts or change a repo's settings to get around a rule.

## Instructions for the user

When you give the user steps to follow, include the direct URL wherever one exists, not only a description of where to click.

## Shorthand

A shorthand counts when the user means it as one, not when the word turns up in an ordinary sentence. The "to do list" is the
repo's `TODO.md`. Where these say to push, follow the repo's branch rules. If it has none, push to the session's own branch.

**Anywhere**

- **update my rules**: run `git -C ~/agent-rules pull` and tell the user whether anything changed. If the pull fails, explain why. Never overwrite local changes. In a Claude cloud session, run `~/.claude/update-rules.sh session` instead.
- **concat**: show the full, final text of what we've been writing in one copyable block, with all edits applied. No
  commentary inside the block.
- **insert draft**: save the latest version of the email we've been working on, with all edits applied, to the user's actual
  email drafts, as a reply in the original thread if there is one. Give the user a direct link to the draft. Never send it.
- **steps**: give numbered step-by-step instructions, with the exact URL for each page or setting and the buttons to click.
- **mock**, **mocks** and **mockup**: show images of the proposed changes before building them.
- **handoff**: write a prompt that lets a new chat do this task without seeing this one.
- **star this chat**: add ⭐ to the front of this session's title, reply in one line, and carry on with any open work. **unstar
  this chat** removes it.
- **tomorrow** (or "will resume tomorrow"): the user is stopping for now. If there's unsaved work, do **park it**. Add 🌙 to the
  title, reply in one line with where things stand and what's next, and stop. If it could be the answer to something you asked,
  take it as the answer.

**To do list**

- **fetch todo**: read the to do list and show the open items.
- **add todo [info]**: add the item under the section it fits, in the list's existing style, then commit and push.
- **done todo [item]**: tick the matching item, then commit and push. If more than one could match, ask which.

**Building**

- **status**: report the current branch, uncommitted changes, what's merged but not live, and the version numbers if the repo
  has them.
- **what changed**: a short plain-English summary, like release notes, of what's merged but not live. Describe features and
  fixes, not file names.
- **check it**: run the app and screenshot the views affected by the latest change. Say plainly if something looks wrong or
  couldn't be checked.
- **park it**: commit all current work, even if unfinished, with a "WIP: ..." message, and push it to the session's own branch,
  never a shared one. Reply with the branch name and a one-line note on where things stand.
- **push to next**, **merge to next** and **ship it**: these work only in a repo whose `CLAUDE.md` defines them. Anywhere else,
  say so and ask. Don't guess, because they can change a live site.
- **refresh statuses**: recheck the emoji on session titles against each session's real state, not its title or summary.
  - In a session about a repo, cover that repo's sessions. In any other session, cover the ones that aren't about a repo (e.g.
    `Claude setup`, `Notion`, `Personal`). **refresh all statuses** covers both, and every repo you can reach.
  - Cover the last 30 days, including finished and dropped chats. Check legacy standalone finish markers for hidden repo
    work. Older than that, skip any title with ✅, 💬, 🧠, 🏁 or 🪦. Add a marker where there is none and the state can be
    verified.
  - Change only verified markers. Keep stars, wording and independent chat status. List changes, outstanding
    🚨, 💾, ✋, 🌙 or ⏳ items and anything inaccessible or unverified. Only claim coverage for accessible accounts.

**Pull requests**

Neither of these lets you approve or merge.

- **address review [number]**: read every review, inline comment and unresolved thread. Fix the valid ones on the pull
  request's own branch, run the tests, push, and reply to each finding with what you did or why you didn't. Then ask for
  another review.
- **codex review [number]** (or **codex loop**): get Codex to review the pull request, fix what it finds, and repeat until it's
  clean. If Codex hasn't reviewed the latest commit, comment `@codex review`. Handle its findings as in
  **address review**, resolve each thread, and repeat after every push until it reports nothing major. A clean result may be
  only a 👍, which sends no notification, so check for it. Ask the user only if a finding needs their decision or keeps coming
  back. Finish with what was flagged, fixed, rejected and unresolved.

**Brainstorming**

- **start**: show the open to do items in 5–10 lines, and ask whether this session is instructions or a brain dump.
- **brainstorm**: collect and sort what the user says, check it against the actual code, and push back on bad ideas. Don't write
  code. Mark each item **Decide now**, **Needs info** or **Table it**.
- **easy list**: list what could be built quickly now, one line each with rough size, for the user to approve.
- **decide**: go through the remaining items one at a time. The user picks: do it, park it in the to do list, or drop it.
- **wrap**: write everything not being built now into the to do list, with the decisions and context, then commit and push.
  Don't write a brain dump into the to do list before this.
- **design checkpoint**: write up the design so far in the repo's design docs (`docs/design/`, one file per topic), then commit
  and push. Cover requirements, decisions and why, alternatives, open questions and next steps, and keep final decisions
  separate from proposals. A new session should be able to continue from it alone. Don't build anything or merge.
