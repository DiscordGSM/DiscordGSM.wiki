## Method 1 - Edit servers.json directly ( Not applicable with Heroku )
1. Edit servers.json manually. See: [Edit servers.json](https://github.com/BattlefieldDuck/DiscordGSM/wiki/Edit-servers.json)
2. Restart the bot

## Method 2 - By upload servers.json ( Not applicable with Heroku )
1. Type `!getserversjson`, and download servers.json

2. Edit servers.json manually. See: [Edit servers.json](https://github.com/BattlefieldDuck/DiscordGSM/wiki/Edit-servers.json)

3. Upload the servers.json to discord and copy the link by right click.

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/uploadserversjson.png)

4. Type `!setserversjson <url>`, `<url>` is the link that you just copied

5. Refresh server list by `!serversrefresh` command

## Method 3 - By commands ( Not applicable with Heroku )
1. Create channel - `server-list`

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/server-list.png)

2. add servers by `!serveradd` command, channel id can be get by `Copy ID`

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/copy-id.png)

    Usage: ```!serveradd <type> <game> <addr> <port> <channel>```

    Example: ```!serveradd "SourceQuery" "Team Fortress 2" "123.456.789.0" 27015 680901361659150526```

3. Refresh server list by `!serversrefresh` command