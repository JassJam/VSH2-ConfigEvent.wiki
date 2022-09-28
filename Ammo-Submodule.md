## **ConfigEvent_AddClip**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_AddClip"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"
	
	"amount"	""
	"max"		""
	"slot"		""
	"duration"	""
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| amount		| Integer | Amount of ammo to add to the clip |
| max			| Integer | Amount of ammo to reset if the ammo has been exceeded after the timer end |
| slot			| Integer | Target  weapon slot |
| duration		| Float | Reset timer, negative value indicates the timer won't be set |


## **ConfigEvent_AddAmmo**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_AddAmmo"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"
	
	"amount"	""
	"slot"		""
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| amount		| Integer | Amount of ammo to add to the ammo |
| slot			| Integer | Target  weapon slot |


## **ConfigEvent_SetClipEnergy**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_SetClipEnergy"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"amount"	""
	"max"		""
	"slot"		""
	"duration"	""
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| amount		| Integer | Amount of ammo to add to the energy charge |
| max			| Integer | Amount of ammo to reset if the ammo has been exceeded after the timer end |
| slot			| Integer | Target  weapon slot |
| duration		| Float | Reset timer, negative value indicates the timer won't be set |
