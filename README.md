# OriBFLocal8

Play Ori and the Blind Forest: Definitive Edition together on one PC, with up to eight local players. The mod is designed for couch co-op with a shared camera and a single campaign.

**Preview 5 is an early test build.** Back up your saves or start a separate test run. Progress through the entire story, advanced abilities and all controller combinations still needs testing.

[Download the preview](https://github.com/RaulSB-code/OriBFLocal8/releases) · [Nexus Mods](https://www.nexusmods.com/oriandtheblindforest/mods/28) · [Report a bug](https://github.com/RaulSB-code/OriBFLocal8/issues)

[Gameplay and menu screenshots](https://www.nexusmods.com/oriandtheblindforest/mods/28?tab=images)

## What it adds

- Dynamic shared camera, individual Ori colors and native-style health and energy HUDs.
- Controllers and three customizable shared-keyboard layouts.
- Separate skill-tree choices and points for each player, with markers in the original tree.
- Shared pickups and adjustable enemy damage scaling.
- Revivals, offscreen recovery and a manual rescue that costs up to one energy cell and has a 15-second cooldown.
- English and Spanish mod menus. Other game languages use English.

## Compatibility

Tested on **Ori and the Blind Forest: Definitive Edition for Windows (32-bit)**, game build 5963, SVN revision 45939, Unity 5.3.2f1. Requires [BepInEx 5.4.23.6 x86](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6). Other game builds and mod combinations have not been verified. This plugin checks the game's managed assembly before loading.

<details>
<summary>Exact build identification</summary>

- `oriDE_Data/Managed/Assembly-CSharp.dll` MVID: `715acb83-c1ba-424a-a50f-f3130a987927`
- SHA-256: `18e70a4c96f093b6dc0ece83ad2842fd45a130196f17a13008d202e7b69c1d88`

</details>

## Installation

1. Extract the **x86** version of BepInEx into the folder containing `oriDE.exe`.
2. Run the game once and close it. Open `BepInEx/config/BepInEx.cfg` and set the following values in its existing section.
   ```ini
   [Preloader.Entrypoint]
   Assembly = UnityEngine.dll
   Type = MonoBehaviour
   Method = .cctor
   ```
3. Extract the mod ZIP into the same game folder. Launch the game and press **F8**.

To uninstall, close the game and remove `BepInEx/plugins/OriBFLocal8`. The ZIP includes the mod, instructions in English and Spanish, and its third-party license.

## Controls

| Key | Action |
| --- | --- |
| F8 | Configure players, controls, camera and difficulty |
| Start | Join with an unused controller |
| F9 | Join the first free device |
| F10 | Remove a guest |
| F7 | Regroup at P1 |
| Hold R3 | Rescue toward a nearby teammate on safe ground |

P1 starts with keyboard and mouse. Assign a controller to P1 through F8 if desired. Keyboard rescue defaults are V for P1, Num 1 for layout A, P for layout B and Insert for layout C. Guest keyboard bindings are editable in F8. XInput supports four controller devices; the experimental WinMM backend supports more, depending on your hardware.

## Feedback

If something breaks, tell us where it happened, how many players were in the session, what they were doing, and which version of the mod you used. Include `BepInEx/LogOutput.log` if possible, after reviewing it for private information. Preview 5 passed 95 automated in-game checks using injected controls, including group revival, the skill tree and rescue. Real controller and campaign testing is ongoing.

## Credits

Developed by KOMods (KoopaTroPa333), with OpenAI Codex used for much of the code, UI, translation, documentation and tests. Includes MIT-licensed code from [OriCoop](https://github.com/Venompool888/oricoop) by Venompool888 and contributors. The license notice is included in the download. Ori and its artwork belong to their respective owners; this is an unofficial fan mod.
