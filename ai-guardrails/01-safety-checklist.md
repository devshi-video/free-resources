# Safety checklist: before you connect AI to any system

System: ____________  Owner: ____________  Date: ____________

## Access
- [ ] AI has its own account. It does not use a person's login.
- [ ] Access starts as read-only.
- [ ] Access covers one project, namespace or account only.
- [ ] The token expires, and we know how to cancel it.
- [ ] No production token is saved in a file, repo or folder that AI can read.
- [ ] Test and production use different accounts, so a test token cannot reach production.
- [ ] AI has no admin role.

## Data
- [ ] Passwords, tokens and customer data are removed from what AI can read.
- [ ] We know where the AI tool sends and stores our data.
- [ ] Our company allows this tool for this data.

## Changes
- [ ] Every production change needs a person's approval.
- [ ] We can see the exact change before it runs (plan or diff).
- [ ] We have tested the rollback or the backup.
- [ ] Backups are stored separately, and AI's account cannot delete them.
- [ ] Deleting a database or disk needs an extra step (delete protection is on).

## Control
- [ ] Every AI action is logged.
- [ ] One named person is responsible.
- [ ] We can stop the AI in a few minutes (see template 8).
- [ ] We tried everything in a test environment first.

**Rule:** if any box is empty, keep AI away from production.
