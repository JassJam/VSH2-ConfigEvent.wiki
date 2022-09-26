## **ConfigEvent_AddSelfTFCond**

### Structure
```
"<enum>"
{
	// Apply upd
	"procedure"  "ConfigEvent_AddSelfTFCond"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"conditions"
	{
		"<enum>"
		{
			"id"		"3"
			"duration"  "2.0"
		}
		"<enum>"
		{
			"id"			"3"
			// similar to   "2.0 + (n / 1000.0) * 30.0"
			"damage_add"	"(n / 1000.0) * 30.0"
			"duration"	  "2.0"
		}
		// ...
	}
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| conditions.*.id	| Integer | Condition id |
| conditions.*.duration	| Float | Condition duration, -1.0 to set it infinitely |
| conditions.*.damage_add | Float | Duration to accumulate where 'n' is the current damage dealt by the player 'iDamage' |
