Redeploy DiscordGSM to Heroku

### Steps
1. Backup your `DGSM_TOKEN` and `SERVERS_JSON` env values
2. Delete your old DiscordGSM app on Heroku
3. Click the **Deploy to Heroku** button on ([Deploy-to-Heroku](https://github.com/DiscordGSM/DiscordGSM/wiki/Install-%E2%80%93-Deploy-to-Heroku))
4. Fill the `DGSM_TOKEN` and `SERVERS_JSON` fields
5. Click **Deploy app** and wait
6. Done

### For <v1.8.0 upgrade to >=v1.8.0
`SERVER_JSON_URL` env has changed to `SERVER_JSON`, you can paste the JSON data directly instead of a link anymore.
