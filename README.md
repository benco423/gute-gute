# RobRunExternal

External overlay for ROB RUN. It renders ESP, radar, and aim assist over the game and uses a WebView2 menu. Game state is read through a small kernel driver.

## Features

- Player ESP: boxes, skeletons, head markers, chams, names, weapons, distance, armor, crouch state, and local health.
- Loot ESP: loose items, loot nodes, containers, doors, dropped loot, and vehicle loot with rarity filters.
- Vehicle ESP: markers, chams, and occupant labels when seat data is readable.
- Aim assist: selectable joint groups, FOV limit, smoothing (1-10), visibility check, range limit, and a configurable hold key.
- Radar: local radar with optional loot, container, door, and vehicle markers.

## Skeleton

Skeleton lines render a fixed Unity Human Template bone chain over each player.
Toggle with `show_skeleton` and control maximum draw distance with `skel_distance`
(meters, default: 150). Bone segments are color-coded: white for head/neck, blue
for limb segments. The skeleton uses the per-player bone data when available,
falling back to the fixed template when rig data is missing.

- `show_skeleton` (0/1): Toggle skeleton lines
- `skel_distance` (meters): Maximum skeleton render distance

Settings persist to `%APPDATA%\RobRun\RobRun.ini`. A `RobRun.ini` beside the executable takes precedence.

## Requirements

- Windows 10 or 11, x64.
- Visual Studio with the Desktop development with C++ workload.
- Windows Driver Kit, for the driver target.
- WebView2 Runtime.

## Build

```powershell
build.cmd -Target All
```

Outputs:

- `build/overlay/RobRun.exe`
- `build/driver/RobRun.sys`
- `build/mapper/RobRunMapper.exe`

Assemble a release directory with:

```powershell
build.cmd -Target All -Deploy
```

The runtime files are written to `dist/`.

## Usage

1. Run `map-driver.cmd` as administrator to map `RobRun.sys`.
2. Start ROB RUN.
3. Run `run.cmd`.
4. Press `F1` to open or close the menu, `Insert` to toggle the overlay, and `End` to exit.

## Layout

- `src/overlay`: user-mode overlay, ESP, radar, aim assist, and menu.
- `src/driver`: kernel driver that serves memory requests.
- `src/mapper`: kdmapper-based driver mapper.
- `resources`: WebView2 menu and Windows resources.
- `offsets`: generated offset reports.
- `third_party/webview2`: vendored WebView2 SDK.

## Offsets

The generated headers `src/overlay/robrun_offsets.h` and `src/overlay/robrun_sdk_offsets.h` contain the managed field offsets and static globals for the current game build. The matching reports are in `offsets/`. Regenerate them after every game patch.
