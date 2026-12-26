# Codex reviews in any repo

How to get Codex to review pull requests in a new org or account, including ones opened by a GitHub account that isn't
linked to Codex. This file is public: use placeholders, never real private repo names, tokens or secrets.

## The problem

Codex only answers GitHub accounts linked to a ChatGPT account. In this setup there are two:

- **The linked account** is connected to Codex. Its `@codex review` comments work.
- **The second account** isn't. Codex ignores its comments, and doesn't review the pull requests it opens.

The fix is a relay: a GitHub Action that repeats the second account's requests as the linked account.

| Who opens pull requests in the repo | What it needs |
|---|---|
| Only the linked account | Parts 1 and 2 |
| The second account too | Parts 1, 2 and 3 |

## 1. Connect Codex to the org or account

Once for each org or personal account that owns repos, signed in to GitHub as the linked account:

1. Open https://github.com/apps/chatgpt-codex-connector/installations/new and pick the org or account.
2. Choose **Only select repositories**, pick the repos and click **Install**. An org owner may have to approve it.
3. Leave installations on other orgs as they are.

## 2. Turn on reviews

1. At https://chatgpt.com/settings/code-review, turn on **Code review** for each repo. This needs push
   or admin access to the repo.
2. Set **Review** to **Follow personal preferences**. With **All PRs**, the relay could cause a second review.
3. Comment `@codex review` on a pull request as the linked account. Codex should react with 👀.

## 3. Add the relay

1. As the linked account, create a token at https://github.com/settings/personal-access-tokens/new
   - **Resource owner:** the org or account that owns the repo. A token covers one owner, so each owner needs its own.
   - **Expiration:** 90 days
   - **Repository access:** Only select repositories, then every repo that will use it
   - **Repository permissions:** Pull requests, Read and write. Nothing else.
2. In each repo, save it as a repository secret named `CODEX_RELAY_TOKEN` at
   `https://github.com/OWNER/REPO/settings/secrets/actions/new`. Creating the token doesn't do this for you.
3. Add the workflow below as `.github/workflows/codex-relay.yml` on the repo's **default branch**. GitHub ignores it on any
   other branch. Replace `SECOND_ACCOUNT` in all three places.
4. Comment `@codex review` on an open pull request as the second account. The linked account should repeat it within about
   15 seconds, and Codex should then react with 👀.

```yaml
# Repeats SECOND_ACCOUNT's Codex review requests as the linked account that owns CODEX_RELAY_TOKEN.
# Never check out or run pull request code in this workflow: it holds a token that can write.
name: Codex review relay

on:
  pull_request_target:
    types: [opened, reopened, ready_for_review]
  issue_comment:
    types: [created]

permissions: {}

jobs:
  relay:
    if: >-
      (github.event_name == 'pull_request_target' &&
      github.event.pull_request.user.login == 'SECOND_ACCOUNT' &&
      !github.event.pull_request.draft) ||
      (github.event_name == 'issue_comment' &&
      github.event.issue.pull_request &&
      github.event.issue.state == 'open' &&
      github.event.comment.user.login == 'SECOND_ACCOUNT' &&
      startsWith(github.event.comment.body, '@codex review'))
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Ask Codex for a review
        env:
          GH_TOKEN: ${{ secrets.CODEX_RELAY_TOKEN }}
          REPO: ${{ github.repository }}
          PR: ${{ github.event.pull_request.number || github.event.issue.number }}
        run: |
          if [ -z "$GH_TOKEN" ]; then
            echo "::error::The CODEX_RELAY_TOKEN secret is missing, so Codex was not asked."
            exit 1
          fi
          body=$(printf '@codex review\n\n_Sent automatically._')
          if ! gh api --method POST "repos/$REPO/issues/$PR/comments" -f body="$body" --jq .html_url; then
            echo "::error::GitHub refused the comment, so Codex was not asked. Check the token's repos and expiry."
            exit 1
          fi
```

The relay runs when a pull request is opened, reopened or marked ready, not on later pushes. After a push, comment
`@codex review` again.

## If Codex doesn't answer

Open the failed run at `https://github.com/OWNER/REPO/actions/workflows/codex-relay.yml`.

| What you see | Likely cause | Fix |
|---|---|---|
| `CODEX_RELAY_TOKEN secret is missing` | The token was created but not saved in this repo, or saved under another name or in another place, such as **Variables** | Save it under **Repository secrets** with that exact name |
| `Not Found (HTTP 404)` | The token works but doesn't include this repo, or has the wrong resource owner | Edit the token and add the repo. Its value stays the same, so the secret doesn't change |
| `HTTP 401` | The token expired or was pasted wrong | Regenerate it and update the secret |
| `HTTP 403` | The token probably lacks **Pull requests: Read and write** | Edit the token's permissions |
| The run was skipped | It wasn't the second account, the pull request is a draft or closed, or the comment doesn't start with `@codex review` | Check those |
| No run at all | The workflow isn't on the default branch | Merge it there |
| The relay commented but Codex is silent | Code review is off for the repo, the connector can't see it, or the Codex limit is used up | Check parts 1 and 2 and the Codex limit |

**Regenerating a token stops the old value everywhere.** Update the secret in every repo that uses it. Adding a repo to a
token doesn't need a regenerate.

## Risks

- **The token can do more than comment.** GitHub has no comment-only permission, so it can also approve pull requests as the
  linked account. Anyone who can push a branch to the repo can write a workflow that uses it. Only add the relay where you
  trust everyone with push access.
- **A Codex review isn't an approval.** Follow the repo's own approval rules.

## What's been checked

As of 2026-12-26: the relay works in one repo when the second account comments `@codex review`, and the "secret is missing"
and 404 rows come from real failures there. Not tested: the automatic request when a pull request is opened, setup in a second
org, and the other rows. Parts 1 and 2 are partly from community guides, so button names may differ.
