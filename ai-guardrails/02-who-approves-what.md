# Who approves what

Change this table with your team. Start strict. Relax a rule only after it has worked well for some time.

| Task | AI alone | Person approves | Approver |
|---|---|---|---|
| Read logs and metrics (secrets removed) | Yes | | |
| Explain an error | Yes | | |
| Draft a script, YAML or a document | Yes | Before it is used | |
| Open a pull request | Yes | Before merge | |
| Change a test environment | Your choice | Recommended | |
| Restart a production service | No | Yes | |
| Deploy to production | No | Yes | |
| Change the size of production servers | No | Yes | |
| Change access or IAM rules | No | Yes, two people | |
| Change a database structure | No | Yes, two people | |
| Delete data, disks or backups | No | Yes, two people | |
| Rotate production keys | No | Yes | |

## Three questions for the approver
1. What exactly will change?
2. Who is affected if it goes wrong?
3. How do we undo it?

No clear answer? Do not approve.
