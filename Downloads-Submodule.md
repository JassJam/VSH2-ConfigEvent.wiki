## **ConfigEvent_Download**

### Structure
```
"<enum>"
{
	"procedure"  "ConfigEvent_Download"

	// 'AddFileToDownloadsTable'
	"downloads"
	{
		"<enum>"	"...."
	}

	// 'PrecacheSound' + 'AddFileToDownloadsTable'
	"sounds"
	{
	}

	// 'AddFileToDownloadsTable'(.vtf) + 'AddFileToDownloadsTable'(.vmt)
	"materials"
	{
	}

	// 'PrecacheModel' + 'AddFileToDownloadsTable'(.mdl, ".dx8.vtx, ".dx9.vtx, sw.vtx, .vvd, .phy)
	"models"
	{
	}
}
```
#### Arguments
| Key  | Type | Description |
| - | - | - |
| downloads.*		| String | Files to add to download's table |
| sounds.*		| String | Files to add to sound's precache + download's table |
| materials.*		| String | Files to add to download's table with materials (the input value must not contains any extension) |
| models.*		| String | Files to add to download's table for models (the input value must not contains any extension)  |