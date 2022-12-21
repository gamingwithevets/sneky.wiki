This page helps you get started with playing Sneky and even building a binary!

# Requirements
For Windows, you just need a binary to run Sneky without having to install anything.

To run the game from source code, either because you want to or you're not running Windows, you can [download the ZIP file](https://github.com/gamingwithevets/sneky/archive/refs/heads/main.zip), or if you prefer the Linux way, use `git clone https://github.com/gamingwithevets/sneky.git` (this won't work on Windows unless you have Git for Windows installed, plus you'll be downloading the latest prerelease + documentation files.)  
Then, install Python (I recommend the latest version). First, run `pip`. If the command was not found, don't worry! For Debian-based Linux, run `sudo apt install python3-pip`. Type in your password. Then, if a `Do you want to continue?` prompt appears, input Y and hit Enter. For other versions of Linux, *please just search online, I have no time to write it down :)* For Windows, just search online, you will find how to do that.  
Then, I recommend you update `pip` first. Run `pip install --upgrade pip` to do that.  
And, of course, run `pip install pygame`. After that, run `python3 main.py` to start the game!

## Building a Binary
You can also build a binary. You might wanna do this if I didn't provide a binary for the version you wanna run, or if my binary doesn't work.

First, of course, you need to clone the repo.  
In addition to Pygame and Python, you need PyInstaller. To install it, just use `pip install pyinstaller`.

Making a command of your own takes some time, so run this command in the root directory of the repo.  

### v1.3.0-dev1+
#### Windows
```
pyinstaller -y -w -F -n sneky -i icon.ico --add-data game.py;. --add-data updater.py;. --add-data logger.py;. --add-data menu.py;. --add-data audio;audio/ --add-data fonts;fonts/ --add-data images;images/ main.py
```
#### macOS & Linux
```
pyinstaller -y -w -F -n sneky -i icon.ico --add-data game.py:. --add-data updater.py:. --add-data logger.py:. --add-data menu.py:. --add-data audio:audio/ --add-data fonts:fonts/ --add-data images:images/ main.py
```

### beta 1.2.0 - v1.2.1
#### Windows
```
pyinstaller -y -w -F -n sneky -i icon.ico --add-data game.py;. --add-data logger.py;. --add-data menu.py;. --add-data audio;audio/ --add-data fonts;fonts/ --add-data images;images/ main.py
```
#### macOS & Linux
```
pyinstaller -y -w -F -n sneky -i icon.ico --add-data game.py:. --add-data logger.py:. --add-data menu.py:. --add-data audio:audio/ --add-data fonts:fonts/ --add-data images:images/ main.py
```

Run that, and in the `dist` folder of the repo folder, there should be a file called `sneky`. Now you can use it to play the game and even share it with your friends who doesn't have Python! (at least, if the binary works.)

After running the command, a `sneky.spec` file will be created as well. After the file is created, you no longer need to use the above commands anymore. Just use `pyinstaller sneky.spec`!  
But of course, if the file is deleted, you *will* have to use the above commands again for `sneky.spec` to be recreated.

### Note for Windows
If you're planning to compile a binary for me to use on the Releases page, here are some notes:
- Use Python 3.7.x to compile. These are the last versions to support Windows Vista and 7 (excluding versions 3.8.x), and some users are still using Windows 7 right now. We can't restrict Sneky to only Windows 8+ users; that's very unfair!
- Use the PyInstaller command for Windows above, but add `--win-private-assemblies` at the end. This will ensure that the binary works correctly even without software updates. *(NOTE: not tested yet!)*