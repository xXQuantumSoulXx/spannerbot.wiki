# Shell Acess Installation Guide
***

The installation guide covers all concepts on installing the bot.

If you have a VPS, dedicated server or almost anything with shell access, this is for you
We recommend running spanner as its standalone user. However, your user account or a root user account is still good enough.

## Platforms
Spanner has not been tested on the platforms below but is expected to run properly and functionally on the platforms below
| Platform            | Can run? | Notes                      |
|---------------------|:--------:|----------------------------|
| Debian 8            |     ⚠    | Untested. But may not work |
| Debian 9            |     ✅    | Untested. But should work  |
| Debian 10           |     ✅    | Untested. But should work  |
| Ubuntu 18.xx        |     ✅    | Untested. But should work  |
| Ubuntu 19.xx        |     ✅    | Untested. But should work  |
| CentOS 6            |     ⚠    | Untested. But may not work |
| CentOS 7            |     ✅    | Untested. But should work  |
| CentOS 8            |     ✅    | Untested. But should work  |
| Windows Server 2016 |     ✅    |                            |
| Windows 10          |     ✅    |                            |

## Prerequisites
Spanner is a performance, customisation and universal bot. It can run on many different platforms.

* Node.JS 10 +
* NPM 6+ (comes bundled with node usually)
* wget
* tar

## Install
1. Make `spanner` user
3. `mkdir` the folder /spanner/bot and `cd` into it
2. Download the bot from our CDN.
3. Extract files into the folder
4. Edit the `license.txt` file to include your license key
6. Edit the `config.json` file to suit your needs (token, embed footer etc.)
7. Edit the `sql.json` file to include mysql database credentials
8. Run the `database.sql` script on your mysql database
9. Run the bot using the correct startup file (startup.bat or startup.sh)

## Daemonising

We will daemonise using systemd.
1. Make a file called `spannerbot.service` in `/etc/systemd/system`
2. Insert the contents below into your `spannerbot.service`
<pre><code>
[Unit]
Description=The last discord bot you need... for cheap... and that's a great price!
After=network.target

[Service]
Type=simple
# Another Type: forking
User=spanner
WorkingDirectory=/spanner/bot
ExecStart=node /spanner/bot/index.js
Restart=on-failure
# Other restart options: always, on-abort, etc

[Install]
WantedBy=multi-user.target
<code></pre>