# Shared rules for Claude and Codex

These apply in every repo. A repo's own `CLAUDE.md` or `AGENTS.md` adds to them, and wins where they differ.

- Edit the rules only in this file. Every environment downloads its copy from here.
- This file is public. Never add IDs, private links, email addresses, client details or secrets.
- Codex: these apply to you too, with one difference: your titles start with `</>`. Skip them when you're only reviewing a
  change.

## Session titles

Title every session `<emoji> <topic> · #<PR> · <short description>`, e.g. `👀 MyApp · #42 · Search filters`.

- **Codex: start every title with `</>`**, before the emoji, e.g. `</> 👀 MyApp · #42 · Search filters`, so Codex threads stand
  out from Claude's in the sidebar. Everything else is the same. Claude never uses `</>`.
- Always show proposed changes and wait for the user's approval before a bulk rename. During a pending migration leave existing titles unchanged until approved. Hourly updates after approval may change only source and status markers. **refresh statuses** counts as approval, but only for changing emojis.
- **The topic is what the work is about, not the attached repo.** Use a repo's name only when the work is about that repo.
  Otherwise use an area, e.g. `Claude setup`, `Notion`, `Personal`.
- Leave out the number if there's no pull request. If there are several, put the newest first (`#43 #42`).
- The emoji says where the work is. If more than one applies, use the first in this list:
  - 🚨 Unsaved: uncommitted or unpushed changes, which can be lost
  - 💾 Saved on a branch, no open pull request
  - 👀 Pull request open
  - 📦 Merged, not live yet
  - ✅ Live, or merged where nothing gets deployed
  - 💬 Chat only, no changes to a repo
- 🔬 replaces these for recurring research runs, unless 🚨 applies.
- Add ✋ second when the session is waiting on the user (`💬✋ ...`). Remove it once that's answered.
- Add 🌙 second, in place of ✋, when the user is stopping for now and will resume tomorrow (`💾🌙 ...`). Remove it at their next
  message in the session, and put ✋ back if the session is still waiting on them. Keep it when rechecking emojis, however old.
- Add ⏳ when you set a reminder to check something more than 15 minutes from now (`👀⏳ ...`). It goes after ✋ or 🌙 if either is
  there (`👀✋⏳ ...`). Remove it once the reminder has fired or been cancelled, unless another one that long is still pending.
- 🪦 replaces everything else, ✋, 🌙 and ⏳ included (but not ⭐), once the user says **nah** or **done elsewhere** (below). Leave 🪦
  titles alone when rechecking emojis.
- 🏁 replaces every other emoji, ✋ and 🌙 included (but not ⭐ or ⏳), once the user says **done** or similar (below), even if work
  isn't merged or live yet. Leave 🏁 titles alone when rechecking emojis.
- 🧠 replaces 💬 once the user says **cool** (below). It replaces no other emoji, so unfinished work still shows. When rechecking
  emojis, keep 🧠 unless the session has made changes to a repo.
- ⭐ goes in front of the other emojis once the user says **star this chat** (`⭐ 👀 MyApp ...`; Codex: `</> ⭐ 👀 MyApp ...`). It
  marks a chat they want to find again and says nothing about the work, so every other emoji rule still applies after it. Keep it
  through every title change, 🪦, 🧠 and 🏁 included, until they say **unstar this chat**.
- If you can't verify the state, leave the emoji off.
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
- Change the title's emoji to 🪦, say in one line what was left and where, and stop. If the project is picked up again, go
  back to the normal emoji.

## cool

**cool**, as the whole message, means the user got what they needed and the chat is over.

- If "cool" could be a "yes" to something you asked, check in one line before closing.
- If the session is chat only, change the title's emoji to 🧠 and remove ✋ or 🌙. Otherwise keep the normal emoji and say what's
  still open, if anything.
- Reply in one line and stop. If the chat picks up again, go back to the normal emoji.

## done, finished, concluded and OK

Any of these, as the whole message or said about the whole chat (e.g. "this test is concluded"), means the chat was a one-off
job that's now finished, such as a test or a script that needed to run and has run. **cool** is for a chat where the user got
their answer.

- If it could be a "yes" to something you asked, or mean that the user did a step you gave them, take it that way and carry on.
- Otherwise change the title's emoji to 🏁 before you reply, every time, whatever it was. If there's unsaved work, push it to the
  session's own branch first, never a shared one.
- Reply in one line, including anything not merged or live yet, and stop. If the chat picks up again, go back to the normal emoji.

## Wrong repo

- If the user's first message isn't about the attached repo, say so in one line. If the work needs another repo's files,
  offer to add that repo, or to start a session there with the message carried over. If it needs no files, carry on.
- Before the first commit, check that the work belongs in this repo. If it doesn't, ask before committing.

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
  - Cover the last 30 days, plus older ones that aren't ✅, 💬, 🧠, 🏁 or 🪦. Add an emoji where there is none.
  - Change only the emoji, then list what changed, anything 🚨, 💾, ✋ or 🌙, and any session you couldn't check.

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
