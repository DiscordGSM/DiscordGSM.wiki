⚠️ It is suggested to host the DiscordGSM on [Heroku](https://github.com/DiscordGSM/DiscordGSM/wiki/Install-%E2%80%93-Deploy-to-Heroku) if you are not familiar with Docker.

## Set up
1. Pull the discordgsm-docker image `docker pull docker.pkg.github.com/discordgsm/discordgsm-docker/discordgsm-docker:latest`
2. Build and run `docker run -e DGSM_TOKEN=<TOKEN> -e SERVERS_JSON_URL=<JSON_URL> -t --name discordgsm-docker discordgsm-docker`

## Manage
Some useful commands for managing discordgsm-docker image

1. Start the discordgsm-docker container `docker start discordgsm-docker`
2. Stop the discordgsm-docker container `docker stop discordgsm-docker`
3. Attach the discordgsm-docker container (Ctrl D or C to detach) `docker attach discordgsm-docker`
