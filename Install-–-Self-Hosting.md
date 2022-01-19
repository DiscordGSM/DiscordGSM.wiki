## Prerequisites
* [Python 3.8 or newer](https://www.python.org/downloads/)
* [NodeJS 16 or newer](https://nodejs.org/en/)

## Setup Windows
1. Download source code from <https://github.com/DiscordGSM/DiscordGSM/releases> and extract it.
2. Install Python dependencies: From the bot folder us the cmd: `pip install -r requirements.txt`
3. Install Node dependencies: From the bot folder us the cmd: `npm install -g gamedig`
4. Rename `servers_template.json` to `servers.json` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/servers.json)
5. Rename `dot_env` to `.env` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/.env)
6. Edit both files with your configurations, details about the config files are in this wiki.
7. Run the bot with command `python bot.py`

## Setup Linux (Ubuntu 20.04 is recommended)
0. Connect as root.
1. Update Linux and cleanup previous node.
```
apt update -y && apt upgrade -y && apt dist-upgrade -y
apt remove --purge nodejs npm
apt clean
apt autoclean
apt install -f
apt autoremove
```
2. Install Python3-Pip and NodeJS 17 and gamedig:
```
apt install software-properties-common -y
curl -sL https://deb.nodesource.com/setup_17.x | bash -
apt install -y nodejs
node -v
npm install gamedig -g
apt install python3-pip -y
```
3. Create a user called discordgsm and switch to that user:
```
adduser discordgsm
su - discordgsm
```
4. Download source code from <https://github.com/DiscordGSM/DiscordGSM/releases>:
```
git clone https://github.com/DiscordGSM/DiscordGSM.git
cd DiscordGSM
```
5. Install Python dependencies:
```
python3 -m pip install -r requirements.txt
```
7. Rename `servers_template.json` to `servers.json` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/servers.json)
8. Rename `dot_env` to `.env` and [configure it](https://github.com/DiscordGSM/DiscordGSM/wiki/.env)
9. Edit both files with your configurations, details about the config files are in this wiki.
10. Run the bot with command `python bot.py` or `python3 bot.py` on linux to test it.

**Type exit to logout of the discordgsm user session to return to root**

11. Create a service to run the bot automatically on boot and auto-restart it.
```
nano /etc/systemd/system/discordgsm.service
```
11.1 Paste the following content and save:
```
[Unit]
Description=DiscordGSM
After=network.service

[Service]
Type=simple
WorkingDirectory=/home/discordgsm/DiscordGSM
ExecStart=sh /home/discordgsm/DiscordGSM/bot.sh
User=discordgsm
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```
11.2 Reload the service daemon:
```
systemctl daemon-reload
```
11.3 Enable your service:
```
systemctl enable discordgsm.service
```
11.4 Start your service:
```
systemctl start discordgsm.service
```
11.5 Check that it works:
```
systemctl status discordgsm.service
```
11.6 Monitor your service with:
```
journalctl -u discordgsm.service -f
```

# Invite DiscordGSM to your server
The bot will output it's invite link to the console on manual startup.

```
https://discord.com/api/oauth2/authorize?client_id={clientid}&permissions=93184&scope=bot
```