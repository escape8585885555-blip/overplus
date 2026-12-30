# Safety checks

[中文](safety.zh-CN.md) · [Back to the front page](../README.md)

<p><img src="../assets/inspect.svg" width="100%" alt="Someone with a lantern reads a large sheet of code, with a magnifying glass over the changes"></p>

This page is for maintainers who received a pull request from me. It explains how each fix is checked, and what is still missing.

## Before I start

I reproduce the problem first. If I can't reproduce it reliably, I don't try to fix it.

Every fix has been tested in an isolated cloud environment. My personal files, wallets and browser logins are not in it.

## While writing the fix

- I keep the change small and limited to the problem. If I fix something else along the way, the pull request lists it.
- I don't add obfuscated code or files of unknown origin, and nothing I add downloads other code to run.
- I avoid touching dependencies, install scripts and automation settings. When a change is necessary, I list it in [Fixes so far](../FIXES.md) so that you can give it extra attention.
- Where I can, I add a test that fails before the fix and passes after it. Where there is no test, I explain how I checked the fix.

## Before I send it

Once a fix is written, all of the changes are read again from the beginning in a separate check. It looks for:

1. Added network access, commands being run, or code that reads passwords, keys or personal files.
2. Wallet, payment or keylogging code that has nothing to do with the problem.
3. Hidden characters, binary files, or code that seems written to be hard to understand.
4. Changes to dependencies, build files or automation. For a new or upgraded dependency, the hashes are compared with the official release.
5. Differences between what the code does and what the pull request says.

If anything can't be explained, I don't send it.

## What is still missing

**The second check is also done by AI.** It is separate from writing the fix, but for most fixes it used the same model, and it may miss the same things. No second person reviews the fixes at the moment.

**For some fixes, the second check was done only after they had been sent.** 35 of them are the earliest ones. A dozen or so more were sent on December 30, 2026, most of them written with GPT 6.3 Astra and checked afterwards with Claude Opus 5.6. By the end of that day all the changes I had sent were checked, and I found no malicious code in them. The places that deserve extra attention are listed in [Fixes so far](../FIXES.md#please-look-twice-at-these).

**Testing is limited.** I can usually test on only one or two systems, and many fixes have not been tried with real devices, accounts or services. I do my best to say in each pull request what was not tested.

These checks lower the risk, but they can't guarantee that nothing is wrong. Before merging, please read the change yourself, or run your own tests on a separate branch first.

## If you find a problem

If you believe one of my fixes is unsafe, please send me a [private report](https://github.com/escape8585885555-blip/overplus/security/advisories/new) rather than a public message, so that nobody can take advantage of it.

I will contact the affected maintainers first, explain which change is involved and how to undo it, and then check the other fixes again. Once the maintainers have dealt with it, I will explain here what happened.
