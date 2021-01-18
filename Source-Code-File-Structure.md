## Source
>  LevelMod source
> - Collision - collision flags
> - Commands - LevelMod commands
> - Source - Main source file (before LevelMod became open source all source was in this file, so it's kinda messy)
> - pch - Precompiled header files
## Extension
>  Here you can find the files needed to write your own extension plugin
> - Defines - macros
> . Extension - includes needed files and shows an example script
> - Globals - Global variables and functions
> - Framework - Windows include files
## Game
>  Here you can find dissambled game structures
> - GameMode - GameMode structure
> - Observe - Custom Observe Mode code
> - SkateModule - SkateModule struct
> - Skater - Core Skater struct
## Hook
> Here you can find bugfixes and other hooking related code
> - bugfixes - some of the bugfixes
## Input
> Here you can find code for xinput and dinput
> - CXBOXControler - XINPUT struct
> - KeyState - Game keystate wrapper code
## Math
> - Math - Math library
## Memory
> Code related to memory
> - Memory - in-game mallocx and freex functions
> - String - Permanent string heap handler
## Net
> Here you can find all network related code
> - HTTPRequest - old http request code
> - Net - Here you can add your own custom net messages
## Objects
> Here you can find the dissambled game objects
> - Mesh - Renderable mesh
> - Model - Movable mesh container
> - SuperSector Static mesh container
> - Rail - RailNodes
## Physics
> - Here you can find code related to games physics
> - Physics - new tricks and physics bugfixes
> - Shatter - new shatter code
## Render
> Here you can find the custom render code
> - CustomShaders - RenderHook that apply new blendmodes, animations and shader effects
> - shadow - shadow rendering(currently not finished)
## Script
> Here you can find code related to Neversoft Script engine
> - Checksum - Generate CRC32, both compile-time and runtime
> - Node - Script array struct, used in NodeArray and all other scripted arrays
> - QBKey - QBKeyHeader struct, each QBKey in the scripts will get generate a header at runtime
> - Script - QB <-> c++
## Settings
> Here you can find code related to LevelMod.ini settings
> - IniReader - Read ini files
> - IniWriter - Write ini files
> - Settings - All settings that are not applied in scripts are applied here
## d3d8to9
> Intercepts d3d8 calls and send them to d3d9
## zip
> zip and unzip and archive