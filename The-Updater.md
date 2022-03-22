**The Updater** is the house in Sneky that will check for updates and download updates from the server.

# Usage
In Settings > Updates, there is an option to check for updates. The game will also check for updates when entering the main menu by default.  
The Updates menu has an option to disable auto-updating as well as enabling prerelease version updates.

# How it works
`updater.py` is the script that handles all the update-checking. It uses the **GitHub REST API** to check for updates.  
Each time the script checks for updates, it makes 1-3 requests to the API to get data, but due to its [rate limit](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting), the updater would occasionally throw an error and stop the update process entirely.
## Pseudo-code
This helps you understand how the update function works.  
**NOTE**: This pseudo-code *will* change when the actual code is updated to fix bugs.

Pseudo-code style from [this website](https://web.archive.org/web/20150907033109/http://www.mazeworks.com/mazegen/mazetut/index.htm).

Function `check_updates`:
- Takes:
- - 1 argument: `currver` (`str`) (Sneky version `X.X.X[-devX]`)
- - 1 optional argument: `prerelease` (`bool`) (check prerelease versions - don't check by default)
- Returns a boolean dictionary.
```
try
    import requests
catch
    return no requests module bools
try
    set versions = []
    try
        set i = 0
        while True
            set response = all Sneky releases and their information (sent from GitHub REST API)
            Add response[i]['tag_name'] to versions
        endWhile
    catch
        Go to the next line of code
    if "v" + currver (vX.X.X[-devX]) isn't found in versions
        try
            if response['message'] == [API rate limit exceeded message]
                return exceeded bools
            else
                return unofficial/development version bools
            endIf
        catch
            return unofficial/development version bools
    endIf
    set response = current Sneky version information (sent from GitHub REST API)
    try
        if response['message'] == [API rate limit exceeded message]
            return exceeded bools
        else
            return unofficial/development version bools
        endIf
    catch
        Go to the next line of code
    set currvertime = response['published_at'] (time the release was published)
    if prerelease == False
        set response = latest non-prerelease Sneky version and its information (sent from GitHub REST API)
        try
            if response['message'] == [API rate limit exceeded message]
                return exceeded bools
            endIf
        catch
            Go to the next line of code
        if response['tag_name'] != "v" + currver (vX.X.X[-devX]) && response['published_at'] > currvertime
            return True, False, False, 'v.' + response['tag_name'][1:] (vX.X.X[-devX]), response['name'], response['body'] (update available)
        else
            return up to date bools
        endIf
    else
        foreach (version in versions)
            set response = information of Sneky version (sent from GitHub REST API)
            try
                if response['message'] == [API rate limit exceeded message]
                    return exceeded bools
                endIf
            catch
                Go to the next line of code
            if currvertime < response['published_at']
                return True, False, False, 'v.' + response['tag_name'][1:] (vX.X.X[-devX]), response['name'], response['body'] (update available)
            else
                 return up to date bools
            endIf
        endForeach
catch
    return error bools
```