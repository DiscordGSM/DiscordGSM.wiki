| Branch | Heroku Deploy  | Notes |
| ------ | -------------- | ----- |
| DiscordGSM#master | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy) | latest unstable version |
| DiscordGSM v1.1.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/BattlefieldDuck/DiscordGSM/tree/v1.1.0) | Fix permission issue and some errors
| DiscordGSM v1.0.0 | [![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/BattlefieldDuck/DiscordGSM/tree/v1.0.0) | First release

### After Deploy
1. Click Configure Dynos
    
    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/conf-dyno.png)
    
2. Turn the worker on

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/worker.png)
    
3. DiscordGSM is now online

### Invite DiscordGSM to your server
Link: ```https://discordapp.com/api/oauth2/authorize?client_id=<client_id>&permissions=268954704&scope=bot```

`<client_id>` can be founded in <https://discordapp.com/developers/applications/>