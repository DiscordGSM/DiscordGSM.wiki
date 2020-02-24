## 1. Deploy DiscordGSM to Heroku
| Branch | Heroku Deploy  | Notes |
| ------ | -------------- | ----- |
| DiscordGSM#master | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy) | latest but not guarantee stable |
| DiscordGSM v1.1.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/BattlefieldDuck/DiscordGSM/tree/v1.1.0) | Fix permission issue and some errors
| DiscordGSM v1.0.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/BattlefieldDuck/DiscordGSM/tree/v1.0.0) | First release

## 2. Invite DiscordGSM to your server
#### Method 1:
Get the invite link from <https://discordapp.com/developers/applications/> with permission `268954704`
#### Method 2 ( Recommended ):
1. Click `Run console`

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/run-console.png)

2. Enter command `python3 getbotinvitelink.py` and click `Run`

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/heroku-command.png)

3. Copy the bot invite link and invite it to your server

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/invite-link.png)

## 3. Start DiscordGSM
1. Click Configure Dynos
    
    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/conf-dyno.png)
    
2. Turn the worker on

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/worker.png)
    
3. DiscordGSM is now online 🥰
