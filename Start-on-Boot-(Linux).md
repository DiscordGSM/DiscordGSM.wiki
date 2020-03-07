## 1. Crontab method

This method requires `screen` in order to run it in the background.

1. Type command `crontab -e` to edit the crontab
2. Add `@reboot screen -d -m python3 bot.py`
3. Done