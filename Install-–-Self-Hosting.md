## Prerequisites
* [Python 3.9](https://www.python.org/downloads/)

You can install the dependencies by opening up a command prompt and type `pip install -r requirements.txt`

## Set up
1. Linux user, create a user called `discordgsm` - `adduser discordgsm`. Windows user please skip this step.
2. Download source code from <https://github.com/DiscordGSM/DiscordGSM/releases>
3. Rename `servers_template.json` to `servers.json`
4. Rename `dot_env` to `.env`
5. Edit both files with your configurations, details about the config files are in this wiki.
4. Run the bot with command `python bot.py` or `python3 bot.py` on linux.

## Invite DiscordGSM to your server
The bot will output it's invite link to the console on startup.

`https://discord.com/api/oauth2/authorize?client_id={clientid}&permissions=93184&scope=bot`