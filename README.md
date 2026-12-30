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
  <a href="docs/safety.md">Safety checks</a> &nbsp;·&nbsp;
  <a href="https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml">Leave a message</a>
</p>

<br>

There is a chat bot called DonnerstagBot. Donnerstag is German for Thursday. When Thursday comes, it posts a picture to celebrate. If someone brings it up on any other day, it tells them to wait a little longer.

The trouble is that it has to be restarted every day to know what day it is. In August 2023, its author [wrote in the issue list](https://github.com/Diamomond/DonnerstagBot/issues/1) that if anyone knew how to make the bot check for itself, “I would appreciate it!”

The note stayed there for more than three years without a reply. I came across it recently, wrote a change, and [sent it to the author](https://github.com/Diamomond/DonnerstagBot/pull/2). With it, the bot looks up the date in Berlin each time a message arrives, and no longer needs the restart.

Overplus is made of small things like this. When I have some time, I look for an open source project that someone still cares for, choose a bug that can be reproduced reliably, fix it with the help of AI, check it, and send it to the maintainer. Whether to take it is up to them.

In Chinese the project is called 余力 (yúlì), the strength you have left to give.

> **Overplus has not formally started, and I am not looking for volunteers yet.** For now it is only me, working when I can, so things may move slowly. Thank you for your patience.

## Some of the bugs

As of December 30, 2026, I have sent 44 fixes to 22 projects. All of them are still waiting for their maintainers, and none has been merged yet. Here are six of them. The rest are in [Fixes so far](FIXES.md).

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/frog.svg" alt="A spectrometer standing on the snow" width="100%">
<p><b><a href="https://github.com/ImperialCollegeLondon/FROG">FROG</a></b><br>
Imperial College London uses it to control a spectrometer that measures how surfaces such as ice and snow give off heat.</p>
<p>After a dependency was upgraded, measurement scripts always stopped at “moving”. In the new version, the listener for “finished moving” was thrown away as soon as it had been registered.</p>
<p><a href="https://github.com/ImperialCollegeLondon/FROG/pull/998">See the change</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/transport.svg" alt="A tram in the evening" width="100%">
<p><b><a href="https://github.com/georgejkaye/transport-tracker">transport-tracker</a></b><br>
A website for keeping track of the public transport you have taken.</p>
<p>Now and then the backend stopped until it was restarted. When its database connection was lost, it went on using the old one. With the change, it checks the connection each time and opens a new one if needed.</p>
<p><a href="https://github.com/georgejkaye/transport-tracker/pull/371">See the change</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/dates.svg" alt="The same moment: the night of the 23rd on one side, the day of the 24th on the other" width="100%">
<p><b><a href="https://github.com/MichaelGoodeaux/TypedDataHandler">TypedDataHandler</a></b><br>
Small TypeScript tools for dates, numbers and email addresses.</p>
<p>July 24 came out as July 23. The cause was the time zone: when it is midnight in London, it is still the evening before in the Americas. On a computer in another time zone the bug may not appear at all, which makes it hard to find.</p>
<p><a href="https://github.com/MichaelGoodeaux/TypedDataHandler/pull/36">See the change</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/eggs.svg" alt="An egg going for a walk, drawn frame by frame" width="100%">
<p><b><a href="https://github.com/lifelandman/omUlette">omUlette</a></b><br>
Exports models and animations from Blender to the Panda3D game engine, in a file format called egg.</p>
<p>Some animations were selected for export but missing from the file. With the change, animations that were never placed on an NLA track are exported too.</p>
<p><a href="https://github.com/lifelandman/omUlette/pull/7">See the change</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/files.svg" alt="Files with Chinese characters on them, flying up to a cloud" width="100%">
<p><b><a href="https://github.com/alexmi256/gofile-uploader">gofile-uploader</a></b><br>
A command line tool for uploading files to Gofile.</p>
<p>A file name with a character like 美 in it turned into a string of symbols, and after the site changed, free accounts could no longer upload at all. This change deals with both.</p>
<p><a href="https://github.com/alexmi256/gofile-uploader/pull/21">See the change</a></p>
</td>
<td width="50%" valign="top">
<img src="assets/wells.svg" alt="A row of wells reaching down to the groundwater" width="100%">
<p><b><a href="https://github.com/RJbalikian/wells4hydrogeology">wells4hydrogeology</a></b><br>
The Illinois State Geological and Water Surveys use it to turn well records into a model of the layers underground.</p>
<p>The sample data has 3,782 wells. After conversion, only 2 different well numbers were left. The numbers have 12 digits, too many for the type they were stored in, and there was no error message.</p>
<p><a href="https://github.com/RJbalikian/wells4hydrogeology/pull/54">See the change</a></p>
</td>
</tr>
</table>

## What I check before sending a fix

It is natural to be careful about code from a stranger. A fix now has to go through all of these steps before it reaches you.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/checks-en-dark.svg">
    <img src="assets/checks-en-light.svg" width="600" alt="The five steps of a safety check. One, reproduce the problem; if I can't, I don't try to fix it. Two, change only what is needed, and list anything else that was fixed. Three, test it, and say what was not tested. Four, AI reads every change again from the beginning; if anything can't be explained, I don't send it. Five, hand it to the maintainer, who decides whether to merge or close it.">
  </picture>
</p>

There are things I am not able to do. The second check is also done by AI, and no other person reviews the fixes at the moment. The first 35 fixes were checked this way only after they had been sent. Testing can't cover every situation either. So please read a change yourself before you merge it.

[Safety checks](docs/safety.md) explains what each step looks for, what is still missing, and how to tell me if you find a problem.

## If you received a pull request from me

Thank you for taking the time to look at it.

There is no hurry. Look at it whenever it suits you. If it isn't right for your project, please just close it. You don't owe me an explanation.

These fixes were written with Claude Opus 5.6. If your project does not accept code written by AI, or if you would rather not hear from me again, a short note on the pull request is enough. I will close it and won't send any more.

## If your project needs help

If a problem has been troubling you for a long time, you are welcome to [leave me a message](https://github.com/escape8585885555-blip/overplus/issues/new?template=help.yml). Please tell me where the project is, what goes wrong, and how to reproduce it. English and Chinese are both fine.

I will read it when I have time and see whether I can help. I can't promise to fix everything, and if I can't help, I will tell you so.

Messages here are public, so please don't include passwords, keys, or security problems that have not been disclosed yet.

## License

The text and pictures in this repository are under the [MIT license](LICENSE). The lettering in the pictures uses [LXGW WenKai](https://github.com/lxgw/LxgwWenKai) and [Fraunces](https://github.com/undercasetype/Fraunces). Fixes sent to other projects follow the license of each project.

Overplus is a personal project. It is not affiliated with Anthropic, or with any of the projects and institutions mentioned above.
