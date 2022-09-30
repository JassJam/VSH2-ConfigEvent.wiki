## **ConfigEvent_AirBlast**

### Structure
```
"<enum>"
{
	// Apply upd
	"procedure"  "ConfigEvent_AirBlast"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"cooldown"	"2.0"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| cooldown		| Float | Airblast cooldown duration |


## **ConfigEvent_AirBlast_HUD**

### Structure
```
"<enum>"
{
	// Apply upd
	"procedure"  "ConfigEvent_AirBlast_HUD"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"string"	"Cooldown: %fs"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| string		| String | Airblast hud text to display when the cooldown is on, float value is for seconds remaining for cooldown |