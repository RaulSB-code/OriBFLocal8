# OriBFLocal8

Play Ori and the Blind Forest: Definitive Edition together on one PC, with up to eight local players. The mod is designed for couch co-op with a shared camera and a single campaign.

**[Preview 20](https://github.com/RaulSB-code/OriBFLocal8/releases/tag/v0.1.0-preview20) is the current release.** We finished the campaign together in local co-op during development. This build includes the last fixes from that playthrough. Back up your saves before upgrading.

[Download the preview](https://github.com/RaulSB-code/OriBFLocal8/releases/tag/v0.1.0-preview20) · [Nexus Mods](https://www.nexusmods.com/oriandtheblindforest/mods/28) · [Report a bug](https://github.com/RaulSB-code/OriBFLocal8/issues)

[Gameplay and menu screenshots](https://www.nexusmods.com/oriandtheblindforest/mods/28?tab=images)

## What's changed since Preview 12

- Travel together from Spirit Wells. The player who opens the travel map can choose the destination. Guests keep their attack companion and finish the arrival animation beside P1.
- Guests can open and close the ability tree at wells. The full map shares marker upgrades across the party. The minimap uses the upgrades of the player who opens it.
- Remap P1's keyboard controls in F8. Pressing Start to join near a Soul Link now only joins the game.
- Larger health and energy displays that adapt to group size. Guests mirror Ori's poses during story scenes and regain control sooner after levers.
- Revive near a living teammate on safe ground, or on a wall they're holding if you have Climb. You can jump or move away to release. Ordinary spikes retain their usual damage and knockback.
- Updated co-op handling for gravity changes, carrying objects and stealth. A full party wipe now counts as one campaign death. Individual knockouts don't count.

## What it adds

- Dynamic shared camera, individual Ori colors and native-style health and energy HUDs.
- Controllers, remappable P1 keys and three customizable guest keyboard layouts.
- Separate skill-tree choices and points for each player, with markers in the original tree.
- Shared pickups, individual Soul Link creation and adjustable enemy damage scaling.
- Guest-triggered campaign events, protected cinematic transitions and recovery of interrupted events when a verified native continuation exists.
- An optional minimap during gameplay with player markers and individual upgrades.
- Revivals, directional offscreen warnings with a five-second countdown and a manual rescue that costs up to one energy cell and has a 15-second cooldown.
- English and Spanish mod menus. Other game languages use English.

## Compatibility

Tested on **Ori and the Blind Forest: Definitive Edition for Windows (32-bit)**, game build 5963, SVN revision 45939, Unity 5.3.2f1. Requires [BepInEx 5.4.23.6 x86](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6). Other game builds and mod combinations have not been verified. This plugin checks the game's managed assembly before loading.

<details>
<summary>Exact build identification</summary>

- `oriDE_Data/Managed/Assembly-CSharp.dll` MVID: `715acb83-c1ba-424a-a50f-f3130a987927`
- SHA-256: `18e70a4c96f093b6dc0ece83ad2842fd45a130196f17a13008d202e7b69c1d88`

</details>

**Check your copy before installing.** Open PowerShell in the folder containing `oriDE.exe` and run the following command. Compare the output with the SHA-256 above.

```powershell
(Get-FileHash '.\oriDE_Data\Managed\Assembly-CSharp.dll' -Algorithm SHA256).Hash
```

A matching hash identifies the exact game assembly used for testing. If the mod logs “Assembly-CSharp desconocida”, it skipped loading because the assembly ID differs. Please include the hash and store in your report. We have not verified other builds, Steam Deck, Linux/Proton or macOS.

## Installation

Upgrading from Preview 12? Close the game and replace only `BepInEx/plugins/OriBFLocal8` with the folder in the [mod ZIP](https://github.com/RaulSB-code/OriBFLocal8/releases/download/v0.1.0-preview20/OriBFLocal8-0.1.0-preview20.zip). GitHub's automatic source archives do not include the plugin.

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
| Ctrl+F7 | Attempt recovery of an interrupted native story event |
| Q or M / L3 (P1) | Minimap, when bindings are available |
| Select (guest controller) | Minimap |
| Hold B (guest controller) | Create a Soul Link on safe ground |
| Hold R3 | Rescue toward a nearby teammate on safe ground |

P1 starts with keyboard and mouse. Assign a controller to P1 through F8 or select P1 there to edit keyboard controls. Keyboard rescue defaults are V for P1, Num 1 for layout A, P for layout B and Insert for layout C. Guest keyboard bindings are editable in F8, which displays the actual rescue, map and Soul Link assignments. XInput supports four controller devices; the experimental WinMM backend supports more, depending on your hardware.

## Feedback

This is the planned last regular update. Please [report serious problems](https://github.com/RaulSB-code/OriBFLocal8/issues) such as startup failures, blocked progression or save damage. Include the storefront, OS, location in the game, player count, steps to reproduce and a privacy-reviewed BepInEx/LogOutput.log.

## Credits

Developed by KOMods (KoopaTroPa333), with OpenAI Codex used for much of the code, UI, translation, documentation and tests. Includes MIT-licensed code from [OriCoop](https://github.com/Venompool888/oricoop) by Venompool888 and contributors. The license notice is included in the download. Ori and its artwork belong to their respective owners; this is an unofficial fan mod.
