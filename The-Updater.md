**The Updater** is the house in Sneky that will check for updates and download updates from the server.

# Usage
In Settings > Updates, there is an option to check for updates. The game will also check for updates when entering the main menu by default.  
The Updates menu has an option to disable auto-updating as well as enabling prerelease version updates.

# How it works
`updater.py` is the script that handles all the update-checking. It uses the **GitHub REST API** to check for updates.  
Each time the script checks for updates, it makes requests to the API to get data, but due to its [rate limit](https://docs.github.com/en/rest/overview/resources-in-the-rest-api#rate-limiting), you could only check for updates at least once in an hour.