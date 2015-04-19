Storing results and statistics is all handled via a REST API to the [MGXRace
website](https://github.com/MGXRace/website). Below details the interactions
between the gameserver and the webserver.

## Game Init
RS_AuthMap - GET api/maps/{b64map}
When a game starts, the gameserver requests the map id, best race time, and
best race checkpoints from the database. If the map does not exist in the
database, the webserver should create it.

## Game Events

### Player enters
RS_QueryPlayer - PATCH api/players/{b64player}/?mid={mappk}
When a player enters the game with a valid mm_session (e.g. player is logged
in to warsow.net), the gameserver requests the player and their best race for
the current map from the database. If the player does not exist, the webserver
should create it (thus PATCH not GET).

### Player userinfo change
RS_AuthNick - GET api/players/?simplified={b64simplified}
When a player changes his nickname or otherwise causes a userinfo change, the
gameserver checks that the simplified username belongs to the current player.

### Player exits
RS_ReportPlayer - PATCH api/players/{b64player}
When a player disconnects, the gameserver updates the player's `playtime` and
`races` values.

### Race finished
RS_ReportRace - PUT api/races/{mappk}.{playerpk}
When a player makes a personal record, the gameserver sends the new race and
checkpoints to the webserver. The webserver should archive the previous record
(if it exists) and save the new race and checkpoints. If this is a world record,
the webserver should clear the map oneliner.

## Player Commands

### Oneliner
RS_ReportOneLiner - PATCH api/maps/{b64map}
If the player executing the command has the current world record, the gameserver
requests to update the map with the new oneliner message.

### Callvote randmap
RS_QueryRandmap - GET api/maps/?rand&tags={b64tags}
The gameserver fetches a random list of maps with the given tag set and chooses
the first valid result for a callvote.

### Maplist
RS_QueryRandmap - GET api/maps/?page={page}&tags={b64tags}
The gameserver fetches the given page of maps matching the tag set.

### Top / Topold / TopAll
RS_QueryTop - GET api/top/?map={b64map}&page={page}
RS_QueryTop - GET api/topold/?map={b64map}&page={page}
RS_QueryTop - GET api/topall/?map={b64map}&page={page}
The gameserver fetches the top records for a given map

### protectednick
RS_ReportNick - PATCH api/players/{pk}
The gameserver updates the players protected nickname

### admin tag
RS_ReportMap - PATCH api/maps/{b64map}
The gameserver should update tags on the map

## Post Game
RS_ReportMap - PATCH api/maps/{b64map}
When the game ends update the map's `playtime` and `races` values.

RS_ReportPlayer - GATCH api/players/{b64player}
For every player on the server, update their playtime and races