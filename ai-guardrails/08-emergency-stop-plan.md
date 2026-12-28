# Emergency stop plan for AI access

Fill this in BEFORE you need it, and practise it once in a test environment.

| | |
|---|---|
| AI tool or agent | |
| Account or token it uses | |
| Systems it can reach | |
| Person who can stop it | |
| Backup person | |

## Stop it
1. **Stop the agent:** close the session, or switch off its schedule or pipeline.
2. **Remove its access:**
   - Kubernetes (template 3): `kubectl delete rolebinding ai-reader-view -n dev`
   - Cloud: detach its policy and disable its access key
   - Git: revoke its token
3. **Check:** try one action with that account. It must fail.

Deleting only the token may not be enough if the agent can create a new one. Remove the permission too.

## Then
4. Save the logs. Do not delete anything.
5. List what it changed in the last 24 hours.
6. Undo changes one by one, the most dangerous first.
7. If it could see passwords or keys, change them.
8. Tell the team: what happened, who is affected, what is next.

## Before you turn it on again
- [ ] We know the cause
- [ ] The missing guardrail is added
- [ ] One person approved it: ____________
