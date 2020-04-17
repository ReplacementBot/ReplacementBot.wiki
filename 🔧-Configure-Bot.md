## 🔑 Bot Token

In order to run a bot, a bot token is required. You can acquire it form [Discord Developer Platform](https://discordapp.com/developers/applications). In your environmental variables setup:

`REPLACEMENT_BOT_TOKEN` = your token

Guide: How to setup Environmental Variables in [Windows 10](https://superuser.com/questions/949560/how-do-i-set-system-environment-variables-in-windows-10) | [MacOS](https://medium.com/@himanshuagarwal1395/setting-up-environment-variables-in-macos-sierra-f5978369b255)

## 🌐 Environmental Variable Config
If using the config file is not possible you can paste JSON intro Environmental Variables:

`REPLACEMENT_BOT_CONFIG` = JSON config

## 🗂️ config.json 
Optionally you can create JSON file 'config/config.json'
You can any values that you like if you don't put value the default value will be used.

`botOwners` [ Array<[Snowflake](https://discordapp.com/developers/docs/reference#snowflakes)> ]

Default: @MrBartusek ID

List of users with special permission only trusted people.

<!---->

`prefix` [ String ]

Default: `r!`

A prefix that needed to be written before every command `r!help`

<!---->

`daySwitchHour` [ Time (hh:mm) ]

Default: `16:00`

A time that bot will fetch replacements for next day <br>
Monday 15:59 - Fetch for Monday<br>
Monday 16:00 - Fetch for Thursday<br>

<!---->

`replacementsFilter` [ RegExp ]

Default: `(.*?)` (match all)

RegExp that all replacement's description will be passed through. If it won't match this replacement won't be shown. Useful for replacements sources that show multiple classes

<!---->

`replacementsChannel.updateCron` [ Cron ]

Default: `0,30 * * * *`

Cron Expression when replacements channels will be updated

<!---->

`replacementsChannel.topicEmoji` [ String ]

Default: `🗓️`

Text that replacement's channel must match to be updated (preferably emoji)

<!---->

`fetcher.name` [ String ]

Default: `dummyFetcher`

Name of the fetcher file that will be used

<!---->

`fetcher.config` [ Object ]

Default: `{}`

Configuration of the fetcher

