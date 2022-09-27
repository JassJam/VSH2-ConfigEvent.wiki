## **ConfigEvent_GiveRage**

### Structure
```
"<enum>"
{
	// apply screen shake to targets
	"procedure"  "ConfigEvent_GiveRage"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"damage"    "200"   // can be negative
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| damage		| Integer | Rage damage to add/substract from the target |


## **ConfigEvent_ViewRage**

### Structure
```
"<enum>"
{
	// apply screen shake to targets
	"procedure"  "ConfigEvent_ViewRage"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"string"    "Boss Rage: %f"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| string		| String | Format string to display to target with first argument being rage value as a float |
