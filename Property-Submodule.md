## **ConfigEvent_GetProp**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_GetProp"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"<enum>"
	{
		"name"		"my_string"
		"type"		"int"
		// "size"	"4"
		// "element"	"0"
		// "element"	"@my_var"	// element is ignored when "custom" is "resource"
		// "custom"	"resource"
		// "custom"	"gamerules"
		// "custom"	"vsh2gamerules"
		// "custom"	"player"
		"prop"  	"m_iHealth"
		"datamap"   	"false" // Prop_Data
	}
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| *.type		| String | Property's data type |
| *.custom		| String | Property's target type |
| *.prop		| String | Property's name |
| *.element		| Integer/Reference | Property's Array index, if it starts with '@' then it will be treated as a reference to a temporary value in ConfigEvent |
| *.datamap		| Boolean | True if property is a datamap, false otherwise |
| *.name		| String | Output value's name |
| *.size		| Integer | Output value's size |


## **ConfigEvent_SetProp**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_SetProp"

	// depend on 	'event_type', usually 'player' for calling player, check 'vsh2hooks*.sp'
	// 'target' will assume the 'player' is an entity index
	// while 'vsh2target' will assume the 'player' is a client userid
	"vsh2target"	"player"
	// "target"	"player"

	"<enum>"
	{
		"type"		"int"
		// "size"	"4"
		// "element"	"0"
		// "element"	"@my_var"	// element is ignored when "custom" is "resource"
		// "custom"	"resource"
		// "custom"	"gamerules"
		// "custom"	"vsh2gamerules"
		// "custom"	"player"
		"prop"  	"m_iHealth"
		"datamap"   	"false" // Prop_Data
		"value"		"my_string"

		// "min"	""
		// "max"	""
	}
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| *.type		| String | Property's data type |
| *.custom		| String | Property's target type |
| *.prop		| String | Property's name |
| *.element		| Integer/Reference | Property's Array index, if it starts with '@' then it will be treated as a reference to a temporary value in ConfigEvent |
| *.datamap		| Boolean | True if property is a datamap, false otherwise |
| *.value		| String | Input value's name referening a value in ConfigEvent |
| *.size		| Integer | Output value's size |
| *.min			| Integer/Float | Input value's min for clamping |
| *.max			| Integer/Float | Input value's max for clamping |
