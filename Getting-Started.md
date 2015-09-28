Under Hardly.Library.Sql is
 - DBSchema.txt
 - SAMPLE_Place_in_bin_dir-UidAndPwd.txt


** Installing MySql **
 - Open Solution Explorer
 - Select Hardly.Library.Sql
 - Right click references -> Manage NuGet packages
 - Install MySql.Data

**DBSchema.txt**

Use this to create your tables in MySql.



**SAMPLE_Place_in_bin_dir-UidAndPwd.txt**

Edit this as appropriate for your MySql connection.  Put a copy in the bin directory of your main application (e.g. TwitchChatBotConsole\TwitchChatBotConsole\bin\Debug\UidAndPwd.txt).

**Data Requirements**
In order to start the Twitch bot, you must at least have entries in the following tables... in the following order:
 - twitch_users: 1 row... Add your bot and channel (could be the same). (ID must == Twitch API ID.. see https://api.twitch.tv/kraken/users/hardlysober)
 - twitch_bots: 1 row... Add your bot.
 - twitch_channel: 1 row... Add your channel.
 - twitch_channel_point_scale (not sure if it'll crash without this..): 1+ rows... Add at least one unit type, I think value == 1 has to be defined...
 - twitch_connection: 1 row... Add bot+channel.

