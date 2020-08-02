⚠️ It is suggested to host the DiscordGSM on [Heroku](https://github.com/DiscordGSM/DiscordGSM/wiki/Install-%E2%80%93-Deploy-to-Heroku) if you are not familiar with Docker.

## 🐳 Set up
Using discordgsm-docker image from docker hub, and set configs by [env](https://github.com/DiscordGSM/DiscordGSM/wiki/Settings-(Heroku,-Docker)) values
1. Pull the discordgsm-docker image `docker pull docker.pkg.github.com/discordgsm/discordgsm-docker/discordgsm-docker:latest`
2. Build and run `docker run -e DGSM_TOKEN=<TOKEN> -e SERVERS_JSON_URL=<JSON_URL> -t --name discordgsm-docker discordgsm-docker`
***
or, download and set up discordgsm-docker manually, and set configs by config files
1. Download discordgsm-docker **zip** from <https://github.com/DiscordGSM/DiscordGSM-Docker/releases/latest> and extract
2. Edit the configs file - [servers.json](https://github.com/DiscordGSM/DiscordGSM/wiki/Edit-servers.json) and settings.json
3. Build the discordgsm-docker image locally `docker build -t discordgsm-docker . --no-cache`
4. Create and build the discordgsm-docker image to container in detached mode `docker run -d -t --name discordgsm-docker discordgsm-docker`

## ⚙️ Manage
Some useful commands for managing discordgsm-docker container

1. Start the discordgsm-docker container `docker start discordgsm-docker`
2. Stop the discordgsm-docker container `docker stop discordgsm-docker`
3. Attach the discordgsm-docker container (Ctrl D or C to detach) `docker attach discordgsm-docker`

More useful commands -> https://github.com/DiscordGSM/DiscordGSM-Docker/blob/master/useful-commands.txt
