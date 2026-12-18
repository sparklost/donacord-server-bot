# donacord-server-bot
An extension for [donacord](https://github.com/sparklost/donacord) discord TUI client, that implements bot used in [Donacord server](https://discord.gg/judQSxw5K2).  
This extension is intended **for bots only**.  


## Features
- "Thank you item" - user receives [item] when someone thanks to them. Items can be [eaten/drank] or gifted.
- Custom status (rotating)
- Show system stats
- Show battery info (in termux only)
- Ping
- Admin: start/stop ssh server over TOR hidden service and show address
- Admin: start/stop ssh server over ngrok and show address


## Installing
See [official extensions documentation](https://github.com/sparklost/donacord/blob/main/docs/extensions.md#installing-extensions) for installing instructions.
Available options:
- Git clone into `Extensions` directory located in donacord config directory.
- Run `donacord -i https://github.com/sparklost/donacord-bot`
- Or use donacord client-side command `install_extension sparklost/donacord-bot`  

To use postgresql in termux, first install `postgresql`, `cmake` and `clang`. Then install this extension.  
If running on termux, and get error `No module named _sysconfigdata__linux_arm-linux-androideabi` then run `patch_sysconfigdata.sh` script.


## Configuration
Edit `commands.json` to add commands, but it wont do anything on its own.  
After updating `commands.json` run bot inside donacord, and run `bot_register_commands`. It will register new and update old commands one-by-one. Check log for any issues.  
Note that there is a limit of 200 command registrations per day.  

### Settings options
- `ext_donacord_server_bot_guild_id = None`  
- `ext_donacord_server_bot_admin_id = None`  
- `ext_donacord_server_bot_alerts_channel_id = None`
- `ext_donacord_server_bot_status_text = None`
- `ext_donacord_server_bot_status_interval = 5`
- `ext_donacord_server_bot_help_trigger = "!help"`
- `ext_donacord_server_bot_help_text = "Placeholder Help Text"`
- `ext_donacord_server_bot_thankyou = True`  
- `ext_donacord_server_bot_thankyou_noun = mooncake`
- `ext_donacord_server_bot_thankyou_verb = ate`
- `ext_donacord_server_bot_thankyou_cooldown = 15`  
- `ext_donacord_server_bot_db_postgresql_host = None`  
- `ext_donacord_server_bot_db_postgresql_user = "user"`  
- `ext_donacord_server_bot_db_postgresql_password = "password"`  
- `ext_donacord_server_bot_db_dir_path = None`  


## Disclaimer
This extension is usable only by bots which should not be breaking any ToS, but here's a warning anyway:  
> [!WARNING]
> Using third-party client is against Discord's Terms of Service and may cause your account to be banned!  
> **Use donacord and/or this extension at your own risk!**  
> If this extension is modified, it may be used for harmful or unintended purposes.  
> **The developer is not responsible for any misuse or for actions taken by users.**  
