# Review Kubernetes YAML

**Use it when:** Before `kubectl apply`.

```text
Review this Kubernetes YAML before I apply it.

Kubernetes version: [version]
Environment: [test or production]

YAML:
[paste, secrets removed]

Check:
1. Do the labels and selectors match?
2. Are CPU and memory requests and limits set sensibly?
3. Are the health checks correct?
4. Is anything open to the internet by mistake?
5. Does it run as root or with extra permissions?

Show the exact line for each problem.
Separate "must fix" from "nice to have".
```

**You check:** Run `kubectl diff -f file.yaml` and read the result.
