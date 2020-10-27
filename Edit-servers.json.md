Formatting the JSON is hard for newbies, if you are not familiar with JSON format yet, it is suggested to use a JSON editor to edit the JSON to keep the syntax correct. Online JSON Editor: <https://jsoneditoronline.org/>

### Servers JSON Notes
| Field | Required | Notes |
| ----- | -------- | ----- |
|`type`|✔️|type of query method, currently support `SourceQuery` and `UT3Query` and `GamedigQuery`|
|`game`|✔️|name of the game, it can be any string. If `type` is `GamedigQuery`, it must match the GameDig Type ID|
|`addr`|✔️|game server IP address or domain name|
|`port`|✔️|game server query port|
|`channel`|✔️|channel id - the channel that displays the server embed, can be obtained by right-clicking on the channel and clicking `Copy ID`|
|`image_url`|Optional|image URL - the thumbnail of the discord embed|
|`custom`|Optional|custom message - the custom message on the discord embed|
|`country`|Optional|country tag - the country displayed on the discord embed, it will be auto-detected if the country is null or blank|
|`color`|Optional|color hex value - the color on the discord embed. Example: `#ffff00`|

### Example:
```json
[
    {
        "type": "SourceQuery",
        "game": "Team Fortress 2",
        "addr": "123.456.789.0",
        "port": 27010,
        "channel": 680969817200656387,
        "color": "#ffff00"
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
