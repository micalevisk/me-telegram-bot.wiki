# me-telegram-bot wiki

## running
```bash
pip3 install pipenv
pipenv run python setup.py
```

## available commands
> only you can use these commands

| command | description | where |
|:-------|-------------|-------|
| `!ping` | to check if the client is running. It will delete the message itself | any chat |
| `!tags`  | to list all _hashtags_ found on the chat | _Saved Messages_ chat |
| `!admins` | to mention all chat admins | group or supergroup chats |
| `!as <url> <text>` | emulate the <kbd>ctrl + k</kbd> shortcut | any chat |
| `!help` | to list all available commands | _Saved Messages_ chat |
| `!rm <number-of-messages>` | remove my last _number-of-messages_ messages | any chat |
| `!t <emote-name>` | to send a Twitch emote sticker (using [twitch_stickers](https://t.me/addstickers/twitch_stickers) package); the available `emot-name` are the keys in `stickers_file_id.ini` file | any chat |
