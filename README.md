# Overplus · 余力

[中文](README.zh-CN.md)

We scan open source projects for bugs that reproduce every time. Volunteers fix them with AI, and each fix goes through a security review before we send it to the maintainer. The maintainer can merge it or close it.

Status: draft. The pilot has not started.

## How it works

Everything happens in this repository. There is no backend and no code of our own. The only automation handles claims and expiry, using an existing tool.

| What | Where |
| --- | --- |
| List of bugs | Issues |
| Progress | Labels: to check, to fix, to review, ready to submit, submitted, closed |
| Claim and lock | The issue's assignee, one at a time |
| Review records | Reviewers' comments on the issue |
| The fix itself | The volunteer's own fork, not here |

See the [workflow](docs/workflow.md).

## Taking part

- **Finding bugs:** scan projects, follow leads, check for duplicates, reproduce. Open to everyone, with any tools.
- **Fixing code:** every fix, large or small, needs [one of the listed models](docs/model-policy.md), and you pass an entry exercise first. If you aren't sure yet, don't fix.

Come when you have time and do as much as you like. Start with [CONTRIBUTING](CONTRIBUTING.md).

Volunteers work on their own computers with their own accounts. We never collect, store or lend accounts, keys or usage, and we never call a model for anyone.

## If you received a pull request from us

- You don't need to sign up or explain anything. Close it if you don't want it.
- Every fix says how to reproduce the bug, what was tested and what was not.
- At least two people did a [security review](docs/security-review.md) of every fix. Their records are on the matching issue. A review can't guarantee that a fix has no malicious code or mistakes.
- To stop receiving pull requests, open an issue here and say so.

The detailed rules are in Chinese for now. An English version comes before launch.

## License

This repository is under the [MIT license](LICENSE). Fixes sent to other projects are offered under those projects' licenses.

Not affiliated with or endorsed by Anthropic or OpenAI.
