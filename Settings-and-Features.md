# Table of content
1. **[LevelMod Settings](#levelmod-settings-menu)**
2. **[Host Options](#host-options)**
3. **[Levels](#levels)**
4. **[Other Features](#other-features)**

# LevelMod Settings Menu
![LevelMod Settings Menu](https://github.com/Vadru93/LevelMod/blob/master/levelmod_settingsmenu.png)

**This contains most of the settings related to the mod**

The original(unpatched) option will be shown in _**bold-italic**_
* [Game Options](#game-options)
* [GUI Options](#gui-options)
* [Graphics Options](#gfx-options)(Currently only changable in ini file)
* [Control Options](#control-options)


## Game Options
* [251x Patch](#251x-patch)
* [No BW Manual](#no-bw-manual)
* [Unlimited Tags](#unlimited-tags)
* [Tele Stance Fix](#tele_stance-fix)
* [Ped Props](#ped-props)
* [Debug Console](#debug-console)


### 251x Patch
**Originally you can only get 251 tricks in 1 combo, however the actual limit of the multiplier is 32767(Maximum 16 bit signed short value).**
* **Off** = **_Work as original_**
* **On** = Amount of tricks in 1 combo limited to **32767**
* Default: **Off**

### No BW Manual
**Sometimes when you spin 180 degree into a manual you will manual backwards, and while this happens you can't turn left or right.**
* **Off** = **_Work as original_**
* **On** = You will no longer get **BW Manual**
* Default: **On**

###  Unlimited Tags
**Originally you can only get 32 tags in 1 combo in grafitti mode, however the actual limit is 255(Maximum value for unsigned char)**
* **Off** = **_Work as original_**
* **On** = Limited to **200** tags
* Default: **On**

### Tele Stance Fix
**On PC Version when you use a teleport in **Switch Stance** you will end up in **Regular Stance**, this was fixed on the XBOX version of the game**
* **Off** = **_Work as original_**
* **On** = If you enter in **Switch** you will end up in **Switch** and vice versa
* Default: **On**

### Ped Props
**Toggle the ped props messages(Only applicable in offline mode)**
* **Off** = Messages **Disabled**
* **On** = **_Work as original_**
* Default: **On**

### Debug Console
**This enables a debug console to write debug info, it also enables debug version of LevelMod which may make your game run slower**
* **Off** = DebugMode **disabled** _(Recommended for optimal performance)_
* **On** = DebugMode **enabled** _(Use if crashing or other issues)_
* Default: **Off**


## GUI Options
* [Extra Messages](#extra-messages)
* [Show HUD](#show-hud)
* [Player Names](#player-names)
* [New Net Menu](#new-net-menu)
* [GrafCounter](#grafcounter)

### Extra Messages
**Toggle Messages when doing extra tricks**
* **Off** = **_Work as original_**
* **On** = Messages **Disabled**
* Default: **Off**

### Show HUD
**Toggle HUD(Only part of it)**
* **Off** = part of hud **invisible**
* **On** = **_Work as original_**
* Default: **On**

### Player Names
**Toggle player names(This is only the nametag over the players)**
* **Off** = Player Names **invisible**
* **On** = **_Work as original_**
* Default: **On**

### New Net Menu
**Toggle the new net menu(_accesable online by pressing esc_)**
* **Off** = _**Work as original**_
* **On** = New Net Menu **Enabled**
* Default: **On**

### GrafCounter
**Toggle a UI showing number of tags in your combo(Only visible in grafitti mode)**
* **Off** = Counter **Disabled**
* **On** = Counter **Enabled**
* Default: **On**

_For more options see [Tag counter options menu](#tag-counter-options)_

## GFX Options
* [Buffering](#buffering)
* [MSAA Level](#msaa-level)
* [Texture Filtering](#texture-filtering)
* [Fix Stuttering](#fix-stuttering)

### Buffering
**Changes the backbuffer count**
* **0** = _**Single buffering**_
* **1** = **Double** buffering
* **2** = **Tripple** buffering
* Default: **1**

### MSAA Level
**Changes the level of anti aliasing**
* **0** = _**Disabled**_(_May greatly improve performance_)
* **1** = **Automatically decide**_(Recommended)_
* **2** = **2x** AA
* **4** = **4x** AA
* **8** = **8x** AA
* **16** = **16x** AA
* Default: **1**

### Texture Filtering
**Toggle texture mipmaps**
* **Off** = **_Mipmaps Disabled_**_(Try if you have problem with blurry textures or lag issues)_
* **On** = Mipmaps **Enabled** _(Recommended for improved visual)_
* Default: **On**

### Enable VSync
**sync rendering to your screens refresh rate**
* **On** = VSync **Enabled**_(Recommended if you see tearing or are using **Sleep** method in **Fix Stuttering**)_
* **Off** = _**VSync disabled**_
* Default: **Off**

### Fix Stuttering
**Tries to fix stuttering by changing mainloop timer**
* **0** = **_Work as original_**_(not recommended)_
* **1** = **Exact** - will use timer loop to get exactly 60 fps(_May sometimes drop **slightly** below 60_)
* **2** = **Hybrid** - will use hybrid between loop and sleep(_May be slow on some hardware, if you go debugmode and see ”use exact” in console then use **Exact** or **Sleep**_)
* **3** = **Sleep** - will use estimated sleep to get ~63 fps(_may drop to way below 60 if you loose focus in windowed mode, if it’s an issue use **Exact** or **Hybrid**, it’s highly recommended to enable **VSync** if using this method_)
* Default: **1**


## Control Options
* [Air](#air)
* [Wall](#wall)
