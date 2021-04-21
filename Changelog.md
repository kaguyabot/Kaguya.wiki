## Changelog, beginning from V4.0

Version 4.5.2
+ Embeds return to all logs. No more pings!
+ Fixed a bug with the voice state logger where duplicate logs would be sent if users muted/deafened/unmuted/undeafened inside of a voice channel.

Version 4.5.1
+ Added a description to $notifs

Version 4.5
+ $notifs - Robust configuration of level commands in servers
+ Removed some excess emojis in command responses
+ `$clear @user` is now valid
+ Fixed a bug with `$prefix` not saving the new value
+ `$clear` without a number parameter is now valid
+ `$leaderboard` no longer shows users that have no mutual servers with the bot
+ Fixed bugs related to `$help` - if you deleted the $help response message, errors would sometimes be thrown
+ Fixed a bug with the `$vote` cooldown counting in the wrong direction
+ Added bot uptime to `$stats`
+ `$poll` module added
+ `$autorole` module added
+ `$inrole` module added
+ Server logs now tag users instead of writing out the ID and the name as separate text fields

Version 4.4.1
+ Added the `$togglelevels` command. This command allows server administrators to disable or re-enable all level notifications in the server.

Version 4.4
+ Fixed bug with `$log -reset` not working
+ Fixed extra emojis appearing in some embeds
+ Fixed bug with upvote rewards not being delivered to users
+ Added `$stats` and `$stats -u`
+ Fixed issue with level up notifications being delivered less often than they should
+ Server Exp level up notifications are now live. (Option to disable coming soon)

Version 4.3
+ Fixed an issue with the exp formula where users with 64 exp would not be level 1 (this was the intended behavior and has now been fixed). User levels are now off by about 0.1, not anything noticeable.
+ Fixed a bug where some music embeds would not be automatically deleted after being sent.
+ New command: `$loop` - allows users to repeat songs immediately after the currently playing song.
+ New command: `$shuffle` - Allows anyone to shuffle the queue at any time.
+ Fixed a bug where the music player would error out after being force disconnected from a voice channel and being re-added back in.
+ Fixed a bug where the music player would error out if it was actively playing and was kicked from a Discord server simultaneously, then readded back into the same server without the bot being restarted.
+ Implemented greeting service. `greeting -setmsg`, `greeting -setchannel`, `greeting -clearmsg`, `greeting -toggle`, and `greeting -view`
+ Fixed lots of bugs related to the `$textchannel` commands.
+ Fixed a bug where the "Percent to next level" calculation was incorrect in `$profile` and other parts of the program that use this stat.
+ The calculation of a user's global experience rank has been made significantly faster.
+ Added additional information to most `$role` commands relevant to the Discord error "403: Forbidden".

Version 4.2.1
+ Premium role handler now checks for expired premium subscribers
+ Top.gg stats updater fix

Version 4.2

+ Fixed leaderboard bugs.
+ Added -serverexp, -coins tags to leaderboard
+ Improved design of each leaderboard
+ Ensured accuracy of automated word filtering
+ Implemented reminder service
+ Those who upvote are now properly reminded when they are eligible to vote again
+ Implemented top.gg automated stats updater
+ Implemented automated un-doing of temporary admin actions (such as temp-mutes, temp-bans)
+ Implemented automated role handler for premium users in the Kaguya Support discord

Version 4.1
+ Changed all occurrences of "points" to "coins"
+ Added `$leaderboard` - shows point, fish, and exp leaderboards

Version 4.0.2
+ Fixed various bugs relating to the antiraid service and antiraid commands.

Version 4.0.1
+ Fixed bug with $log - it would be completely empty instead of showing what logtypes were available, if none were set
+ Fixed issue with `$nsfw -toggle` not having a description
+ Added `$math`
+ Fixed $nsfw "request entity too large" error
+ Added `$premium`
+ Fixed bug with `$profile` taking a long time to load
+ Fixed bug with server experience ranks being inaccurate
+ Fixed bug with `$antiraid -setmsg` counting some words as profanities when they were not.
- Removed `$betaejection` (owner only)
- Removed `$reawaken` (owner only)
+ Fixed issue with `$fish` displaying an inaccurate fish level
