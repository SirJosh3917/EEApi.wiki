# FriendWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [Friends](https://github.com/SirJosh3917/EEApi/wiki/Friends)**

**Consider seeing [FriendsWrapper](https://github.com/SirJosh3917/EEApi/wiki/FriendsWrapper)**

## About Class

Friend Wrapper is the class used for every friend of the bot from the [/friends](http://ee-api.lrussell.net/friends) part of Lrussell's API.

>http://ee-api.lrussell.net/friends

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| Name | string | Username of the friend
| IsOnline | bool? | Boolean to determine if the friend is online
| WorldId | string | String of the WorldId that the player is currently in; null if none.
| WorldName | string | String of the name of the World that the player is currently in; null if none.
| Smiley | int | Integer representing the smiley they're currently wearing.
| LastLogin | string | String representing the last time the player logged in.
| GoldBorder | bool | Boolean to determine if they have a golden border.