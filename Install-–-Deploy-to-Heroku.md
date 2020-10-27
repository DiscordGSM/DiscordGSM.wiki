Heroku is a cloud platform that lets users build, deliver, monitor, and scale apps. You can host DiscordGSM - Heroku Version on heroku for free with 500 free hours. If you want to host it 24/7, you can add a credit card on heroku (free) and heroku will give you 450 more free hours to you. It is suggested to create a new heroku account for each bot because each app does count the free hours, it may exceed the quota easily if you host multiple bots on one account.

### 1. Create a new heroku account (Recommmanded, Optional)
Sign up for free and experience Heroku today: <https://signup.heroku.com/login>

### 2. Generate a bot token from Discord Developer Portal
Discord Developer Portal: https://discordapp.com/developers/applications/

[Tutorial] How to Get a Discord Bot Token: https://www.writebots.com/discord-bot-token/

### 3. Deploy the app
Choose a branch to deploy
| Branch | Heroku Deploy  | Note |
| ------ | -------------- | ---- |
| DiscordGSM#master | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy) | Latest (May unstable) |
| DiscordGSM v1.8.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/DiscordGSM/DiscordGSM/tree/v1.8.0) | Stable (Recommended) |

then, input the `App name` and `Config Vars` and `Deploy app`. (You can update the Config Vars later, no worries)

### 4. View the app webpage
On the heroku panel, click `Open app` button and the top-right corner.

You will see a webpage like this.

![discordgsm heroku](https://cdn.discordapp.com/attachments/681291898031177729/769494805876047902/2020-10-24_1.png)

There is a debug table in the middle. If both `SERVERS_JSON` and `DGSM_TOKEN` are `✔️`, it means your bot is working!

If `SERVERS_JSON` is `❌`, it is most likely there is a JSON syntax error on the JSON data.

If `DGSM_TOKEN` is `❌`, it means the bot token is invalid.

### 5. Invite the bot
Invite the bot by clicking the `Invite to server` button
