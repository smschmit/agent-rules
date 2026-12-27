# Two engineering workflows

Proposal only. Existing approval and release rules remain in effect.

The goal is to let the owner choose how much oversight each app needs with one instruction. Both modes use the same review process. They differ at the merge into the development branch.

| Decision | YOLO | Controlled (default) |
| --- | --- | --- |
| When to use it | Low-risk apps and experiments | Apps where mistakes could affect customers, sensitive data or business operations |
| After a clean review and passing checks | The authorized agent merges the PR into the development branch and verifies staging where available. | The agent requests formal approval from an independent human reviewer and leaves the merge to an authorized person. |
| Production release | Explicit human authorization and existing release checks | Same |

## Shared review process

Work on a feature branch and open a PR against the development branch. Follow the [Codex review process](codex-review.md). Watch for findings, fix valid issues, add regression tests where appropriate, run tests and request a fresh review after changes.

Before merging, verify that Codex cleared the latest commit, required checks passed, review threads are resolved and the work is complete. Stop for conflicts, outstanding decisions or missing evidence. Silence and timeouts never count as approval.

## Rollout

1. Keep the shared process in this repository. Give each app one mode setting that both Claude and Codex read. Only the owner can authorize a switch. Missing, invalid or conflicting settings mean Controlled.
2. Start with written instructions. Reconcile each pilot app’s account permissions and approval rules before enabling YOLO. Keep the existing review relay. Never bypass GitHub protections.
3. Pilot with a low-risk app. Verify that a clean PR reaches staging in YOLO, that Controlled waits for a human, and that neither mode releases to production unattended.

Before rollout, decide where the setting lives, whether sensitive changes always need human review and when a stalled review should alert the owner. Consider reusable GitHub Actions and rulesets later for technical enforcement.
