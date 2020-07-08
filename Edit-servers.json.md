servers.json example:
```json
[
    {
        "type": "SourceQuery",
        "game": "Counter-Strike 1.6",
        "addr": "189.1.173.200",
        "port": 27872,
        "channel": 680969817200656387,
        "image_url": "https://uploaddeimagens.com.br/images/002/755/150/thumb/counter_strike_by_masonium-d6uk0hs.png?1594174331",
        "custom": "Entre neste servidor agora!"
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
`type`: (Required) type of query method, currently support `SourceQuery`and `UT3Query` and `GamedigQuery`.

`game`: (Required) name of the game, it can be any string. If `type` is `GamedigQuery`, it must match the GameDig Type ID.

`addr`: (Required) game server ip address or domain name

`port`: (Required) game server query port

`channel`: (Required) channel id - the channel that displays the server embed, can be obtained by right-clicking on the channel and clicking "Copy ID".

`image_url`: (Optional) image url - the thumbnail of the discord embed

`custom`: (Optional) custom message - the custom message on the discord embed

`country`: (Optional) country tag - the country displayed on the discord embed, it will be auto-detected if the country is null or blank