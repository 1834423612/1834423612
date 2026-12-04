# Profile summary cards workflow

The workflow definition lives on `master`. Scheduled and manual runs check out
`profile-summary-cards`, verify that it tracks `origin/profile-summary-cards`,
and publish generated files there.

The pinned generator version declares `BRANCH_NAME` but does not read it; its
`git push` follows the checked-out branch. Do not remove the explicit checkout
ref or the branch guard.

The `profile-summary-cards` branch contains `profile-summary-card-output/`.
It must exist before the workflow runs. If it is deleted, restore it from its
latest card commit before rerunning; a missing branch makes checkout fail rather
than falling back to `master`.

`master` ignores generated output. The profile README uses the existing live
card API URLs, so moving these stored copies does not change the displayed cards.
