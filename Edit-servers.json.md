servers.json example:
```json
[
    {
        "type": "SourceQuery",
        "game": "Team Fortress 2",
        "addr": "123.456.789.0",
        "port": 27010,
        "channel": 680969817200656387
    },
    {
        "type": "SourceQuery",
        "game": "My baby game",
        "addr": "my.domain.com",
        "port": 27010,
        "channel": 680969817200656387,
        "country": "HK"
    },
    {
        "type": "SourceQuery",
        "game": "Team Fortress 2",
        "addr": "123.456.789.0",
        "port": 27015,
        "channel": 680969817200656387,
        "image_url": "https://github.com/DiscordGSM/DiscordGSM/blob/master/images/discordgsm.png?raw=true",
        "custom": "Join this server now! Free VIP!"
    },
    {
        "type": "UT3Query",
        "game": "Micecraft: Pocket Edition",
        "addr": "123.456.789.0",
        "port": 19132,
        "channel": 680969817200656387
    },
    {
        "type": "GamedigQuery",
        "game": "csgo",
        "addr": "123.456.789.0",
        "port": 27015,
        "channel": 680969817200656387
    }
]
```
#### Fields
`type`: type of query method, currently support `SourceQuery`and `UT3Query` only.

`game`: name of the game, it can be any string

`addr`: game server ip address or domain name

`port`: game server query port

`channel`: channel id - the channel that displays the server embed, channel id can be got by `Copy ID`

`image_url`: image url (Optional) - the thumbnail of the discord embed

`custom`: custom message (Optional) - the custom message on the discord embed

`country`: country tag (Optional | Generate Automatically) - the country displayed on the discord embed