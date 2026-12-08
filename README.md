<p align="center">
  <a href="https://store.steampowered.com/app/1812620/DSX/?utm_source=github&utm_medium=readme&utm_campaign=dualsensex"><img src="https://github.com/user-attachments/assets/dfa7e5f4-a1e7-42eb-b476-eb860eec7822" alt="DSX"></a>
</p>

<h1 align="center">DualSenseX</h1>

<p align="center">
  Adaptive triggers, lights and controller emulation for the DualSense® wireless controller on Windows.<br>
  DualSenseX 1.4.9 is free and final. DSX on Steam is the current version, with regular updates.
</p>

<p align="center">
  <a href="https://store.steampowered.com/app/1812620/DSX/?utm_source=github&utm_medium=readme&utm_campaign=dualsensex"><b>Get DSX on Steam</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/Paliverse/DualSenseX/releases/tag/1.4.9"><b>Download DualSenseX 1.4.9</b></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://discord.gg/PUThpCFByn"><b>Discord</b></a>
</p>

> [!NOTE]
> DualSenseX 1.4.9 is the final version of DualSenseX. It stays free to download and receives no further updates or support. I build new features and fixes in DSX on Steam.

## DSX on Steam

DSX is the current version of this app, on Steam since June 2022 and updated through Steam.

- **Controllers:** DualSense® wireless controller, DualSense Edge® wireless controller, DUALSHOCK®4 wireless controller (USB, Bluetooth and adapter), Access™ controller and PlayStation VR2 Sense™ controller (partial support), Razer Wolverine V2 Pro and Razer Raiju V3 Pro (PS5 mode).
- **Adaptive triggers:** adaptive trigger modes and fine-tuned trigger resistance.
- **Haptic feedback:** created from game sound, rumble or button presses.
- **Profiles and remapping:** profiles for how you play, with button remapping.
- **Lights:** LEDs, colors and lighting scenes.
- **DSX+ DLC:** audio and haptic feedback over Bluetooth, and a virtual DualSense® wireless controller.
- **Systems:** Windows 10 and Windows 11, 64-bit. A Linux version is in beta on DSX's Steam beta branch.

