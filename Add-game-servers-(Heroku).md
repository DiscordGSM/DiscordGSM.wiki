> ⚠️ not applicable >= v1.8.0 

Since Heroku has an ephemeral filesystem, and the dyno will restart every day, any changes on the servers.json will cause data loss on the Heroku system. Therefore, DiscordGSM reads the `SERVERS_JSON_URL` env value and download the servers.json on every startup.

1. Create a file calls `servers.json` on your own computer
2. Edit servers.json. See: [Edit servers.json](https://github.com/BattlefieldDuck/DiscordGSM/wiki/Edit-servers.json)
3. Upload the `servers.json` to discord and copy the link by right click on the blue text.

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/uploadserversjson.png)

4. On Heroku panel, go to `Settings` -> `Reveal Config Vars`, add/edit `SERVERS_JSON_URL` and paste the servers.json link. (Click the 🖊️pen to edit)

    ![screenshot](https://github.com/BattlefieldDuck/DiscordGSM/raw/master/images/configvars.png)

5. Done