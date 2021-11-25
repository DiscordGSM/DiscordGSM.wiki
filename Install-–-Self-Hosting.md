## Prerequisites
* [Python 3.9 or newer](https://www.python.org/downloads/)
* [NodeJS 16 or newer](https://nodejs.org/en/)

You can install the dependencies by opening up a command prompt and type `pip install -r requirements.txt`

## Set up
1. Linux user, create a user called `discordgsm` - `adduser discordgsm`. Windows user please skip this step.
2. Download source code from <https://github.com/DiscordGSM/DiscordGSM/releases>
3. Install Python dependencies: From the bot folder us the cmd: `pip install -r requirements.txt`
3. Install Node dependencies: From the bot folder us the cmd: `npm install -g gamedig`
3. Rename `servers_template.json` to `servers.json` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/servers.json)
4. Rename `dot_env` to `.env` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/.env)
5. Edit both files with your configurations, details about the config files are in this wiki.
4. Run the bot with command `python bot.py` or `python3 bot.py` on linux.

## Invite DiscordGSM to your server
The bot will output it's invite link to the console on startup.

`https://discord.com/api/oauth2/authorize?client_id={clientid}&permissions=93184&scope=bot`