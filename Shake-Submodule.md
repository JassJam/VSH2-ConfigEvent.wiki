## **ConfigEvent_ScreenShake**

### Structure
```
"<enum>"
{
	// apply screen shake to targets
	"procedure"  "ConfigEvent_ScreenShake"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"amplitude"	"6.0"
	"frequency"	"1.0"
	"duration"  	"5.0"
	"radius"	"600.0"
	"sound"		""
	"air"		"true" 
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| amplitude		| Flags | Shake's amplitude |
| frequency		| Float | Shake's frequency |
| duration		| Float | Shake's duration |
| radius		| Float | Shake's range |
| sound			| String | Shake's sound to emit |
| air			| Boolean | True to shake the players that are in the air aswell |


## **ConfigEvent_AreaScreenShake**

### Structure
```
"<enum>"
{
	// apply screen shake to targets
	"procedure"  "ConfigEvent_AreaScreenShake"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"amplitude"	"6.0"
	"frequency"	"1.0"
	"duration"  	"5.0"
	"radius"	"600.0"
	"sound"		""
	"air"		"true" 
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| amplitude		| Flags | Shake's amplitude |
| frequency		| Float | Shake's frequency |
| duration		| Float | Shake's duration |
| radius		| Float | Shake's range |
| sound			| String | Shake's sound to emit |
| air			| Boolean | True to shake the players that are in the air aswell |

