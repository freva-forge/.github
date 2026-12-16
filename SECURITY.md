# Security

Tools from freva-forge run on HPC systems as the users who start them,
with their data and their permissions. We take security problems in
them seriously, and are grateful for every report. 🔒

## Reporting a problem

**Please don't open a public issue.** Report it privately instead:

1. Open the repository of the affected tool (or
   [`.github`](https://github.com/freva-forge/.github) if you're not sure).
2. Go to the *Security* tab and choose **Report a vulnerability**.

Only the tool's maintainers and the organisation's owners see the
report. Please include what you found, how to reproduce it, and what an
attacker could do with it.

We'll answer within a week, keep you posted while we fix it, and credit
you when the fix is published (unless you'd rather not be named).

## What counts

For example:

- a tool that runs code from its parameters (shell commands, `eval`);
- a tool that reads or writes outside its output folder, or follows
  paths a user shouldn't reach;
- a tool that downloads or uploads anything while it runs;
- secrets or credentials in a repository;
- a problem in freva-forge's own automation (the workflows that review
  and create tool repositories).

Problems in Freva itself, its server, client or job gateway, belong to
[freva-nextgen](https://github.com/freva-org/freva-nextgen/security) and
[jobgate](https://github.com/freva-org/jobgate/security).

## Supported versions

The newest release of each tool gets fixes. Freva servers decide when
to install it; we let their admins know when a fix matters.
