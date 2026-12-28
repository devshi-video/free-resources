# Review a Dockerfile

**Use it when:** Before you build or share an image.

```text
Review this Dockerfile for production use.

App: [language and what it does]

Dockerfile:
[paste]

Check:
1. Is the base image a fixed version?
2. Does it run as a normal user, not root?
3. Are there secrets or extra files in the image?
4. Can the image be smaller, or the build faster?
5. Will it start and stop correctly?

Show each problem as: line, why it matters, fix.
Say what is already good. Do not invent problems.
```

**You check:** Build it, run it and scan it before you use it.
