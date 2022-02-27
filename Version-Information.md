This page documents the versions of Sneky, as well as the history of Sneky.

# History
I (GamingWithEvets) and my brother, [SeverusFate/Severus Jake](https://github.com/severusjake), started developing Sneky in November 2020 after finishing [our latest Snake project](https://github.com/gamingwithevets/snake).  
At this time, it was just another Snake project so it didn't have the Sneky name yet, but this time it would be coded completely **from scratch**.  
This is what it looks like (I have posted this on [my Discord server](https://discord.gg/S4GQg5fEHN)):

![Old Sneky.](https://cdn.discordapp.com/attachments/885798046460411925/913078420148211822/snake.png)

Then, Severus found a [Pygame menu template](https://github.com/christiand37/youtubetutorials/tree/master/Menu%20System) by [ChristianD37](https://github.com/christiand37), known on [YouTube](https://youtube.com) as [CDcodecs](https://www.youtube.com/c/ChristianDuenas), through [one of his tutorials](https://www.youtube.com/playlist?list=PLVFWKkB2K-TmYDRlFFm-RkhZNNj0waXw5) and incorporated it in Sneky. This is probably the hardest part of development in my opinion, as we had to port the old code into this new menu system.  
The hardest thing to port was the game over screen. We didn't know why the code failed. So Severus made new code with the new functions from thr menu template. I decided to keep the leftover code from the old Sneky build, so if the game blows up, websites like [The Cutting Room Floor](https://tcrf.net) would surely datamine the game and find them. I even left a little message for them in later releases of Sneky; you **can** find them in the code right now.
```python
# <unused content type> -- congratulations on finding this dataminers!
# also, hello to all that's seeing this through TCRF or the Hidden Palace!
```

And then, thanks to Severus studying the code from other Snake projects, Sneky was officially born. Interestingly enough, Severus was the one to come up with the Sneky name.

Then, he had this cool idea: **Modes**. The game would have 6 modes. The first mode, Classic, would be plain ol' Snake. The other 5 modes were *interesting*. He then added the mode menu, then the 5 new options for the modes plus the modes itself, except for the Angry Apple mode.  
Funny enough, one day I asked him what the *De Snake* mode means. And he explained, and I understood the name; it was basically Debug Mode that's accessible without code modifications; in my perspective, it's like a mode for cheaters, as I always use Debug Mode in games to cheat.

And now, I decided to make something new: a logger. It will log game events to a log file. This proved to be kinda helpful for me and Severus.

(to be continued...)

# Original release
Sneky was coded and tested on Windows. Up until v1.2.1, **all Sneky builds are Windows only**.  
Plus, up until v1.0.0b, Sneky had to be **built from scratch**.  
Thankfully, Sneky is *not* made in C or C++, so getting it to run is pretty simple, plus you don't need GCC or a Linux-based terminal.

# Ports
## macOS
A macOS port *is* planned, but due to me having frustrations with installing macOS on VirtualBox in the past, I probably need a real Mac to make a macOS port.  
So please, if you have a real Mac and have time to build Sneky, **PLEASE open a new issue in the Issues tab** with a title like "**macOS port for Sneky**".  
Then, if I find one, I'll be sure to check it out!

## Linux/Ubuntu
Linux, or Ubuntu, is the **first non-Windows platform** Sneky got ported to.  
Some modifications need to be made for the port:

The equivalent to Windows' `%LOCALAPPDATA%` is `~/.config`. Sneky is currently (still) using `/opt` to store settings and logs, however this directory *is` root-protected, which means Linux ports of Sneky that use `/opt` require the `sudo` command to run.

Linux's file system appears to be case-sensitive, whilst Windows' file systems (NTFS and FAT32) are not.  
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

Also, the Linux port **does not support** the *Windows Subsystem for Linux*, due to it "not having a video driver", but a Linux binary *can* be built from WSL.  
But I might be wrong about the Linux port not supporting WSL! if you ran the Linux port of Sneky on WSL without issue, PLEASE post it in **my Discord server** (link above)!