# Monkey Game (CLOSED SOURCE)

A gorilla-movement VR game for **Meta Quest**: no thumbsticks, no buttons, you move by
pushing off the ground and walls with your hands, swing through tunnels and climb trees.
Play with friends in rooms, with voice chat, on Quest or PC.

Made by **dort**, models by **swordend**.

## Download

Get the newest build from **[Releases](../../releases)**.

- **Monkey Game x.y.z** is a full release.
- **Monkey Game x.y.z build N** is a test build of the next version. It has the newest
  features but may have bugs.

| File | For |
|---|---|
| `MonkeyGame.apk` | Meta Quest |
| `MonkeyGame-PC-Windows.zip` | Windows PC (keyboard and mouse) |
| `MonkeyGame-PC-Linux.zip` | Linux PC (keyboard and mouse) |

Everyone plays together: Quest and PC players can join the same rooms. Use the newest build,
because older builds can't connect to the servers.

### Install on Quest

1. Turn on **developer mode** for your headset in the Meta Horizon phone app
   (Menu → Devices → your headset → Headset settings → Developer mode).
2. Connect the headset to your PC with a USB cable and allow USB debugging in the headset.
3. Install `MonkeyGame.apk` with [SideQuest](https://sidequestvr.com) (drag the APK onto it),
   or with `adb install -r MonkeyGame.apk`.
4. On the headset: **Library → Unknown Sources → Monkey Game**.

To update, install the new APK the same way. Your settings and rubies stay.

**Coming from 0.3.0 build 10 or older?** Since build 11 the game is made with Unity, and it's a
separate app on Quest. If you played the normal (not the Unity) version, make an **MG ID** in the
old one first so you keep your rubies and accessories. Then install the new one, log in, and
uninstall the old one.

### Install on PC

Unzip the file and run `MonkeyGame.exe` (Windows) or `MonkeyGame.x86_64` (Linux).

## How to play

**VR:** put your hands on the ground and push down to move, swing your arms to jump.
**B** goes limp (ragdoll), **Y** resets your height, the **left stick** changes your height.

**PC:** **WASD** to move, **Space** to jump, **Shift** to run, mouse to look. Hold the left or
right mouse button to reach out with that hand: grab the ground or a wall and pull yourself
along, then let go to fly. **F** ragdoll, **M** mute, **F1** shows the controls.

### The computer

There's a computer in front of where you spawn. Choose an option on the left with **UP / DOWN**,
change it with **< / >**, and press **ENTER**. On PC you can click the keys, or stand at the
computer and press **Tab** to type with your keyboard.

- **JOIN:** type a room code and press ENTER. Anyone who types the same code joins you
  (up to 10 players). **LEAVE** leaves the room.
- **NAME, WEAR:** your name and what you're wearing.
- **COLOR:** your fur colour as three numbers from 0 to 9: red, green, blue. Everyone sees it
  change right away.
- **MG ID:** log in or make an account (see below).
- **RAGDOLL, COMFORT, MIC, MIC VOLUME:** settings. COMFORT darkens the edges of your view when
  you move fast, which helps against motion sickness.

### Ruby shop and MG ID

Follow the **TO RUBY SHOP** tunnel from the forest. Statues of you wear the accessories
that are out right now: press the button once, then again, to buy one with rubies. You can wear a hat,
something on your face and something round your neck at the same time. You start with 500 rubies
and get 100 more every day you play.

Make an **MG ID** on the computer to keep your rubies and accessories on every device you play on.

## Privacy and support

- Privacy policy: **https://privacy.monkeygame.cc.cd**
- Questions, bugs, deleting your MG ID: **support@monkeygame.cc.cd**

The game's source code is private. This repository holds the builds.

## Licences

Monkey Game uses:

- Made with Unity.
- Khronos OpenXR loader: Apache 2.0 licence.
- [Open Sans](https://fonts.google.com/specimen/Open+Sans) font: SIL Open Font License 1.1.

Builds up to 0.3.0 build 10 also used:

- [Godot Engine](https://godotengine.org): Copyright (c) 2014-present Godot Engine contributors,
  Copyright (c) 2007-2014 Juan Linietsky, Ariel Manzur. MIT licence.
- [Godot OpenXR Vendors plugin](https://github.com/GodotVR/godot_openxr_vendors): MIT licence.
