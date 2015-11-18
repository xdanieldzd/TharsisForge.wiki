## Settings
|Offset|Data Type|Description|
|---|---|---|
|0x0000|Struct|[File header; "MOR4OPTI"](CommonStructs#file-header)|
|0x0080|Byte[4]|Chunk signature "OPTI"|
|0x0084|Byte|SE volume|
|0x0085|Byte|BGM volume|
|0x0086|Byte|Message speed|
|0x0087|Byte|Battle speed|
|0x0088|Byte|Auto map|
|0x0089|Byte|BGM test unlock|
|0x008A|Byte|Difficulty|
|0x008B|Byte|Camera left/right|
|0x008C|Byte|Camera up/down|
|0x008D|Byte|Unknown; always 0x00?|
|0x008E|Uint16|Unknown; always 0x0000?|
|||**0x90 bytes**|

* Valid values for **SE volume** and **BGM volume** are: _0 (Mute)_, _1 (Low)_, _2 (Mid)_ and _3 (Max)_.
* Valid values for **Message speed** are: _0 (No Wait)_, _1 (Fast)_, _2 (Normal)_ and _3 (Slow)_.
* Valid values for **Battle speed** are: _0 (Wait)_, _1 (Fast)_, _2 (Normal)_ and _3 (Slow)_.
* Valid values for **Auto map** are: _0 (Off)_ and _1 (On)_.
* Valid values for **BGM test unlock** are: _0 (Locked)_ and _1 (Unlocked)_.
* Valid values for **Difficulty** are: _0 (Normal)_ and _1 (Casual)_.
* Valid values for **Camera left/right** and **Camera up/down** are: _0 (Normal)_ and _1 (Reverse)_.
