# The Get Class

The Get Class is unique. It's the main entry point, and only thing you should be using in EEApi. Everything else is irrelevant.

## ChugMode

>`EEApi.Get.ChugMode;`

Purpose: ChugMode automatically de-nullifies any variables before they're passed onto you. This could be useful if you're too lazy to properly check for errors.

## WrapperUpToDate

>`EEApi.Get.WrapperUpToDate(out error);`

Purpose: Returns if the Wrapper is up to date and compatible with the current version of EE Api. Consider not using the API if it's not compatible with the latest Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| bool? | WrapperUpToDate | (out IsError error)

## APIRequestsMade

>`EEApi.Get.APIRequestsMade;`

Purpose: Tells you how many HTTP requests you've made to Lrussell's EEApi.

## Build

>`EEApi.Get.Build();`

Purpose: Returns to you a [Build (consider seeing Build)](https://github.com/SirJosh3917/EEApi/wiki/Build) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Build | Build | ()

## Online

>`EEApi.Get.Online();`

Purpose: Returns to you an [Online (consider seeing Online)](https://github.com/SirJosh3917/EEApi/wiki/Online) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Online | Online | ()

## Game

>`EEApi.Get.Game();`

Purpose: Returns to you a [Game (consider seeing Game)](https://github.com/SirJosh3917/EEApi/wiki/Game) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Game | Game | ()

## PlayerByUsername

>`EEApi.Get.PlayerByUsername("lrussell887");`

Purpose: Returns to you a [Player (consider seeing Player)](https://github.com/SirJosh3917/EEApi/wiki/Player) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Player | PlayerByUsername | (string Username)

## PlayerByUserId

>`EEApi.Get.PlayerByUserId("simple1376194136189x3");`

Purpose: Returns to you a [Player (consider seeing Player)](https://github.com/SirJosh3917/EEApi/wiki/Player) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Player | PlayerByUserId | (string UserId)

## Lobby

>`EEApi.Get.Lobby()`

Purpose: Returns to you a [Lobby (consider seeing Lobby)](https://github.com/SirJosh3917/EEApi/wiki/Lobby) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Lobby | Lobby | ()

## Friends

>`EEApi.Get.Friends();`

Purpose: Returns to you a [Friends (consider seeing Friends)](https://github.com/SirJosh3917/EEApi/wiki/Friends) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| Friends | Friends | ()

## World

>`EEApi.Get.World("PWOmega");`

Purpose: Returns to you a [World (consider seeing World)](https://github.com/SirJosh3917/EEApi/wiki/World) by requesting it from Lrussell's EEApi.

| Returns | Function Name | Parameters
| --- | --- | ---
| World | World | (string WorldId)