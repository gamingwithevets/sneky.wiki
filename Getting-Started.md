This page helps you get started with playing Sneky and even building a binary!

# Requirements
You just need a binary to run Sneky without having to install anything.

If you wanna run the game from source code... well, you can [download the ZIP file](https://github.com/gamingwithevets/sneky/archive/refs/heads/main.zip), or if you prefer the Linux way, use `git clone https://github.com/gamingwithevets/sneky.git`.  
Then, install Python (I recommend the latest version). First, run `pip`. If the command was not found, don't worry! Run `sudo apt install python3-pip`. Type in your password. Then, if a `This operation will use up XXXX of data` message, input Y and hit Enter.  
Then, I recommend you update `pip` first. Run `pip install --upgrade pip` to do that.  
And, of course, run `pip install pygame`. After that, run `python3 main.py` to start the game!  

## The macOS port
**NOTE: This will be moved to another page soon!**

Currently, ports for **Windows and Linux** have been made.  
A macOS port *is planned*, but due to me having frustrations with installing macOS on VirtualBox in the past, I probably need a real Mac to make a macOS port.  
So please, if ***you*** have a real Mac, PLEASE ***open a new issue in the Issues tab*** with a title like "**macOS port for Sneky**".  
Then, if I find one, I'll be sure to check it out!

Also, the Linux port **does not support the *Windows Subsystem for Linux***, so you'll most likely encounter an error running it in WSL.  
However, I *might* be wrong! If you ran the Linux port of Sneky on WSL without issue, **PLEASE** post it [here](http://discord.gg/S4GQg5fEHN)!

## Building a Binary
If you want to build your own binary, especially for versions older than `v1.0.0b`, first, of course, you need to clone the repo.  
In addition to Pygame and Python, you need Pyinstaller. To install it, just use `pip install pyinstaller`.

Making a command of your own takes some time, so run this command in the root directory of the repo.  

### v1.3.0-dev1+
#### Windows
```
pyinstaller --noconfirm --onefile --name "sneky" --icon icon.ico --add-data game.py;. --add-data updater.py;. --add-data logger.py;. --add-data menu.py;. --add-data audio;audio/ --add-data fonts;fonts/ --add-data images;images/ main.py
```
#### macOS & Linux
```
pyinstaller --noconfirm --onefile --name "sneky" --icon icon.ico --add-data game.py:. --add-data updater.py:. --add-data logger.py:. --add-data menu.py:. --add-data audio:audio/ --add-data fonts:fonts/ --add-data images:images/ main.py
```

### beta 1.2.0 - v1.2.1
#### Windows
```
pyinstaller --noconfirm --onefile --name "sneky" --icon icon.ico --add-data game.py;. --add-data updater.py;. --add-data logger.py;. --add-data menu.py;. --add-data audio;audio/ --add-data fonts;fonts/ --add-data images;images/ main.py
```
#### macOS & Linux
```
pyinstaller --noconfirm --onefile --name "sneky" --icon icon.ico --add-data game.py:. --add-data updater.py:. --add-data logger.py:. --add-data menu.py:. --add-data audio:audio/ --add-data fonts:fonts/ --add-data images:images/ main.py
```

Run that, and in the `dist` folder of the repo folder, there should be a file called `sneky`. Now you can share it with your friends who doesn't have Python!

After running the command, a `sneky.spec` file will be created as well. After the file is created, you no longer need to use the above commands anymore. Just use `pyinstaller sneky.spec`!