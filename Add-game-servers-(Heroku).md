Since Heroku has an ephemeral filesystem, and the dyno will restart every day, any changes on the servers.json will cause data loss on the Heroku system. Therefore, DiscordGSM reads the `SERVERS_JSON_URL` env value and download the servers.json on every startup.

1. Create a file calls `servers.json`
2. Edit the `servers.json`
3. Upload `servers.json` to discord or somewhere else
4. Add/Edit the Config Vars on Heroku Panel
5. Restart the worker