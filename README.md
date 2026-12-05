# 🎮 Lead Haul on GA36 — goodluckOS

<p align="center">
  <a href="https://youdoyoubuddy.itch.io/lead-haul">
    <img src="https://img.shields.io/badge/⬇_DOWNLOAD-ORIGINAL_GAME-blue?style=for-the-badge" alt="Download the original game">
  </a>
  <a href="https://github.com/<USER>/glOSports-leadhaul/releases/latest">
    <img src="https://img.shields.io/github/v/release/<USER>/glOSports-leadhaul?style=for-the-badge&label=LATEST%20RELEASE&color=brightgreen" alt="Latest Release">
  </a>
</p>

<p align="center">
  <strong>Lead Haul on GA36 / R36S clone handhelds with goodluckOS.</strong>
</p>

---

An unofficial community port of [Lead Haul](https://youdoyoubuddy.itch.io/lead-haul) by YouDoYouBuddy. A short, old-school first-person shooter about powerful weapons and secret hunting.

> ⚠️ **Important:** Download the port from the [Releases page](https://github.com/<USER>/glOSports-leadhaul/releases/latest). Get the original game from [its official page](https://youdoyoubuddy.itch.io/lead-haul).

## Tested

- [x] Game runs on goodluckOS
- [x] Gamepad build works (some input delay)
- [x] Full playthrough
- [ ] Additional hardware compatibility testing (only tested on V1.1 for now)

## Device

- **Device:** GA36-MB v1.1 (R36S clone)
- **SoC:** RK3326 quad-core (4-core) SoC
- **GPU:** Integrated Mali-G31 MP2 graphics processor.
- **RAM:** 975 MB
- **OS:** [goodluckOS 0.1.0](https://github.com/CodeZombie/goodluckOS)

## Requirements

- The device and OS listed above (not yet tested on GA36 V1.0 or V1.2)
- A LÖVE 11.5 runtime for goodluckOS (build in on 0.1.0)

## Installation

1. Download the original game from the [official page](https://youdoyoubuddy.itch.io/lead-haul).
2. Download this port from the Releases page.
3. Extract the port into the `HOME/` of the goodluckOS HOME partition on your SD card, merging existing folders.
4. Copy the required original game files into `HOME/ports/leadhaul/`.
5. Safely eject the SD card, insert it into the handheld, and launch **Lead Haul** from the Ports category in Puppy.

## Controls

| Action | Handheld button |
| ------ | --------------- |
| Cursor | `<Dpad & Left & Right Analog>` |
| Move | `<Left Analog & Dpad>` |
| Look | `<Right Analog>` |
| Shoot | `<R1 & R2>` |
| Stab | `<L1 & L2>` |
| Jump / Use | `<A>` |
| Pause | `<Start>` |
| Swap Weapon| `<X, Y>`|

## Screenshots

| Menu | Gameplay |
| ---- | -------- |
| ![Lead Haul menu](screenshots/menu.jpg) | ![Lead Haul gameplay](screenshots/gameplay.jpg) |

## Credits

- Lead Haul: [YouDoYouBuddy](https://youdoyoubuddy.itch.io/lead-haul)
- g3d: 3D library used by the game
- Original download: https://youdoyoubuddy.itch.io/lead-haul

This is a fan port and is not affiliated with or endorsed by the original authors.

## License

The developer states on the official page that the Lead Haul source code is under the MIT License, and that its `LICENSE` file must be included in derivative projects. See [LICENSE](LICENSE). Game assets remain the property of their owners.
