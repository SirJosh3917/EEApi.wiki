# BuildWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [World](https://github.com/SirJosh3917/EEApi/wiki/World)**

## About Class

WorldWrapper gets it's information from the [/world/](http://ee-api.lrussell.net/world/) part of Lrussell's API.

>http://ee-api.lrussell.net/world/

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| Id | string | The Id of the world
| Name | string | The name of the world set by the owner
| Owner | string | The owner of the world
| WorldDescription | string | The description of the world set by the owner
| BackgroundColor | string | The background color of the world
| IsFeatured | bool? | Is it in the featured list/tab of EE?
| Width | int? | How wide is it, in blocks
| Height | int? | How high is it, in blocks
| Type | string | What type of world is it? ( e.g. Small, Medium, Large, Huge, Wide, e.t.c )
| HideLobby | bool? | If it is hidden from the lobby
| Visible | bool? | If it is visible in the player's profile
| Plays | int? | How many plays it has
| Likes | int? | How many likes it has
| Favorites | int? | How many favorites it has
| Crew | string | The crew that it belongs to
| Status | string | The status of the world, related to crew: WIP? OPEN? RELEASED?
| ZombieLimit | int? | The maximum amount of zombies allowed
| CurseLimit | int? | The maximum amount of curses allowed