This page documents the versions of Sneky, as well as the history of Sneky.

# History
I (GamingWithEvets) and my brother, [SeverusFate/Severus Jake](https://github.com/severusjake), started developing Sneky in November 2020 after finishing [our latest Snake project](https://github.com/gamingwithevets/snake).  
At this time, it was just another Snake project so it didn't have the Sneky name yet, but this time it would be coded completely **from scratch**.  
I remember that time when Severus asked me to make a 20x20 snake face pixel art. I decided to make different graphics for the snake looking in different directions (so it would be unique) and a death face.
This is what it looks like (I have posted this on [my Discord server](https://gamingwithevets.github.io/redirector/discord.html), which you should join):

![Old Sneky.](https://cdn.discordapp.com/attachments/885798046460411925/913078420148211822/snake.png)

It isn't good, but it's a great start. You can play it yourself [here](https://github.com/gamingwithevets/sneky-og).

Severus and I then updated the game, but keeping the original script, which means **NOT** keeping anything aside from that script. I forgot that the original Sneky art was still on Severus' old laptop where I made them.

Then, Severus found a [Pygame menu template](https://github.com/christiand37/youtubetutorials/tree/master/Menu%20System) by [ChristianD37](https://github.com/christiand37), known on [YouTube](https://youtube.com) as [CDcodecs](https://www.youtube.com/c/ChristianDuenas), through [one of his tutorials](https://www.youtube.com/playlist?list=PLVFWKkB2K-TmYDRlFFm-RkhZNNj0waXw5) and incorporated it in Sneky. This is probably the hardest part of development in my opinion, as we had to port the old code into this new menu system.  
The hardest thing to port was the game over screen. We didn't know why the code failed, so Severus made new code with the new functions from the menu template. I decided to keep the leftover code from the old Sneky build, so if the game blows up, websites like [The Cutting Room Floor](https://tcrf.net) would surely datamine the game and find them. I even left a little message for them in later releases of Sneky; unfortunately this and all the unused content were removed in v1.2.2 to reduce the filesize.
```python
# <unused content type> -- congratulations on finding this dataminers!
# also, hello to all that's seeing this through TCRF or the Hidden Palace!
```

And then, thanks to Severus studying the code from other Snake projects, Sneky was officially born. Interestingly enough, Severus was the one to come up with the Sneky name.

Then, he had this cool idea: **Modes**. The game would have 6 modes. The first mode, Classic, would be plain ol' Snake. The other 5 modes were *interesting*. He then added the mode menu, then the 5 new options for the modes plus the modes itself, except for the Angry Apple mode.  
Funny enough, one day I asked him what the name of the *De Snake* mode means. And he explained, and I understood the name; it was basically Sneky's Debug Mode that has a (probably *not **that** funny*) pun in its name.  
Plus, the snake would get different colors depending on what mode you're in, so I had to remove the background color from the face sprites to compensate.

Severus' original Angry Apple mode is kind of different: If you run out of the border, you get a point. If the snake eats you, you *lose a point*. I changed the mode slightly so that when the snake eats you, **you will die**.  
After Angry Apple mode was changed, I made the opposite of the death snake face: the happy snake face, which would appear when the snake eats the apple.  
At first, you need to spam the directional keys for the apple to move. Severus then wrote code so that you can hold down the directional keys to move the apple.

And now, I decided to make something new: a logger. It will log game events to a log file. This proved to be kinda helpful for me and Severus.

Then, in early December, I uploaded Sneky build Beta 1.0.4 to GitHub. Then I decided GitHub would be the place where I will release Sneky releases on.

At some point, Severus didn't work on Sneky as often, probably due to his programming class. And then he stopped developing Sneky entirely, so I was on my own.  
I added sound effects, the volume menu, the Clear Data menu, etc. Now it appears that I am the main and only developer of Sneky now.

And then more content was added, like a video menu, revamped controls menu, high scores, and even a secret mode.

And now, it's August 2022 as of rewriting this. I just released [version 1.2.3](https://github.com/gamingwithevets/sneky/releases/tag/v1.2.3), probably the biggest update ever. Sneky deserves it, as it's still bigger than [my *other* Python project](https://github.com/gamingwithevets/quizprog).

## Timeline
(as of December 23, 2022)
| Time | Event |
|--|--|
| November 28(?), 2021 | Development on Sneky is started. |
| December 11, 2021 | [Beta v1.0.4](../../releases/tag/b1.0.4) is uploaded to GitHub.<br>[Beta v1.1.0](../../releases/tag/b1.1.0) is uploaded to GitHub. (uploaded about 9 hrs after Beta v1.0.4) |
| December 13, 2021 | [Beta v1.2.0](../../releases/tag/b1.2.0) is uploaded to GitHub.<br>[v1.0.0](../../releases/tag/v1.0.0) is uploaded to GitHub. ((uploaded about 8 hrs after Beta v1.2.0) |
| December 14, 2021 | [v1.0.0 (reupload)](../../releases/tag/v1.0.0b) is uploaded to GitHub. |
| December 15, 2021 | [v1.1.0](../../releases/tag/v1.1.0) is uploaded to GitHub. |
| December 18, 2021 | [v1.1.1](../../releases/tag/v1.1.1) is uploaded to GitHub. |
| December 24, 2021 | [v1.1.1 - Christmas Edition](../../releases/tag/v1.1.1_christmas) is uploaded to GitHub. |
| December 25, 2021 | [v1.1.1 - Christmas Edition Revision 1 + Source code](../../releases/tag/v1.1.1_christmas_src) is uploaded to GitHub. |
| February 7, 2022 | [v1.2.0](../../releases/tag/v1.2.0) is uploaded to GitHub. Christmas edition is merged with regular Sneky. |
| February 8, 2022 | [v1.2.1](../../releases/tag/v1.2.1) is uploaded to GitHub. Sneky is ported to Linux. |
| February 11, 2022 | [v1.2.2-dev1](../../releases/tag/v1.2.2-dev1) is uploaded to GitHub. |
| February 24, 2022 | [v1.3.0-dev1](../../releases/tag/v1.3.0-dev1) is uploaded to GitHub. The first updater prototype is implemented. |
| March 22, 2022 | [v1.3.0-dev2](../../releases/tag/v1.3.0-dev2) is uploaded to GitHub. The updater is updated. |
| April 9, 2022 | [v1.2.2](../../releases/tag/v1.2.2) is uploaded to GitHub. An x86 binary is available. |
| April 19, 2022 | [v1.2.3-dev](../../releases/tag/v1.2.3-dev) is uploaded to GitHub. Sneky's gameplay lag is fixed.<br>[v1.2.3-dev2](../../releases/tag/v1.2.3-dev2) is uploaded to GitHub. |
| May 7, 2022 | [v1.2.3-dev3](../../releases/tag/v1.2.3-dev3) is uploaded to GitHub. High scores and a pre-1.2.3 to 1.2.3 save format converter are added. |
| May 8, 2022 | [v1.2.3-dev4](../../releases/tag/v1.2.3-dev4) is uploaded to GitHub. The pre-1.2.3 to 1.2.3 save format converter is fixed. |
| June 2, 2022 | [v1.2.3-dev5](../../releases/tag/v1.2.3-dev5) is uploaded to GitHub. An experimental "native playfield" is added. |
| August 15, 2022 | [v1.2.3](../../releases/tag/v1.2.3) is uploaded to GitHub. Features from the prerelease versions are officially added. |
| August 22, 2022 | [v1.3.0-new-dev1](../../releases/tag/v1.3.0-new-dev1) is uploaded to GitHub. Partial touchscreen support is added. |
| August 29, 2022 | [v1.3.0-new-dev2](../../releases/tag/v1.3.0-new-dev2) is uploaded to GitHub. Swiping is added. |
| August 31, 2022 | [v1.3.0-pre1](../../releases/tag/v1.3.0-pre1) is uploaded to GitHub. The Halloween theme is added. |
| September 5, 2022 | [v1.3.0-pre2](../../releases/tag/v1.3.0-pre2) is uploaded to GitHub. |
| September 29, 2022 | [v1.3.0-pre3](../../releases/tag/v1.3.0-pre3) is uploaded to GitHub. The AI Snake mode pathfinding algorithm is improved. |
| September 30, 2022 | [v1.3.0-pre4](../../releases/tag/v1.3.0-pre4) is uploaded to GitHub. The AI Snake mode pathfinding algorithm is improved again. |
| October 2, 2022 | [v1.3.0 - Release Candidate](../../releases/tag/v1.3.0-rc) is uploaded to GitHub. |
| October 3, 2022 | [v1.3.0 - Release Candidate 2](../../releases/tag/v1.3.0-rc2) is uploaded to GitHub. |
| December 21, 2022 | [v1.3.0](../../releases/tag/v1.3.0) is uploaded to GitHub. |
| December 22, 2022 | [v1.3.0 - Post-release 1](../../releases/tag/v1.3.0_01) is uploaded to GitHub. |

# Original release
Sneky was coded and tested on Windows. Up until v1.2.1, **all Sneky builds are Windows only**.  
Plus, up until v1.0.0 (reupload), Sneky had to be **built from scratch**.  
Thankfully, Sneky is *not* made in C or C++, so getting it to run is pretty simple, plus you don't need GCC or a Linux-based terminal.

Today, *some* development builds still have to be built from scratch, but that's no problem.

# Ports
## macOS
Currently a macOS port *is* in the works.  
A macOS binary *is* planned, but due to me having frustrations with installing macOS on VirtualBox in the past, I probably need a real Mac to make a macOS binary, as well as test the macOS port.  
So please, if you have a real Mac and have time to build Sneky, **PLEASE open a new issue in the Issues tab** with a title like "**Sneky for macOS**".  
Then, if I find one, I'll be sure to check it out!

## Linux/Ubuntu
Linux, or Ubuntu, is the **first non-Windows platform** Sneky got ported to.  
Some modifications need to be made for the port:

The equivalent to Windows' `%LOCALAPPDATA%` is `~/.config`. The newest non-prerelease build of Sneky is currently (still) using `/opt` to store settings and logs, however this directory is **root-protected**, which means Linux ports of Sneky that use `/opt` require the `sudo` command to run. Currently, the newest build of Sneky, v1.2.3, is using `~/.config` for storing logs and settings, which is not root-protected.

Linux appears to be case-sensitive, whilst Windows is not.  
This makes Python code for Windows:
```python
>>> import os
>>> print(os.path.exists('test.TXT')) # there is a file in the current directory named "test.txt"
True
```
...to not work in Linux:
```python
>>> import os
>>> print(os.path.exists('test.TXT')) # there is a file in the current directory named "test.txt"
False
```

Sneky does not *officially* support the Windows Subsystem for Linux, but you can in fact run Sneky on WSL, but not as fast as Sneky running natively on Windows. I, GamingWithEvets (Sneky's current owner), have proved this on my Discord server (feel free to join with the link above):
![Sneky on WSL](https://cdn.discordapp.com/attachments/885798046460411925/999876805773238332/snekywsl.png)
(left: Sneky on Windows, right: Sneky on WSL)