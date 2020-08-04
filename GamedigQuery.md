**GamedigQuery** supports lots of game servers. See full list: <https://github.com/sonicsnes/node-gamedig>

For self-hosted users, you are required to install Gamedig in order to use **GamedigQuery**.

To set up the Gamedig, you should :
1. Install node and npm that should be in the same package (depending on your OS https://nodejs.org/en/download/ or `sudo apt-get install nodejs npm`)
2. Install Gamedig with npm command: `npm install -g gamedig` (the `-g` is important !)

servers.json example:
```json
[
    {
        "type": "GamedigQuery",
        "game": "csgo",
        "addr": "123.123.123.123",
        "port": 27015,
        "channel": 684963178756702229
    }
]
```

⚠️ Please make sure the `"game"` field must match with the GameDig Type ID