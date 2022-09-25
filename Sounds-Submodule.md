## **ConfigEvent_EmitSound**

### Structure
```
"<enum>"
{
	// emit sound
	"procedure"  "ConfigEvent_EmitSound"
	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	//"target"		"player"
	// 1 << 0 = target my team
	// 1 << 1 = target other team
	// 1 << 2 = target my minions
	// 1 << 3 = target other minions
	"flags"			"101"		// target my team and my minions only
	
	"distance"		"<800.0"	// less than 800.0 HU
	//"distance"	"800.0"		// less than 800.0 HU
	//"distance"	">800.0"	// more than 800.0 HU
	"sound"		   "..."   // path or name depending on 'type'
	"channel"		""  // SNDCHAN_VOICE = 2
	"level"			""  // SNDLEVEL_TRAFFIC = 75
	"volume"		""  // SNDVOL_NORMAL = 1.0
	"pitch"			""  // SND_CHANGEPITCH = 2 = '10'
	"origin"		""  // false, use NULL_VECTOR
	"follow"		""  // true
	"time"			"0.0"  // either delay for ambient sounds or duration for game sounds
	"filter"		 "myself"	// only emit to myself 'EmitSoundToClient'
	//"filter"		 "group"	// only emit to group of people based on distance 'EmitSound'
	//"filter"		 "all"	// emit to everyone 'EmitSoundToAll'
	"type"			  "generic"
	//"type"			"game"
	//"type"			"stop"
	//"type"			"ambient"
	//"type"			"game_ambient"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| flags			| Flags | Bitwise combined, check the structure above for more info |
| distance		| Float | Target minimum (if it starts with >) or maximum (if it starts with <) distance to play the sound |
| sound			| String | path or name depending on 'type' |
| channel		| Integer | Channel index (check SNDCHAN_ values) |
| level			| Float | Sound's volume |
| pitch			| Float | Sound's pitch |
| origin		| Boolean | True to emit the sound from the owner's location, false to emit globally |
| follow		| Boolean | True for the sound to follow the owner's, false otherwise |
| time			| Float | either delay for ambient sounds or duration for game sounds |
| filter		| String | Check the structure for more info |
| type			| String | Check the structure for more info |
