[[Settings and Features]] > **Graphics Options**

* [Buffering](#buffering)
* [MSAA Level](#msaa-level)
* [Windowed](#windowed)
* [Texture Filtering](#texture-filtering)
* [V-Sync](#v-sync)
* [FPS Lock](#fps-lock)
* [Stutter fix](#stutter-fix)

![232232878-0265cfca-8705-4305-9d92-b3243a65bc10](https://user-images.githubusercontent.com/13422696/232305897-10e69326-8a05-44bf-8f8e-336e23320fc1.png)

## Buffering
Changes the backbuffer count. Disables screen tearing at the cost of input lag. In terms of lag, 3x is better than 2x, but worse than 1x. Read more on Wikipedia: [Multiple buffering](https://en.wikipedia.org/wiki/Multiple_buffering)
* [0] **Off (default) = One buffer is used**
* [1] Double = Two buffers are used
* [2] Triple = Three screen buffers are used

## MSAA Level
**Changes the level of anti aliasing**
* **0** = _**Disabled**_(_May greatly improve performance_)
* **1** = **Automatically decide**_(Recommended)_
* **2** = **2x** AA
* **4** = **4x** AA
* **8** = **8x** AA
* **16** = **16x** AA
* Default: **1**

## Windowed
Allows to run the game in a windows. Also available via Alt+Enter hotkey.
* **Off (default?) = Fullscreen mode**
* On = Windowed mode

## Texture Filtering _(what method is used here? elaborate)_
Toggle texture mipmaps and bilinear filtering, helps to smooth texture flickering in the distance, especially with high res texture mods. Original game doesn't generate mipmaps at all. Recommended to use with anisotropic setting maximized.
* Off = Mipmaps Disabled, nearest neighbour filtering (Try if you have problem with blurry textures or lag issues)
* On = Mipmaps enabled, bilinear filtering (Recommended for improved visuals)
_Requires restart_

## V-Sync
**sync rendering to your screens refresh rate**
* **On** = VSync **Enabled**_(Recommended if you see tearing or are using **Sleep** method in **Fix Stuttering**)_
* **Off** = _**VSync disabled**_
* Default: **Off**

## FPS Lock
Allows to lock FPS to a custom value.
* Default: 60

## Stutter fix
The original game uses imprecise time calculations, causing a small stutter every 2 seconds or so. This setting tries to fix stuttering by changing the mainloop timer. Different approaches may have different effect on CPU and gameplay.
* **0** = **_Work as original_**_(not recommended)_
* **1** (default) = **Exact** - will use timer loop to get exactly 60 fps(_May sometimes drop **slightly** below 60_)
* **2** = **Hybrid** - will use hybrid between loop and sleep(_May be slow on some hardware, if you go debugmode and see ”use exact” in console then use **Exact** or **Sleep**_)
* **3** = **Sleep** - will use estimated sleep to get ~63 fps(_may drop to way below 60 if you loose focus in windowed mode, if it’s an issue use **Exact** or **Hybrid**, it’s highly recommended to enable **VSync** if using this method_)