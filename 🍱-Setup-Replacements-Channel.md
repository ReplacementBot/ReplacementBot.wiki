![Replacements Channel](https://i.imgur.com/bRYNJbh.png)

Replacements channel is the main feature of ReplacementBot. With this guide, you can easily change any of your text channels to one automatically updated. Every 30 minutes that channel will be updated with the replacements. And if they change, a message will be re-sent to ping you!

## Setup of the channel
Making one of these channels in your server is very easy. Create an empty text channel where the only bot can type and, insert `[RPL-BOT]` to the topic of this channel.

## Requirements for the channel
In order for the bot to update channel it needs to::
* Contain `[RPL-BOT]` tag in topic
* Allow bot for managing this channel.
* Don't contain any messages that are not created by a bot.

## Verify setup
![Verify command](https://i.imgur.com/zLpchtz.png)

You can type `r!verify` command to verify if your channel is correctly configurated. The command can return a couple of different results:

**:tada: Your server is properly configured**

You did everything correctly, the channel will be updated every 30 minutes!

**No valid channels found**

Bot searched all channels on this guild and didn't found any channel which has bot tag.

**One semi-valid channel found**

Bot found one channel, with tag but, it isn't [suitable](#Requirements-for-the-channel) for replacements.

**Found multiple channels**

Bot found more than a channel with the specified tag. Only one is allowed per guild!