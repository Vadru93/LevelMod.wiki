[[Settings and Features]] > **Game Options**

* [251x Patch](#251x-patch)
* [No BW Manual](#no-bw-manual)
* [Unlimited Tags](#unlimited-tags)
* [Tele Stance Fix](#tele_stance-fix)
* [Ped Props](#ped-props)
* [Debug Console](#debug-console)

![image](https://user-images.githubusercontent.com/13422696/232232579-ba267b3d-49f1-4571-be09-68940fd6fcdc.png)

## 251x Patch
Originally you can only get 251 tricks in 1 combo, however, the actual limit of the multiplier is 32767 (maximum 16 bit signed short value).
* **Off** (default) = Works as original
* **On** = Amount of tricks in 1 combo limited to *32767*

## No BW Manual
Sometimes when you spin 180 degree into a manual you will manual backwards and you can't turn left or right in this state.
* **Off** = Works as original
* **On** (default) = You will no longer get ```BW Manual```

## Unlimited Tags (graffiti mode)
Originally you can only get 32 tags in 1 combo in graffiti mode, however, the actual limit is 255 (Maximum value for unsigned char)
* **Off** = Works as original
* **On** (default) = Limited to *200* tags

## Tele Stance Fix
On PC Version when you use a teleport in ```Switch Stance``` you will end up in ```Regular Stance```. This behavior was fixed on the XBOX version of the game.
* **Off** = Work as original
* **On** (default) = If you enter in ```Switch``` you will exit in ```Switch``` and vice versa

## Ped Props _(move to gui options...)_
Toggles the ped props messages (only applicable in offline mode)
* **Off** = Messages won't appear on the screen
* **On** (default) = Works as original

## Debug Console _(moved? removed?)_
This enables a debug console windows to write debug info. It also enables debug version of LevelMod which may make your game run slower, only intended for development purposes.
* **Off** (default) = DebugMode *disabled* _(Recommended for optimal performance)_
* **On** = DebugMode *enabled* _(Use if crashing or other issues)_