[Get DSX on Steam](https://store.steampowered.com/app/1812620/DSX/?utm_source=github&utm_medium=readme&utm_campaign=dualsensex)

## DualSenseX and DSX compared

| | DualSenseX 1.4.9 | DSX on Steam |
|---|---|---|
| Price | Free | Paid. The DSX+ DLC is sold separately. |
| Updates | None. Final version of December 31, 2021 | Regular updates through Steam |
| Support | None | Steam discussions and Discord |
| Controllers | DualSense® wireless controller | DualSense®, DualSense Edge®, DUALSHOCK®4, Access™, PlayStation VR2 Sense™, Razer Wolverine V2 Pro, Razer Raiju V3 Pro |
| Connection | USB and Bluetooth | USB and Bluetooth |
| Speaker and headset audio | USB | USB, and Bluetooth with DSX+ |
| Audio haptic feedback | USB | USB, and Bluetooth with DSX+ |
| Virtual controllers | Xbox 360 and DUALSHOCK®4, with the ViGEmBus driver | Xbox 360 and DUALSHOCK®4, and DualSense® with DSX+ |
| Systems | Windows | Windows 10 and 11, 64-bit. Linux in beta |

## Download DualSenseX 1.4.9

DualSenseX 1.4.9 stays available for everyone who wants the free version.

1. Download `DualSenseX-Setup.zip` from the [1.4.9 release](https://github.com/Paliverse/DualSenseX/releases/tag/1.4.9).
2. Extract it and run `DualSenseX-Setup.exe`.
3. For Xbox 360 or DUALSHOCK®4 emulation, install the ViGEmBus driver from its [final release by Nefarius](https://github.com/nefarius/ViGEmBus/releases/latest).
4. Optional: to hide the real controller from games, so they see only the emulated one, install [HidHide](https://github.com/nefarius/HidHide/releases/latest) and restart Windows.

**Requirements:** Windows with .NET Framework 4.7.2 or later (included in Windows 10 version 1803 and later, and in Windows 11), and a DualSense® wireless controller connected by USB or Bluetooth.

**Verify your download:** the SHA-256 checksum of `DualSenseX-Setup.zip` is
`3a59b54dbd1b62cdc468a02547b57850e7dff0d0bfe5fd2a435767bcfed0ad9b`.

**Official sources:** DualSenseX has no website. The only official downloads are this repository's [Releases](https://github.com/Paliverse/DualSenseX/releases) and [DSX on Steam](https://store.steampowered.com/app/1812620/DSX/?utm_source=github&utm_medium=readme&utm_campaign=dualsensex). Other sites, accounts and channels that use the DualSenseX name are not mine.

## For game developers

DSX's Mod System lets games and mods control the controller's adaptive triggers and lights through DSX. Its documentation and SDK are in the [DSX repository](https://github.com/Paliverse/DSX/tree/main/Mod%20System%20%28DSX%20v3%29), and mods that work with DSX are listed in [DSX-Mods](https://github.com/Paliverse/DSX-Mods), where you can also submit yours.

<details>
<summary>DualSenseX 1.4.9 trigger interface (text file and UDP)</summary>

### Methods

DualSenseX 1.4.9 reads trigger states from a game in two ways:

- **UDP** over localhost. Example project: [UDPExample.zip](UDPExample.zip).
- **Text file** that the game writes and DualSenseX reads, described below.

### Text file keys

- `LeftTrigger=`
- `RightTrigger=`
- `VibrateTriggerIntensity=`: a value from 0 to 255. Requires `VibrateTrigger`.
- `CustomTriggerValueLeftMode=`: requires `CustomTriggerValue`.
- `CustomTriggerValueRightMode=`: requires `CustomTriggerValue`.
- `ForceLeftTrigger=`
- `ForceRightTrigger=`

### Trigger states

`LeftTrigger=` and `RightTrigger=` take one of these 19 states. They are case-sensitive.

`Normal`, `CustomTriggerValue`, `GameCube`, `Resistance`, `Bow`, `Galloping`, `SemiAutomaticGun`, `AutomaticGun`, `Machine`, `Choppy`, `VerySoft`, `Soft`, `Medium`, `Hard`, `VeryHard`, `Hardest`, `Rigid`, `VibrateTriggerPulse`, `VibrateTrigger`

### Force values

`ForceLeftTrigger=` and `ForceRightTrigger=` take one value in each pair of parentheses:

| State | Values | Example |
|---|---|---|
| `CustomTriggerValue` | 7 values, each 0-255 | `(0)(0)(0)(0)(0)(0)(0)` |
| `Resistance` | 0-9, 0-8 | `(0)(0)` |
| `Bow` | 0-8, 0-8, 0-8, 0-8 | `(0)(0)(0)(0)` |
| `Galloping` | 0-8, 0-9, 0-6, 0-7, 0-255 (40 or less recommended) | `(0)(0)(0)(0)(0)` |
| `SemiAutomaticGun` | 0-7, 0-8, 0-8 | `(0)(0)(0)` |
| `AutomaticGun` | 0-9, 0-8, 0-255 (40 or less recommended) | `(0)(0)(0)` |
| `Machine` | 0-8, 0-9, 0-7, 0-7, 0-255 (40 or less recommended), 0-2 in decimals such as 0.1 or 1.8 | `(0)(0)(0)(0)(0)(0)` |

### Custom trigger modes

With `CustomTriggerValue`, `CustomTriggerValueLeftMode=` and `CustomTriggerValueRightMode=` take one of these 17 modes. They are case-sensitive.

`OFF`, `Rigid`, `Rigid A`, `Rigid B`, `Rigid AB`, `Pulse`, `Pulse A`, `Pulse B`, `Pulse AB`, `VibrateResistance`, `VibrateResistance A`, `VibrateResistance B`, `VibrateResistance AB`, `Vibrate Pulse`, `Vibrate Pulse A`, `Vibrate Pulse B`, `Vibrate Pulse AB`

### Examples

Normal state:
```
LeftTrigger=Normal
RightTrigger=Normal
```

Rigid state:
```
LeftTrigger=Rigid
RightTrigger=Rigid
```

VibrateTrigger on the right trigger:
```
LeftTrigger=Normal
RightTrigger=VibrateTrigger
VibrateTriggerIntensity=40
```

GameCube on the left trigger, CustomTriggerValue on the right trigger:
```
LeftTrigger=GameCube
RightTrigger=CustomTriggerValue
CustomTriggerValueRightMode=VibrateResistance B
ForceRightTrigger=(10)(255)(0)(0)(0)(0)(0)
```

CustomTriggerValue on both triggers:
```
LeftTrigger=CustomTriggerValue
RightTrigger=CustomTriggerValue
CustomTriggerValueLeftMode=Rigid A
CustomTriggerValueRightMode=VibrateResistance B
ForceLeftTrigger=(10)(255)(0)(0)(0)(0)(0)
ForceRightTrigger=(10)(255)(0)(0)(0)(0)(0)
```

CustomTriggerValue on the left trigger, VibrateTrigger on the right trigger:
```
LeftTrigger=CustomTriggerValue
RightTrigger=VibrateTrigger
VibrateTriggerIntensity=10
CustomTriggerValueLeftMode=Rigid A
ForceLeftTrigger=(10)(255)(0)(0)(0)(0)(0)
```

Resistance on the right trigger:
```
RightTrigger=Resistance
ForceRightTrigger=(0)(8)
```

Machine on the left trigger:
```
LeftTrigger=Machine
ForceLeftTrigger=(0)(9)(7)(7)(10)(0.0)
```

GameCube on the left trigger, AutomaticGun on the right trigger:
```
LeftTrigger=GameCube
RightTrigger=AutomaticGun
ForceRightTrigger=(0)(8)(15)
```

States can be mixed freely. Leave out empty lines and extra spaces to keep reading fast. The game can write the file every frame; DualSenseX only reads it.

### Batch file

[DualSenseX_CommandLineArgs.bat](DualSenseX_CommandLineArgs.bat) opens DualSenseX, connects the controller and starts applying the trigger states from the text file.

1. Put the batch file and the text file in your game's folder. The batch file finds the text file in its own folder.
2. In the batch file, replace `GAMENAME` with your game's title and `TEXTFILENAME.txt` with the text file's name, including `.txt`.
3. Run the batch file when your game starts.

</details>

## Credits

DualSenseX was built with the help of these projects and people:

- [ViGEmBus](https://github.com/nefarius/ViGEmBus)
- [HidSharp](https://www.zer7.com/software/hidsharp)
- [DualSense2Xbox](https://github.com/Solla/DualSense2Xbox)
- [DualSense haptics, LEDs and more (HID output report)](https://www.reddit.com/r/gamedev/comments/jumvi5/dualsense_haptics_leds_and_more_hid_output_report/)
- [BLE inputs](https://gist.github.com/Ryochan7/91a9759deb5dff3096fc5afd50ba19e2)
- [DualSense-Windows](https://github.com/Ohjurot/DualSense-Windows)
- DS4Windows by Ryochan7
- [DualSenseSupport](https://github.com/Mxater/DualSenseSupport)

Thank you all.

<sub>DualSense, DualSense Edge, DUALSHOCK, Access and PlayStation are trademarks or registered trademarks of Sony Interactive Entertainment Inc. Razer is a trademark of Razer Inc. Steam is a trademark of Valve Corporation.</sub>
