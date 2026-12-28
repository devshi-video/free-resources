# Pipeline failed

**Use it when:** A CI/CD job is red.

```text
My pipeline failed. Help me find out why.

Tool: [GitHub Actions, GitLab CI, Jenkins...]
Failed step: [name]
Last successful run: [when]
What changed since then: [commits, versions, config]

Log of the failed step:
[paste, secrets removed]

Pipeline config:
[paste the part for this step]

Tell me: is the problem in the code, the config, the network or the runner?
Show the evidence from the log. Suggest one small fix.
Do not suggest skipping the tests.
```

**You check:** Run the fix in a branch first.
