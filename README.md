<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" alt="余力 Overplus. Someone with a ladder and a lantern walks toward a small village on a hill, where the windows are lit." width="100%">
  </picture>
</p>

<h3 align="center">In my spare time, I help maintainers fix bugs that have been waiting.</h3>

<p align="center">
  <a href="README.zh-CN.md">中文</a> &nbsp;·&nbsp;
  <a href="FIXES.md">Fixes so far</a> &nbsp;·&nbsp;
  <a href="docs/projects.md">Project list</a> &nbsp;·&nbsp;
  <a href="docs/safety.md">Safety checks</a> &nbsp;·&nbsp;
  <a href="docs/handoff.md">Hand it to your AI</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">Leave a message</a>
</p>

<br>

<picture>
  <source media="(max-width: 767px)" srcset="assets/robot.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/robot.svg" width="270">
  <img align="right" width="380" src="assets/robot.svg" alt="It is Thursday, and a small robot throws up its arms in front of a calendar">
</picture>

There is a chat bot called DonnerstagBot. Donnerstag is German for Thursday. When Thursday comes, it posts a picture to celebrate. If someone brings it up on any other day, it tells them to wait a little longer.

The trouble is that it has to be restarted every day to know what day it is. In August 2023, its author [wrote in the issue list](https://github.com/Diamomond/DonnerstagBot/issues/1) that if anyone knew how to make the bot check for itself, “I would appreciate it!”

The note stayed there for more than three years without a reply. I came across it recently, wrote a change, and [sent it to the author](https://github.com/Diamomond/DonnerstagBot/pull/2). With it, the bot looks up the date in Berlin each time a message arrives, and no longer needs the restart.

Overplus is made of small things like this. When I have some time, I look for an open source project that someone still cares for, choose a bug that can be reproduced reliably, fix it with the help of AI, check it, and send it to the maintainer. Whether to take it is up to them.

In Chinese the project is called 余力 (yúlì), the strength you have left to give.<br clear="all">

> **Overplus has not formally started, and I am not looking for volunteers yet.** For now it is only me, working when I can, so things may move slowly. Thank you for your patience.

## To the maintainers

Anthropic, OpenAI and Google don't publish their models. They have safety and confidentiality to think about, and I understand that.

Still, I have always felt that these models could not have come this far without open source. So many people put the code they wrote online, where anyone could read it and anyone could use it, and left it there for years.

I am by no means a good engineer. With these models, I can now look after four or five enterprise projects on my own, which I would never have dared to imagine before.

<p><img src="assets/desk.svg" width="100%" alt="Late at night most of the village is asleep. One room is still lit, with someone writing code at a computer and a cat lying nearby."></p>

At night, watching the code appear line by line on my screen, I often think of all the people I have never met. Some small piece of it may go back to something one of them wrote many years ago, probably also alone at a computer, working late.

I have looked through many projects like that. They have a handful of stars and hardly any messages, and year after year their authors are still there. I have come across several requests for help like the one at the top of this page, written long ago and never answered. It makes me a little sad to read them.

I have received so much from you, and never had the chance to thank you in person. Now that I have a little to spare, I would like to come back and see how you are doing. Those places where you have been stuck for so long, let's try them together.

On the first day of doing this, one maintainer wrote back to say they would look at the fix later in the week. It was just that one sentence, and it made me happy all day.

## Letters back

<p><img src="assets/letters.svg" width="100%" alt="At dusk, six letters hang on a line between two houses, and someone with a lantern stands below them. A small bird is bringing one more."></p>

By December 30, 2026, the maintainers of six projects had written back, and three of those projects had merged six changes between them. They took the time to read code from a stranger and to answer it properly, and I am grateful.

<a id="novel-look-ts"></a>

### There is a real person here, too

<picture>
  <source media="(max-width: 767px)" srcset="assets/bookmark.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/bookmark.svg" width="270">
  <img align="left" width="340" src="assets/bookmark.svg" alt="New pages have been added to a book, and the red bookmark is still in its place">
</picture>

<sub><a href="https://github.com/ytx222/novel-look-ts">novel-look-ts</a> · ytx222 · since September 2021</sub>

A VS Code extension for reading novels, five years in the making. ytx222 took my first small change and [wrote back](https://github.com/ytx222/novel-look-ts/pull/3), not having expected an AI to take an interest in the project in 2026. Many thanks, and something more useful would be even better.<br clear="all">

I answered that there is a real person taking an interest, and that the AI is the helper I brought along.

<details>
<summary>What was wrong, and the fix</summary>
<br>

The first change dealt with a note in the code. One type was too complicated for the compiler to work out, so ytx222 had left it blank for later. Filling it in makes no difference to anyone reading a book, so I thought the reply was fair.

I went back and used the extension the way a reader would. When you follow a serial, the book keeps growing. I took one with two chapters, read to the middle of the second, and added a third to the end of the file. The new chapter was in the table of contents, but “next chapter” told me I had reached the last one. When I closed the book and opened it again, I was back at chapter one.

[The second change](https://github.com/ytx222/novel-look-ts/pull/4) checks the earlier text first. If nothing there has changed, you stay where you were and can read on. It also fixes a jump backwards when you switch reading modes, and a download that could overwrite a local book with the same name. It is waiting for ytx222 to have a look.

I tried it in VS Code. Syncing was only tested with a server on my own machine. An old book has to be opened once in the new version before it grows, or its place is still lost.

</details>

<a id="lotusrpc"></a>

### What Timon taught me

<picture>
  <source media="(max-width: 767px)" srcset="assets/lotus-letter.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/lotus-letter.svg" width="270">
  <img align="left" width="340" src="assets/lotus-letter.svg" alt="A paper boat carries a letter across a lotus pond">
</picture>

<sub><a href="https://github.com/tzijnge/LotusRpc">LotusRpc</a> · Timon Zijnge · since November 2022</sub>

It lets a computer give orders to a microcontroller, the kind of small chip found in appliances. Timon has worked on it for four years and put a little flower next to its name 🌼.<br clear="all">

Some checks failed on [my first change](https://github.com/tzijnge/LotusRpc/pull/328). Timon thanked me and showed me how to run them all on my own copy first. I did that for the next three.

<details>
<summary>What was wrong, and the fix</summary>
<br>

In November Timon [noticed](https://github.com/tzijnge/LotusRpc/issues/310) that the generated code did not compile when a parameter had the same name as its function. The cause, an example and several ways to fix it were all in the issue, and I followed one of them. I mentioned two more names with the same trouble, Timon asked me to file them separately, and [this one](https://github.com/tzijnge/LotusRpc/pull/332) takes care of them.

I came across two more while using it. If you ask the chip for 5 minus 3 and write the 3 first, [it receives 3 minus 5](https://github.com/tzijnge/LotusRpc/pull/333), and neither side complains. If you send a word with an accent, such as “héllo”, [the last letter is lost](https://github.com/tzijnge/LotusRpc/pull/334) and what follows is read wrongly.

Changes from outside always got stuck on one check that needs a secret key. Timon said the settings would be changed so that this stops happening. All four changes are waiting for Timon.

</details>

<a id="prettierd"></a>

### hyrious fixed the line next to it

<picture>
  <source media="(max-width: 767px)" srcset="assets/two-lines.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/two-lines.svg" width="270">
  <img align="left" width="340" src="assets/two-lines.svg" alt="Two small houses side by side on a hill, each with a lit window, and someone walking up with a lantern">
</picture>

<sub><a href="https://github.com/hyrious/prettierd">prettierd</a> · hyrious · since February 2022</sub>

A Sublime Text plugin that tidies up code. In August 2022 [a user reported](https://github.com/hyrious/prettierd/issues/3) that it could not reach its own background process. An automatic restart didn’t help, and hyrious couldn’t reproduce it, so the report stayed open.<br clear="all">

Four years later I found one way it can happen. hyrious merged [the fix](https://github.com/hyrious/prettierd/pull/5) eleven minutes after I sent it, and fixed the line next to it as well.

<details>
<summary>What was wrong, and the fix</summary>
<br>

hyrious found the existing plugin too slow and wrote another one, almost five years ago now.

When the plugin starts its background process, it says which port to use. But if the computer happens to have an environment variable called PORT, the process listened to that first and opened a different port, where the plugin could not find it. Now it listens to the plugin first.

Before merging, hyrious saw that the next line, which reads a process number, was written the same way, and changed that too. Then hyrious closed the report and said anyone who still sees the problem can open it again. It was the first change from Overplus to be accepted.

Reading on, I found one more. For very large files the plugin worked from the old version on disk, and anything not saved yet was lost. hyrious merged [that change](https://github.com/hyrious/prettierd/pull/6) the same day.

In the log from 2022 the background process was on the default port, so that user may have had a different problem. I haven’t tried the plugin inside Sublime Text itself.

</details>

### A few more

Landon and Cody of [jparse](FIXES.md#command-line-and-developer-tools) went through my first four changes within a day and merged three. Landon wants to test the last one before taking a closer look.

David Pal of [whitespace-format](FIXES.md#command-line-and-developer-tools) will have a look later this week. serranocirrus of [getActualClientRect](FIXES.md#for-games-web-pages-and-small-devices) said thanks, and that it will be a few weeks. There is no hurry at all.

## Some of the bugs

As of December 30, 2026, I have sent 64 pull requests to 33 projects. Here are nine more of them. The rest are in [Fixes so far](FIXES.md).

<a id="frog"></a>

### The scripts that stopped at “moving”

<picture>
  <source media="(max-width: 767px)" srcset="assets/frog.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/frog.svg" width="270">
  <img align="left" width="340" src="assets/frog.svg" alt="A spectrometer standing on the snow">
</picture>

<sub><a href="https://github.com/ImperialCollegeLondon/FROG">FROG</a> · Alex Dewar and colleagues · since October 2022</sub>

A research group at Imperial College London controls a spectrometer with it. In December 2024 they upgraded a dependency, and scripts began to stop at the “moving” step. Alex worried the same problem was hiding elsewhere and pinned the old version until there was time to look. It is still pinned.<br clear="all">

I liked that care, and I had the time, so I kept looking.

<details>
<summary>What was wrong, and the fix</summary>
<br>

The group mostly uses the instrument to measure how much heat ice and snow give off in the far infrared, for climate research. The software has more than 1,700 commits, most of them by Alex.

In [the issue](https://github.com/ImperialCollegeLondon/FROG/issues/739), Alex describes how to reproduce the problem, along with a workaround, but didn't settle for the workaround.

When the program signs up to be told that a move has finished, the new version hands over a temporary object, which is cleaned up right away, so the message never arrives. I also went through the other places Alex was worried about, and none of them has the same problem.

[The change](https://github.com/ImperialCollegeLondon/FROG/pull/998) works with the simulated devices that come with the software. It has not been tried on a real instrument.

</details>

<a id="transport-tracker"></a>

### A connection that drops now and then

<picture>
  <source media="(max-width: 767px)" srcset="assets/transport.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/transport.svg" width="270">
  <img align="left" width="340" src="assets/transport.svg" alt="A tram in the evening">
</picture>

<sub><a href="https://github.com/georgejkaye/transport-tracker">transport-tracker</a> · George Kaye · since July 2020</sub>

A website for remembering the buses and trains you have taken. All 1,600 or so commits are George’s own. This month George [wrote](https://github.com/georgejkaye/transport-tracker/issues/310) that the backend sometimes stops, perhaps because the database connection closed, and that the reason was unclear.<br clear="all">

A problem like that rarely shows up while you watch. I set up a copy of my own to help keep watch.

<details>
<summary>What was wrong, and the fix</summary>
<br>

I cut the database connection again and again to see what would happen. The program connects only once, when it starts. After losing that connection it keeps holding on to the old one, and only a restart helps.

[With the change](https://github.com/georgejkaye/transport-tracker/pull/371), it checks the connection before each use and reconnects if it has to.

What closes the connection on George's server I can't tell from here, and the pull request says so.

</details>

<a id="typeddatahandler"></a>

### The date that was always a day off

<picture>
  <source media="(max-width: 767px)" srcset="assets/dates.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/dates.svg" width="270">
  <img align="left" width="340" src="assets/dates.svg" alt="The same moment: the night of the 23rd on one side, the day of the 24th on the other">
</picture>

<sub><a href="https://github.com/MichaelGoodeaux/TypedDataHandler">TypedDataHandler</a> · Michael Goodeaux · since July 2023</sub>

A TypeScript library for dates, numbers and email addresses. Two days after starting it, Michael [ran into something odd](https://github.com/MichaelGoodeaux/TypedDataHandler/issues/9): formatted dates were always a day off. After about an hour without an answer, Michael commented the function out and added the label “help wanted”.<br clear="all">

Three years later the label is still there. I hope the function can be used again.

<details>
<summary>What was wrong, and the fix</summary>
<br>

The cause is the time zone. In the code, July 24 means midnight UTC, and in the Americas that is still the evening of the 23rd, so the 23rd is what comes out. On a computer set to UTC the tests pass, which makes it hard to notice.

I checked [the change](https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36) in five time zones, including Denver and Shanghai, and the results are right.

It is a small change. Michael's two original tests are back just as they were, and the date they use is the very day the repository was created.

</details>

<a id="omulette"></a>

### A character that wouldn’t move in the game

<picture>
  <source media="(max-width: 767px)" srcset="assets/eggs.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/eggs.svg" width="270">
  <img align="left" width="340" src="assets/eggs.svg" alt="An egg going for a walk, drawn frame by frame">
</picture>

<sub><a href="https://github.com/lifelandman/omUlette">omUlette</a> · lifelandman · since April 2023</sub>

A Blender add-on that exports models and animations for the Panda3D game engine. This August [a user asked](https://github.com/lifelandman/omUlette/issues/6) why an animation that was ticked for export was missing from the file.<br clear="all">

When you have put a lot of work into a character and it won’t move in the game, anyone would be frustrated. The add-on has a single author, and I wanted to take on some of that.

<details>
<summary>What was wrong, and the fix</summary>
<br>

lifelandman has written every commit, including the work to keep up with Blender 5.0.

Finding out which cases go wrong means trying one Blender setup after another. It turned out that animations that had not been placed on an NLA track were being skipped. [With the change](https://github.com/lifelandman/omUlette/pull/7), they are exported too.

I also fixed a few crashes I met along the way.

I tested by running Blender from scripts and have not used the add-on through its interface.

</details>

<a id="gofile-uploader"></a>

### The 美 in a file name

<picture>
  <source media="(max-width: 767px)" srcset="assets/files.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/files.svg" width="270">
  <img align="left" width="340" src="assets/files.svg" alt="Files with Chinese characters on them, flying up to a cloud">
</picture>

<sub><a href="https://github.com/alexmi256/gofile-uploader">gofile-uploader</a> · Alex Mihailescu · since September 2023</sub>

A command line tool for uploading files to Gofile. In September last year Alex noticed that a character like 美 in a file name turned into a string of symbols. [The issue](https://github.com/alexmi256/gofile-uploader/issues/17) lists everything that was tried, until Alex was out of ideas.<br clear="all">

Those notes helped me a great deal. Alex had already covered the first part of the way, and I went on from there.

<details>
<summary>What was wrong, and the fix</summary>
<br>

Uploading from a browser worked, copying the browser's request and sending it again worked, and several encodings did not. Alex had tried all of that, so I looked at the library that sends the request, and found that it encodes non-English characters by default.

[With the change](https://github.com/alexmi256/gofile-uploader/pull/21), Chinese and Japanese names arrive as they are.

Around March this year the site changed and the whole tool stopped working. Alex had written about it at the top of the README, and had started looking into it. The same pull request deals with that too, so free accounts can upload again.

I tried it on the real site with guest accounts, but not with a paid one.

</details>

<a id="wells4hydrogeology"></a>

### 3,782 wells and only two numbers

<picture>
  <source media="(max-width: 767px)" srcset="assets/wells.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/wells.svg" width="270">
  <img align="left" width="340" src="assets/wells.svg" alt="A row of wells reaching down to the groundwater">
</picture>

<sub><a href="https://github.com/RJbalikian/wells4hydrogeology">wells4hydrogeology</a> · RJ Balikian · since January 2023</sub>

Two Illinois state surveys use the records kept when wells are drilled to model the layers underground. In February last year RJ [opened an issue](https://github.com/RJbalikian/wells4hydrogeology/issues/37) of just two sentences: a function no longer seemed as consistent as before, and the reason was unclear.<br clear="all">

When it is hard to say what is wrong, it is hard for anyone else to pick up. I wanted to have a first look for RJ.

<details>
<summary>What was wrong, and the fix</summary>
<br>

I went through the function step by step with the sample data that comes with the project. Of 3,782 wells, only 2 different numbers were left afterwards. The numbers have 12 digits, the type they were stored in holds 10 at most, and there was no error message.

[With the change](https://github.com/RJbalikian/wells4hydrogeology/pull/54), the numbers stay as they are.

I am not sure this is what RJ saw at the time, and the pull request says so.

</details>

<a id="black-holes"></a>

### A lesson written in 2013

<picture>
  <source media="(max-width: 767px)" srcset="assets/mirror.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mirror.svg" width="270">
  <img align="left" width="340" src="assets/mirror.svg" alt="An astronaut sends a flash of light to a mirror, and it comes back">
</picture>

<sub><a href="https://github.com/sxs-collaboration/www_black-holes_org">black-holes.org</a> · Leo C. Stein, Michael Boyle and others</sub>

Scientists who study black holes run this site. A lesson on relativity from 2013 has an animation made in Flash, which browsers no longer play. In February last year Leo added a player just to bring it back to life.<br clear="all">

In a window as narrow as a phone, part of the animation was out of sight. I wanted to help with that last bit.

<details>
<summary>What was wrong, and the fix</summary>
<br>

The lesson is about how “at the same time” can mean different things to different people. Readers press a button and watch one picture after another. An astronaut sends a flash of light to a mirror and it comes back, while a second astronaut flies past. For the first, the two of them pass each other just as the light reaches the mirror. For the second, one of these things happens before the other.

The text on the page wraps to fit a phone, but the width and height of the animation were fixed. [With the change](https://github.com/sxs-collaboration/www_black-holes_org/pull/565), it shrinks with the screen and stays the same size on a computer.

I tried the original animation in a browser at seven widths, but not on a real phone.

</details>

<a id="valkyrie-themes"></a>

### Four DJs who wouldn’t line up

<picture>
  <source media="(max-width: 767px)" srcset="assets/airwaves.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/airwaves.svg" width="270">
  <img align="left" width="340" src="assets/airwaves.svg" alt="Four DJs with headphones sit in a row behind a mixing desk">
</picture>

<sub><a href="https://github.com/R-a-dio/valkyrie-themes">valkyrie-themes</a> · ixces, Wessie, Vin and others · since February 2024</sub>

The themes for the website of R/a/dio, an internet radio station, with special ones for Christmas, New Year and Halloween. The staff page shows the DJs row by row. At some window widths, the two on the right of the first row stood higher than the two on the left.<br clear="all">

The last update was the day before I came by. I wanted to help straighten the pictures.

<details>
<summary>What was wrong, and the fix</summary>
<br>

One line of the style sheet moves the photos up, so that the rows are not too far apart. I first tried taking it out. The first row lined up, but the second dropped and the third dropped further. So the line was needed. It just started from the wrong photo.

The page looks at the width of the column when it arranges the photos, but at the width of the whole window when it moves them up. [With the change](https://github.com/R-a-dio/valkyrie-themes/pull/28), it uses the same width for both. If four fit in a row, it starts from the fifth.

I checked eight themes at sixteen window widths with sample photos. I did not run the whole site.

</details>

<a id="ith2ome"></a>

### One click too many, one story missing

<picture>
  <source media="(max-width: 767px)" srcset="assets/news.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/news.svg" width="270">
  <img align="left" width="340" src="assets/news.svg" alt="Four pages on a line, and a swallow bringing back number 30">
</picture>

<sub><a href="https://github.com/Tai-Zhou/ITH2Ome">ITH2Ome</a> · Tai-Zhou · since May 2021</sub>

A VS Code extension for reading the news on ITHome, a special edition for slacking off, according to its README. All of its 80 or so commits are Tai-Zhou’s own.<br clear="all">

When the network is slow, it is hard not to click “Load more” again. When you did, a story went missing and a second button appeared. Slacking off is meant to be a rest, and I didn’t want something so small to spoil it.

<details>
<summary>What was wrong, and the fix</summary>
<br>

Each click first took the last item off the list, which was the “Load more” button. If you clicked again before the next page arrived, the last item was a story, so the story was taken off. The extension also remembered having shown it, and would not accept it when it came again.

[With the change](https://github.com/Tai-Zhou/ITH2Ome/pull/13), a page is requested only once, and the button goes away when the page has arrived. Extra clicks while you wait do no harm.

I simulated the stories and the slow network. I have not tried it inside VS Code or with the real site.

</details>

## The project list, and how I find them

<picture>
  <source media="(max-width: 767px)" srcset="assets/pins.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/pins.svg" width="270">
  <img align="left" width="340" src="assets/pins.svg" alt="Notes pinned to a board, with a lantern hanging beside them">
</picture>

The list I work from is public: [the project list](docs/projects.md) says what has been sent, what I have not started, what I looked at and left, and why.

A few of the problems need an Arduino, an NVIDIA graphics card or NetBSD to test, and I don't have those where I run my tests. If you happen to have one, you may be able to help its author.<br clear="all">

The projects were found one at a time. What to search for, how to see whether the author is still around, and how to reproduce a problem are all in [How I find these projects](docs/finding.md), if you would like to look too.

If you would like your own AI to help, there is also [a handoff with prompts to copy](docs/handoff.md), from finding a problem to sending the fix.

## What I check before sending a fix

It is right to be careful with code from a stranger. Every fix goes through these steps.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark) and (max-width: 767px)" srcset="assets/checks-en-dark.svg">
    <source media="(max-width: 767px)" srcset="assets/checks-en-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-wide-en-dark.svg">
    <img src="assets/checks-wide-en-light.svg" width="100%" alt="The five steps of a safety check. One, reproduce the problem; if I can't, I don't try to fix it. Two, change only what is needed, and list anything else that was fixed. Three, test it, and say what was not tested. Four, AI reads every change again from the beginning; if anything can't be explained, I don't send it. Five, hand it to the maintainer, who decides whether to merge or close it.">
  </picture>
</p>

A few things to know. Step four is also done by AI, and no other person reviews the fixes at the moment. For the first 35 fixes, and for a dozen or so later ones, that step came only after they had been sent. Testing can't cover every situation either, so please read a change yourself before you merge it.

[Safety checks](docs/safety.md) explains what each step looks for, what is still missing, and how to tell me if you find a problem.

## If you received a pull request from me

<picture>
  <source media="(max-width: 767px)" srcset="assets/mail.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/mail.svg" width="270">
  <img align="left" width="340" src="assets/mail.svg" alt="A letter in the mailbox outside a house">
</picture>

Thank you for taking the time to look at it.

There is no hurry. Look at it whenever it suits you. If it isn't right for your project, please just close it. You don't owe me an explanation.

Most of these fixes were written with Claude Opus 5.6, and GPT 6.3 Astra had a part in 15 of them. If your project does not accept code written by AI, or if you would rather not hear from me again, a short note on the pull request is enough. I will close it and won't send any more.<br clear="all">

## If your project needs help

<picture>
  <source media="(max-width: 767px)" srcset="assets/plane.svg" width="700">
  <source media="(max-width: 1200px)" srcset="assets/plane.svg" width="270">
  <img align="left" width="340" src="assets/plane.svg" alt="A paper plane leaves a lit window, and someone with a lantern is coming towards it">
</picture>

If a problem has been troubling you for a long time, you are welcome to [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml). Please tell me where the project is, what goes wrong, and how to reproduce it. English and Chinese are both fine.

I will read it when I have time and see whether I can help. I can't promise to fix everything, and if I can't help, I will tell you so.

Messages here are public, so please don't include passwords, keys, or security problems that have not been disclosed yet.<br clear="all">

## License

The text and pictures in this repository are under the [MIT license](LICENSE). The lettering in the pictures uses [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) and [Fraunces](https://github.com/undercasetype/Fraunces). Fixes sent to other projects follow the license of each project.

Overplus is a personal project. It is not affiliated with Anthropic, or with any of the projects and institutions mentioned above.

<img src="assets/home.svg" width="100%" alt="At night, the person with the lantern walks on">
