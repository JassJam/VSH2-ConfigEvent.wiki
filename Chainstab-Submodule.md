## **ConfigEvent_ChainStab_Reset**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_ChainStab_Reset"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |


## **ConfigEvent_ChainStab_Stabbed**

### Structure
```
"<enum>"
{
	// Apply upd
	"procedure"  "ConfigEvent_ChainStab_Stabbed"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |