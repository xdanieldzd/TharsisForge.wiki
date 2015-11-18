**Tharsis Forge** is a save data editor for _Etrian Odyssey IV: Legends of the Titan_ by Atlus for Nintendo 3DS. It is written in C# and based on the .NET Framework.

## Common Structures

### File Header
|Offset|Data Type|Description|
|---|---|---|
|0x00|Byte[8]|File signature|
|0x08|Uint32|Unknown; always 0x00000001|
|0x0C|Uint32|Chunk size|
|0x10|Struct|Last modified timestamp|
|0x1C|Byte[98]|Unknown; always all zero?|
|||**0x80 bytes**|

* **File signature** is always either _MOR4GAME_, _MOR4GILD_, _MOR4MAPA_ or _MOR4OPTI_, in ASCII.
* **Chunk size** is the size of the data following the header, in bytes.
* The **last modified timestamp** format is shown below.

### Timestamp
|Offset|Data Type|Description|
|---|---|---|
|0x00|Uint16|Year|
|0x02|Uint16|Unknown; always 0x0000?|
|0x04|Byte|Month|
|0x05|Byte|Day|
|0x06|Byte|Unknown|
|0x07|Byte|Hour|
|0x08|Byte|Minute|
|0x09|Byte|Second|
|0x0A|Byte|Unknown|
|0x0B|Byte|Unknown|
|||**0x0C bytes**|

## File Formats
|File|Description|
|---|---|
|[mori4game.sav](Mori4game)|Main Game Data|
|[mori4gamebk.sav](Mori4game)|Main Game Data (backup)|
|[mori4gdcard.sav](Mori4gdcard)|Guild Card Data (optional)|
|[mori4map.sav](Mori4map)|Map Data|
|[mori4option.sav](Mori4option)|Settings|
