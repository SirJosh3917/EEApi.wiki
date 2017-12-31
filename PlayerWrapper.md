# PlayerWrapper

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

**Consider seeing [Player](https://github.com/SirJosh3917/EEApi/wiki/Player)**

**Consider seeing [PlayerWrapper.World](https://github.com/SirJosh3917/EEApi/wiki/PlayerWrapper.World)**

## About Class

PlayerWrapper gets it's information from the [/player/](http://ee-api.lrussell.net/player/) part of Lrussell's API.

>http://ee-api.lrussell.net/player/

PlayerWrapper also has a class inside of it: PlayerWrapper.World

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| WorldsHave | PlayerWrapper.World[] | The worlds the player has
| Name | string | The name of the player
| Id | string | The ID of the player
| MaximumEnergy | int? | The maximum amount of energy the player can have at any moment
| CurrentEnergy | int? | The amount of energy the player has currently
| Gems | int? | The amount of gems the player currently has
| LastLogin | DateTime | The last time the player has logged into EE
| LastMagicCoin | string | The last time the player has collected a magic coin
| RegistrationDate | DateTime | When the user registered their account
| LoginStreak | int? | How many days the user has logged in a row
| TotalItems | int? | The total amount of items that player has bought
| Smiley | int? | The smiley the player was last seen wearing, or is currently wearing.
| Timezone | int? | The timzone the player is in in integer form.
| Visible | bool? | If the player's profile is visible
| Banned | bool? | If the player is permanently banned 
| TempBanned | bool? | If the player is temporarily banned
| HasBeta | bool? | If the player has beta
| IsGold | bool? | If the player is a gold member
| IsModerator | bool? | If the player is a moderator
| IsAdministrator | bool? | if the player is an administrator
| Worlds | Dictionary<string, string> | The worlds in JSON form

### PlayerWrapper.World

**Inherits [Wrapper](https://github.com/SirJosh3917/EEApi/wiki/Meet-the-Wrappers)**

| Properties | Class Type | Purpose |
|:---------- |:----------:| -------:|
| WorldId | string | The WorldId of the world.
| WorldName | string | The name of the world in question.