## settings.json configuration.

| Field | Notes |
| ----- | ----- |
|`token`|Discord Bot Token. Get one by creating a bot from the [Discord Developers Portal](https://discord.com/developers/applications).|
|`prefix`|Discord command prefix.|
|`role_id`|The Id of the Discord role that can manage the bot.|
|`image_url`|The url of the thumbnail used in the embed message posted by the bot.|
|`refreshrate`|How often in seconds does the bot refresh the servers information. Do not go under 60 or you will be throttled by the Discord API.|
|`presence_type`|Bot Presence Type : 1 = display number of servers, 2 = display total players/total maxplayers, 3 = display each server one by one.|
|`presence_rate`|Bot Presence Refresh Rate in minutes.|
|`fieldname`|Fields to translate the text of the embed messages.|

### settings.json example:
```json
{
    "token": "p7qxemfFKH2WBFYxCrPba_INVALID_TOKEN_EZ4KoZmDQXbw7dRPQZ2nw7",
    "prefix": "!",
    "role_id": 123456789012345678,
    "image_url": "",
    "refreshrate": 60,
    "presence_type": 3,
    "presence_rate": 5,
    "fieldname": {
        "status": "Status",
        "address": "Address",
        "port": "Port",
        "game": "Game",
        "currentmap": "Current Map",
        "players": "Players",
        "country": "Location"
    }
}
```

