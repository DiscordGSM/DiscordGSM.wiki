## Self Hosting
I would prefer you to not host DiscordGSM by yourself, as there are some configurations to do. If you still want to proceed, follow the steps.

## Prerequisites
* Python 3 - Python 3.6.10 is preferred

## Dependencies
1. discord.py - `python3 -m pip install discord.py`
2. requests - `python3 -m pip install requests`

You can install the dependencies by opening up a command prompt and type `pip install -r requirements.txt`

## Set up
1. Download source code from <https://github.com/BattlefieldDuck/DiscordGSM/releases>
2. Edit `bot.py`, change `TOKEN = os.environ["TOKEN"]` to `TOKEN = '<your_bot_token>'`. You can get `<your_bot_token>` on https://discordapp.com/developers/applications/
3. Run the bot with command `python3 bot.py`

## Invite DiscordGSM to your server
Get the invite link from <https://discordapp.com/developers/applications/> with permission `268954704`
Example: `https://discordapp.com/api/oauth2/authorize?client_id=<clientid>&permissions=268954704&scope=bot`