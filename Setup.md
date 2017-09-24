
1. Install [Node.js](https://nodejs.org/en/).
   * ***IMPORTANT: Check and make sure the version installed is not an outdated one. Do NOT neglect this step.***
2. Install system dependencies required by [node-canvas](https://github.com/Automattic/node-canvas) by following the instructions for your OS [here](https://github.com/Automattic/node-canvas/wiki) (For Windows, I recommend just using Chocolatey).
   * If you get an error `Can't find Python executable "python"`, you can set the PYTHON env variable", you may try [this](https://stackoverflow.com/questions/23571257/cant-find-python-executable-python) solution for Linux.
3. Clone bot files into a directory.
4. Use `npm install` in the directory from terminal/command prompt/etc to install all dependencies/modules.
5. Create and get a bot token from https://discordapp.com/developers/applications/me.
    * "My Apps" -> "New App" -> Enter "App Name" and optionally add an app icon -> "Create App" -> "Create a Bot User"
6. Copy "Client ID" from that page and [generate an invite link](https://discordapi.com/permissions.html) to invite the bot to your server.
7. Put your bot token and change whatever else you need to in config.json.
8. Start the bot with `node server.js` or `nodejs server.js`. 

100% uptime is imperative for the most accurate statistics. Use a process manager to keep the process running in the background (make sure you run it via step 8 to resolve any issues *before* doing this):