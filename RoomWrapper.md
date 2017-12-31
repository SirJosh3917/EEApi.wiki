# RoomWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [Lobby](https://github.com/SirJosh3917/EEApi/wiki/Lobby)**

**Consider seeing [LobbyWrapper](https://github.com/SirJosh3917/EEApi/wiki/LobbyWrapper)**

## About Class

RoomWrapper is a wrapper for each room from the [/lobby](http://ee-api.lrussell.net/lobby) part of Lrussell's API.

>http://ee-api.lrussell.net/lobby

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| Name | string | The name of the room
| Id | string | The world ID of the room
| Description | string | The description of the world, set by the owner.
| Online | int? | The amount of online players in the world.
| Favourites | int? | The amount of favourites given to the world.
| Likes | int? | The amount of likes given to the world.
| NeedsKey | bool? | If you need a key to edit
| Owned | string | If it is owned by an owner, who is it? ( Blank if there is no owner, e.g. open world )
| IsFeatured | bool? | Is it in the featured list of the worlds?
| IsCampaign | bool? | Is it a campaign world?
| LobbyPreviewEnabled | bool? | If you can preview it in the lobby

