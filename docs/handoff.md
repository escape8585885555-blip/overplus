# Hand it to your AI

[中文](handoff.zh-CN.md) · [How I find these projects](finding.md) · [Safety checks](safety.md) · [Back to the front page](../README.md)

<p><img src="../assets/handoff.svg" width="100%" alt="At night, someone holds up a lantern while a small robot looks after a checklist"></p>

If you would also like to help a maintainer with a bug that has been waiting, you can give this page to your own AI coding assistant. How I find a problem, fix it, run the checks, write the description and send it is all in the [handoff for AI](agent-handoff.md). Once your assistant has read it, it can follow the same steps.

Overplus is not looking for volunteers yet. You don't need to tell me that you are using this, and please don't sign your work as Overplus. The pull request is yours, sent from your own account, and you are the one who answers the maintainer.

## Using Codex

Open a local checkout of this repository in Codex and start a new conversation. Type `$overplus` to select the [Overplus skill](../.agents/skills/overplus/SKILL.md) (in Chinese). You can also ask in English.

> $overplus Find two projects whose maintainers have asked for help and still work on the code. Show me their requests, check whether someone has picked them up, and explain how you would reproduce each problem. Keep this read-only.

## Before you start

- Set up somewhere isolated, such as a virtual machine, a container or a cloud environment, without your own files, passwords, wallets or browser logins in it. A repository you don't know may contain malicious code.
- Have a GitHub account, and turn on “Keep my email addresses private” in the [email settings](https://github.com/settings/emails), so that your address isn't published along with your commits.
- Read the [handoff](agent-handoff.md) yourself first.

## Copy this to your AI

Replace everything in angle brackets. If your AI can't open links, paste the full text of the handoff along with the prompt.

**1. Find a problem**

```text
Before you start, read this handoff from beginning to end:
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.md

This time, only do steps 1 and 2. Find 3 problems worth fixing, and put the one
you are most confident about first.
Languages I know: <for example Python>
Systems and devices I can test on: <for example Linux, no graphics card>

For each one, give me: links to the project and the issue, the date of the author's
own latest commit, whether anyone is already working on it, what the project says
about code written with AI, how you plan to reproduce it, and how the fix can be checked.
If you could not find something out, say so. Don't fork, comment or submit anything.
```

**2. Fix it**

```text
Before you start, read this handoff from beginning to end:
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.md

The problem to fix: <link to the issue>
My GitHub account: <account>
Systems and devices I can test on: <for example Linux>
The model you are: <model name, it will be stated in the pull request>

Do steps 2 to 5, then draft the description from step 7. Keep the work notes as you go.
If you can't reproduce the problem, stop and tell me. Don't force a fix.
Before each fork, push, pull request or comment, show me the content and wait for my OK.
```

**3. Check it again, separately**

Do this in a new conversation, not as a continuation of the last one. A different model is even better.

```text
Before you start, read this handoff from beginning to end:
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.md

You took no part in this fix. Only do step 6. Read, and don't change any code.
The code is in: <local folder or link to the branch>
The commit to check: <full commit hash>
Draft description: <paste it here>

Read all of the changes from the beginning and give me your verdict in the format
from step 6. If anything can't be explained, the verdict is "fail".
```

**4. After it has been sent**

```text
Before you start, read this handoff from beginning to end:
https://raw.githubusercontent.com/escape8585885555-blip/overplus/main/docs/agent-handoff.md

My pull request: <link>
What happened: <a check failed, or the maintainer left a comment>

Follow steps 5 and 9. First tell me the cause and what you plan to do.
Show me a draft of any reply before it is posted.
```

## What you need to do yourself

- **Understand the change.** Read it before it is sent, and have the AI explain what you don't follow. If it can't, don't send it.
- **Say yes or no.** Look at everything that will be public before you agree to it.
- **Answer the maintainer.** When they ask a question, they are asking you.
- **Let go.** If it can't be reproduced or checked, or the project doesn't take code written by AI, choose another one.

One fix at a time is enough. Leave at most two open pull requests with the same maintainer, who is probably also working alone.

## A few examples

- [trains_tweaks #14](https://github.com/Partonetrain/trains_tweaks/pull/14): steps to reproduce, and a comparison before and after.
- [gofile-uploader #21](https://github.com/alexmi256/gofile-uploader/pull/21): says what was not tested and what did not pass.
- [jparse #81](https://github.com/xexyl/jparse/pull/81): only solves part of the problem, so it doesn't claim to fix the issue.
- [LotusRpc #328](https://github.com/tzijnge/LotusRpc/pull/328): I had tested it with GCC and Clang before sending it, and five checks still failed on the author's side. The author suggested running the checks in my own fork first, which I have only just started doing.

<br>

None of this can guarantee that nothing is wrong. What I have not managed to do yet is on the [safety page](safety.md). If something here is mistaken, or you know a better way, please [tell me](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml).
