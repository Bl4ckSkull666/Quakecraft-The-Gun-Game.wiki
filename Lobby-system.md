Since version 3.4.3 the Lobby system was changed.

### Now you can create where ever you want a Sign:
Type quake in line 1, in line 3 you enter the arena name. That's all. The Signs will be update automatic to the language of the player when it is configurated. Every player see it in the own language now.

### How to work Lobby Spawn now?
You can set now how much spawn points you want. Players will be teleport random to the Lobby Spawn's.

### How to add a spawn?
Place on the position where you want to add a Lobby Spawn point and type /quake addlobbyspawn.

### How can i delete a spawn point?
Type first /quake listlobbyspawn, now you see a list of the spawn points. To go to it you can click on the message or type /quake listlobbyspawn (id). To Remove it now type /quake removelobbyspawn (id). Repeat the step if you want to remove more. 

### Which variables i can use in Sign template?
There are the follow varables available:
* [NAME] - Displayed name of the Arena
* [DISPLAYNAME] - The Display name of the Arena ( Map name )
* [MINPLAYERS] - Minimum player that needed to start the Arena.
* [MAXPLAYERS] - Maximum Players allowed in the Arena.
* [PLAYERS] - Current players in Arena.
* [STATUS] - Status of the Arena, means InGame, Wait for Players, in Startup and more.
* [TYPE] - Type of Arena ( Solo/Team )

### Where i found the Sign templates?
You find it in the language files in quake/languages/*.yml
` lobby-signs:`
`   arena-status:`
`     waiting: '&2Wait 4 Players'`
`     starting: '&aTick Tack'`
`     ingame: '&9in Fight'`
`   waiting:`
`     1: '&b[DISPLAYNAME]'`
`     2: '&9~~~~=[[TYPE]]=~~~~'`
`     3: '&2Needs [MINPLAYERS] Users'`
`     4: '&2to begin'`
`   starting:`
`     1: '&3[DISPLAYNAME]'`
`     2: '&9~~~~=[[TYPE]]=~~~~'`
`     3: '&k&cM&r &aStarts soon! &k&cM'`
`     4: '&a[PLAYERS] &8of &c[MAXPLAYERS]'`
`   ingame:`
`     1: '&3[DISPLAYNAME]'`
`     2: '&9~~~~=[[TYPE]]=~~~~'`
`     3: ''`
`     4: '&l&cIn Fight'`