# Review a Terraform plan

**Use it when:** Before `terraform apply`.

```text
Explain this Terraform plan before I apply it.

What I wanted to change: [one line]
Environment: [test or production]

Plan output:
[paste, secrets removed]

Tell me:
1. What will be created, changed, replaced or destroyed
2. Anything I did not ask for
3. Anything that can cause downtime or data loss
4. Anything opened to the internet
5. Questions I should answer before I apply

Put replace and destroy actions at the top.
```

**You check:** Look for "destroy" and "must be replaced" in the plan yourself.
