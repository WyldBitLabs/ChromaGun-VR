# ChromaGun VR

Free, unofficial OpenXR mod for the original [ChromaGun on Steam](https://store.steampowered.com/app/408650/ChromaGun/) · Public beta **0.1.2** · [Deutsch](README.de.md)

**[Download ChromaGunVR-0.1.2.zip](https://github.com/WyldBitLabs/ChromaGun-VR/releases/download/v0.1.2/ChromaGunVR-0.1.2.zip)** · [Release notes](https://github.com/WyldBitLabs/ChromaGun-VR/releases/tag/v0.1.2) · [Installation](#installation) · [Controls](#controls) · [VR settings](#vr-settings)

Paint a wall and a matching droid will drift towards it. In VR you can keep the ChromaGun trained on the next wall while you turn your head to watch the droid move. Try red and then blue on the same panel to make violet.

| Paint a droid | Red + blue = violet | Adjust your grip |
|:---:|:---:|:---:|
| [![A red shot hits a floating droid in front of colorful walls](https://github.com/WyldBitLabs/ChromaGun-VR/raw/7e1b67f86213a88658df1f130560a7b2e7075b6f/hands.png)](hands.png) | [![A blue droid turns violet after a red shot](https://github.com/WyldBitLabs/ChromaGun-VR/raw/7e1b67f86213a88658df1f130560a7b2e7075b6f/mixing.png)](mixing.png) | [![Hand size and left-hand angles](settings.png)](settings.png) |

*In-game VR views captured with simulated controllers and brightened for desktop viewing.*

## Installation

You need the Windows version of the original game, an OpenXR headset and two motion controllers. The game is 32-bit and uses Direct3D 11. The ZIP includes the x86 loader and VR bridge.

1. Close the game. In your Steam Library, right-click **ChromaGun → Manage → Browse local files**.
2. On a clean installation, extract the **contents** of [ChromaGunVR-0.1.2.zip](https://github.com/WyldBitLabs/ChromaGun-VR/releases/download/v0.1.2/ChromaGunVR-0.1.2.zip) next to `chromagun.exe`. You should see `BepInEx` and `winhttp.dll` beside the game. GitHub’s *Source code* archives contain the guides and screenshots.
3. Connect the headset and both controllers, click **Play** in Steam and keep the game window focused. No launch options are needed. Face forward and click both sticks together to recenter.
4. Point at the menu text and pull the right trigger. Walk up to the gun to pick it up. Color selection becomes available as you progress.

<details>
<summary>Already using BepInEx or another mod?</summary>

Keep your existing files. If you have BepInEx 5 x86, copy the folder `BepInEx\plugins\ChromaGunVR` to the corresponding location and check these three entries in `BepInEx\config\BepInEx.cfg`. The usual BepInEx entry point can cause a startup crash in this game. Check compatibility with your other plugins before changing their shared loader.

```ini
[Preloader.Entrypoint]
Assembly = Assembly-CSharp.dll
Type = InitApplication
Method = Awake
```

</details>

## Controls

| Touch-style controller | Action |
|---|---|
| Left stick / left trigger | Walk relative to your view / hold to slow down |
| Right stick | Turn in 30° steps by default, or use smooth turning |
| Right hand / right trigger | Aim / fire or select a menu item |
| **B** / **X** / **Y** | **Red** / **blue** / **yellow** |
| Right grip | Cycle colors |
| A | Jump or confirm a menu selection |
| Left grip | Pause or resume |
| Y while paused | Open VR Settings |
| Both stick clicks | Recenter |
| B in a menu | Go back |

## VR settings

Press **left grip → Y** in a chamber. Use the right trigger to change a value. Hold **X** to preview the game or **Y** to preview the menu. Release to keep adjusting.

- **Hands** adjusts hand size independently of the gun. The default is 120%. The left hand follows the controller grip. Adjust pitch, yaw and roll in 3° steps.
- **Gun** adjusts weapon size, grip offset, aiming beam and turning. **Pointer** adjusts the beam color, thickness, dot size and tilt.
- **Camera** controls world scale, height, distance and walking speed. **Display** controls quality, resolution per eye, menu size and distance.
- **System** controls VR startup, screen mode and image orientation. Changes save automatically to `BepInEx\config\ChromaGunVR.json`.

**Troubleshooting.** F8 recenters. F9 stops VR or retries the connection. F2 flips the menu vertically, F3 flips the entire VR image and F4 toggles screen mode. For desktop play, turn off **Start in VR**. To remove the mod, close the game and move `BepInEx\plugins\ChromaGunVR` outside the game folder. Keep shared loader files if you use other mods.

## Compatibility and feedback

Tested on Quest 3 with Virtual Desktop and VDXR, Steam build 16657653. All 57 campaign scenes use the same shooting controller. A full VR playthrough and the community editor remain unverified. Please [report issues](https://github.com/WyldBitLabs/ChromaGun-VR/issues) with your headset, OpenXR runtime and chapter.

**[ChromaGun 2: Dye Hard](https://store.steampowered.com/app/2982340/ChromaGun_2_Dye_Hard/)** also works in VR using a separate UEVR profile. This download is for the first game only.

## Credits

ChromaGun is by Pixel Maniacs. Thanks to King-EJ for the [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) and Astien for the OpenXR bridge. The ZIP includes [BepInEx](https://github.com/BepInEx/BepInEx) 5.4.23.5 x86, HarmonyX and Unity Doorstop. Keep all included licenses. Free, non-commercial use only.
