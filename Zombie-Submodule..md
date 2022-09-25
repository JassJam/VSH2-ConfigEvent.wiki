## **ConfigEvent_SummonZombie**

### Structure
```
"<enum>"
{
	"procedure"	 "ConfigEvent_SummonZombie"
	"vsh2target"	 "player"
	"minion can execute"	"false"	// allow mininos to execute weapons
	"max players"	 "3"
	"vampire"		 "10.0"	// steal 1/10 of victim's health on attack
	"weak"			 "3.0"	// reduce  damage by 1/3
	"slay"			"true"  // slay when the owner dies
	"no boss"		"true"  // dont summon as minion if the player was previously a boss
	"delay"			"0.1"	// spawn minion after 'delay' seconds
	"spawn"		 	"false" // true to teleport directly to spawn
	"info"
	{
		"<enum>"
		{
			"class"	 	"soldier"
			"health"	"450.0"
			"model"	 	"models/freak_fortress_2/seeman/seeldier_v0.mdl"
			"text"  	"You are now %N's minion! Attack the other team."
			"classname"  	"tf_weapon_bottle"
			"attributes" 	"68 ; -1"
			"index"	 	"191"
			"ammo"		"-9"
			"clip"		"-9"
			"particle"	""
			"offset"	"0.0"
		}
	}
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| vsh2target/target	| String | Target from string |
| minion can execute	| Booelan | Whether the minions should receive ConfigEvent's callbacks |
| max players		| Float | Max players to spawn as minions |
| vampire		| Float | Steal hp by this value (damage/value) |
| weak			| Float | Reduce damage by this value (damage/value) |
| slay			| Boolean | Slay the minion when the owner dies |
| no boss		| Boolean | Dont summon as minion if the player was previously a boss |
| delay			| Float | Spawn minion after 'delay' seconds |
| spawn			| Boolean | Teleport directly to spawn |
|  |  |  |
| info.*.class		| String | Name of class |
| info.*.health		| Integer | Base HP value |
| info.*.model		| String | Path to the model (Must be precached, use ConfigEvent_Download procedure)  |
| info.*.text		| String | Text to print when spawning the minion, the first '%N' indicates owner's name |
| info.*.classname	| String | Weapon's classname to spawn |
| info.*.attributes	| String | Weapon's attributes to spawn with |
| info.*.index		| Integer | Weapon's ID to spawn |
| info.*.ammo		| Integer | Weapon's ammoto spawn with |
| info.*.clip		| Integer | Weapon's clip to spawn with |
| info.*.particle	| String | Particle's name to spawn |
| info.*.offset		| Float | Particle's Z offset to spawn at |
