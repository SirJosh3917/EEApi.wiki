# LobbyWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [Lobby](https://github.com/SirJosh3917/EEApi/wiki/Lobby)**

**Consider seeing [RoomWrapper](https://github.com/SirJosh3917/EEApi/wiki/RoomWrapper)**

## About Class

LobbyWrapper gets it's information from the [/lobby](http://ee-api.lrussell.net/lobby) part of Lrussell's API.

>http://ee-api.lrussell.net/lobby

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| rooms | RoomWrapper[] | Returns an array of the rooms that are online, from order of most online to least online, then A-Z.