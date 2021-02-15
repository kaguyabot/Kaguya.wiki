## Changelog, beginning from V4.0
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
