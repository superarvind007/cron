# Public scheduler for the Broomfield newsletter app

This repository contains two GitHub Actions schedules that dispatch events to
the private `superarvind007/dbp` repository. The workflows contain no school,
subscriber, SMTP, or admin credentials.

- `dispatch-confirmations.yml` triggers confirmation processing every five
  minutes.
- `dispatch-newsletter.yml` triggers the latest newsletter check daily at
  08:15 UTC.

## Setup

1. In GitHub, create a fine-grained personal access token limited to the
   `superarvind007/dbp` repository. Grant **Contents: read and write** so it can
   create repository dispatch events.
2. In this repository, add that token under **Settings → Secrets and variables
   → Actions** with the name `DBP_DISPATCH_TOKEN`.
3. Keep the token secret; never add it to a workflow file or commit.
4. Ensure Actions are enabled in both repositories. The private workflows must
   be present on `dbp`'s default branch.
5. Run each workflow manually once from the Actions tab to verify dispatch.

The private workflows continue to support manual runs. The public scheduler
does not send email itself; it only triggers the existing private workflows,
which retain their current secrets and delivery logic.
