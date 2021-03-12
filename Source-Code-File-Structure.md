## Source
>  LevelMod source
> - [Collision.h](https://github.com/Vadru93/LevelMod/blob/master/source/Collision.h) - collision flags
> - [Commands.h](https://github.com/Vadru93/LevelMod/blob/master/source/Commands.h) - LevelMod commands
> - [Source.cpp](https://github.com/Vadru93/LevelMod/blob/master/source/Source.cpp) - Main source file (before LevelMod became open source all source was in this file, so it's kinda messy)
> - [pch.h](https://github.com/Vadru93/LevelMod/blob/master/source/pch.h)/[pch.cpp](https://github.com/Vadru93/LevelMod/blob/master/source/pch.cpp) - Precompiled header files
## Extension
>  Here you can find the files needed to write your own extension plugin
> - [Defines.h](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Defines.h)/[Defines.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Defines.cpp) - macros and debug print function
> - [Extension.h](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Extension.h)/[Extension.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Extension.cpp) - includes needed files and shows an example script
> - [Globals.h](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Globals.h)/[Globals.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Extension/Globals.cpp) - Global variables and functions
> - [Framework.h](https://github.com/Vadru93/LevelMod/blob/master/source/Extension/framework.h) - Windows include files
## Game
>  Here you can find dissambled game structures
> - [GameMode.h](https://github.com/Vadru93/LevelMod/tree/master/source/Game/GameMode.h)/[GameMode.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Game/GameMode.cpp) - GameMode structure
> - [Observe.h](https://github.com/Vadru93/LevelMod/tree/master/source/Game/Observe.h)/[Observe.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Game/Observe.cpp) - Custom Observe Mode code
> - [SkateModule.h](https://github.com/Vadru93/LevelMod/tree/master/source/Game/SkateModule.h) - SkateModule struct
> - [Skater.h](https://github.com/Vadru93/LevelMod/tree/master/source/Game/Skater.h)/[Skater.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Game/Skater.cpp) - Core Skater struct
> - [FrontEnd.h](https://github.com/Vadru93/LevelMod/tree/master/source/Game/FrontEnd.h) - menus and other GUI related
## Hook
> Here you can find bugfixes and other hooking related code
> - [Bugfixes.h](https://github.com/Vadru93/LevelMod/blob/master/source/Hook/Bugfixes.h)/[Bugfixes.cpp](https://github.com/Vadru93/LevelMod/blob/master/source/Hook/Bugfixes.cpp) - some of the bugfixes
## Input
> Here you can find code for xinput and dinput
> - [CXBOXController.h](https://github.com/Vadru93/LevelMod/tree/master/source/Input/CXBOXController.h)/[CXBOXController.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Input/CXBOXController.cpp) - XINPUT struct
> - [KeyState.h](https://github.com/Vadru93/LevelMod/tree/master/source/Input/KeyState.h)/[KeyState.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Input/KeyState.cpp) - Game keystate wrapper code
## Math
> - [Math.h](https://github.com/Vadru93/LevelMod/tree/master/source/Math/_Math.h)/[Math.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Math/math.cpp) - Math library
## Memory
> Code related to memory
> - [Memory.h](https://github.com/Vadru93/LevelMod/tree/master/source/Memory/Memory.h)/[Memory.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Memory/Memory.cpp) - in-game mallocx and freex functions
> - [String.h](https://github.com/Vadru93/LevelMod/tree/master/source/Memory/String.h)/[String.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Memory/String.cpp) - Permanent string heap handler
## Net
> Here you can find all network related code
> - [HTTPRequest.h](https://github.com/Vadru93/LevelMod/tree/master/source/Net/HTTPRequest.h) - old http request code
> - [Net.h](https://github.com/Vadru93/LevelMod/tree/master/source/Net/Net.h)/[Net.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Net/Net.cpp) - Here you can add your own custom net messages
## Objects
> Here you can find the dissambled game objects
> - [Mesh.h](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/Mesh.h)/[Mesh.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/Mesh.cpp) - Renderable mesh
> - [Model.h](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/Model.h)/[Model.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/Model.cpp) - Movable mesh container
> - [SuperSectors.h](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/SuperSectors.h)/[SuperSectors.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/SuperSectors.cpp) - Static mesh container
> - [Rail.h](https://github.com/Vadru93/LevelMod/tree/master/source/Objects/Rail.h) - RailNodes
## Physics 
> Here you can find code related to games physics
> - [Physics.h](https://github.com/Vadru93/LevelMod/tree/master/source/Physics/Physics.h)/[Physics.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Physics/Physics.cpp) - new tricks and physics bugfixes
> - [Shatter.h](https://github.com/Vadru93/LevelMod/tree/master/source/Physics/Shatter.h)/[Shatter.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Physics/Shatter.cpp) - new shatter code
## Render
> Here you can find the custom render code
> - [CustomShaders.h](https://github.com/Vadru93/LevelMod/tree/master/source/Render/CustomShaders.h)/[CustomShaders.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Render/CustomShaders.cpp) - RenderHook that apply new blendmodes, animations and shader effects
> - [shadow.h](https://github.com/Vadru93/LevelMod/tree/master/source/Render/shadow.h) - shadow rendering(currently not finished)
## RenderWare
> Here you can find code related to RenderWare engine
> - [RenderWare.h](https://github.com/Vadru93/LevelMod/tree/master/source/RenderWare/RenderWare.h) - RenderWare Engine + th3 plugins
## Script 
> Here you can find code related to Neversoft Script engine
> - [Checksum.h](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Checksum.h)/[Checksum.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Checksum.cpp) - Generate CRC32, both compile-time and runtime
> - [Node.h](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Node.h)/[Node.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Node.cpp) - Script array struct, used in NodeArray and all other scripted arrays
> - [QBKey.h](https://github.com/Vadru93/LevelMod/tree/master/source/Script/QBKey.h) - QBKeyHeader struct, each QBKey in the scripts will get generate a header at runtime
> - [Script.h](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Script.h)/[Script.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Script/Script.cpp) - QB <-> c++
## Settings
> Here you can find code related to LevelMod.ini settings
> - [IniReader.h](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/IniReader.h)/[IniReader.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/IniReader.cpp) - Read ini files
> - [IniWriter.h](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/IniWriter.h)/[IniWriter.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/IniWriter.cpp) - Write ini files
> - [Settings.h](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/Settings.h)/[Settings.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Settings/Settings.cpp) - All settings that are not applied in scripts are applied here
## Timer
> GameLogic Timer and FPS limit Timer functions
> - [Timer.h](https://github.com/Vadru93/LevelMod/tree/master/source/Timer/Timer.h)/[Timer.cpp](https://github.com/Vadru93/LevelMod/tree/master/source/Timer/Timer.cpp)
## d3d8to9
> Intercepts d3d8 calls and send them to d3d9
## zip
> zip and unzip archive