# PilotKeys

**Fly planes and helicopters with W/S for pitch and Shift/Ctrl for throttle.** Get out and your usual walking and driving controls come back automatically.

**[Download PilotKeys 1.0.2 for Windows x64](https://github.com/TheRealDonJohn69/PilotKeys/releases/download/v1.0.2/PilotKeys-1.0.2-Windows-x64.zip)** · [Release notes and checksum](https://github.com/TheRealDonJohn69/PilotKeys/releases/latest) · [Report a problem](https://github.com/TheRealDonJohn69/PilotKeys/issues/new)

**New in 1.0.2** — PilotKeys uses the game’s driver query to recognize alternate pilot positions and avoid repeated memory checks that caused stuttering on foot.

![PilotKeys flight controls. W pitches forward, S pitches back, Shift increases throttle and Ctrl brakes or descends.](controls.png)

## Install

For **GTA VI story mode** on Windows x64. This release targets game build **1.0.2.1**, VODKA [0.8.1](https://github.com/skuza-oss/vodka/releases/tag/v0.8.1) or [0.9.0](https://github.com/skuza-oss/vodka/releases/tag/v0.9.0), and [ViceHook 0.20.0](https://github.com/0x000NULL/vicehook/releases/tag/v0.20.0). Use a working ViceHook installation with native mods, keyboard input and Keyboard Driving enabled.

1. Close the game and extract the **Windows x64 ZIP** linked above. Keep a copy of your existing `bindings.ini` before first use.
2. Copy **PilotKeys.asi** into VODKA’s `mods` folder next to `ViceHook.dll`. Replace the old plugin if you’re updating and move any disabled copy out of this folder. Keep your existing loader.
3. Launch the game normally and take the pilot seat. Allow about half a second for VODKA to pick up the switch.

The GitHub-generated source archives contain the project page and artwork. The Windows ZIP contains the playable plugin.

## In the cockpit

| Key | Plane | Helicopter |
| --- | --- | --- |
| **W** | Nose down | Tilt forward |
| **S** | Nose up | Tilt back |
| **Shift** | Increase throttle | Climb |
| **Ctrl** | Reduce throttle or brake | Descend |

Roll, yaw and landing gear keep their bindings. The switch is automatic and applies only to the pilot. Passengers use the normal layout. Shift uses the aircraft’s normal throttle.

With the default VODKA bindings, two in-flight prompts can be misleading.

- **Turn off the radio** — Hold **Left Arrow** to open the radio wheel, press **Enter** for Radio Off, then release **Left Arrow**. **Shift** still controls throttle.
- **Spray the field** — When the mission asks for **Q**, use **Space** over the field to spray. **Q** still turns the aircraft left.

## How it works

VODKA shares the forward and backward keys with aircraft throttle. PilotKeys temporarily swaps four entries in the active `bindings.ini` and uses VODKA’s built-in live reload. It restores them when you leave the pilot seat. Wait until you are on foot before editing key bindings or uninstalling.

PilotKeys uses the launcher's configured local INI file or VODKA's standard bindings locations. The four settings below must be present with their default values. A conflicting W/S assignment, a custom layout for these keys or disabled keyboard driving can prevent the switch. If nothing changes, check `mods\ViceHook.log` for `[PilotKeys]` and make sure the file is writable.

## Uninstall and recovery

Leave the pilot seat, wait for your normal controls to return, close the game and remove `PilotKeys.asi`. If you quit mid-flight, launch once with PilotKeys installed and return to walking before removing it.

If you already removed it while flying and the temporary PilotKeys comment is still at the top of your bindings file, close the game, remove that comment and restore just these four entries.

```ini
MoveUp = W
MoveDown = S
AircraftPitchForward = Shift
AircraftPitchBack = Ctrl
```

By [TheRealDonJohn69](https://github.com/TheRealDonJohn69). Built with the [ViceHook SDK](https://github.com/0x000NULL/vicehook). The archive contains no game files, loader or personal bindings.


<!-- gtavimods-4H82 -->
