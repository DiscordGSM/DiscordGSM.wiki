Heroku is a cloud platform that lets users build, deliver, monitor and scale apps

## 1. Deploy DiscordGSM to Heroku
| Branch | Heroku Deploy  | Note |
| ------ | -------------- | ---- |
| DiscordGSM#master | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy) | Latest |
| DiscordGSM v1.6.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/DiscordGSM/DiscordGSM/tree/v1.6.0) | Stable (Recommended) |

## 2. Invite DiscordGSM to your server
    ⚠️ If you don't grant the bot with permission `268954704`, the bot will not fully functional and not working is expected.

#### Method 1:
Get the invite link from <https://discordapp.com/developers/applications/> with permission `268954704`
#### Method 2:
1. Click `Run console`

    ![screenshot](https://github.com/DiscordGSM/DiscordGSM/raw/master/images/run-console.png)

2. Enter command `python3 getbotinvitelink.py` and click `Run`

    ![screenshot](https://github.com/DiscordGSM/DiscordGSM/raw/master/images/heroku-command.png)

3. Copy the bot invite link and invite it to your server

    ![screenshot](https://github.com/DiscordGSM/DiscordGSM/raw/master/images/invite-link.png)

## 3. Start DiscordGSM
1. Click Configure Dynos
    
    ![screenshot](https://github.com/DiscordGSM/DiscordGSM/raw/master/images/conf-dyno.png)
    
2. Turn the worker on

    ![screenshot](https://github.com/DiscordGSM/DiscordGSM/raw/master/images/worker.png)
    
3. DiscordGSM is now online 🥰

## 4. Add game servers
See: https://github.com/DiscordGSM/DiscordGSM/wiki/Add-game-servers-(Heroku)
