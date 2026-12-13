# Phazerville for Teensy 3.2

This fork provides ready-to-flash Phazerville builds for Ornament & Crime modules with a Teensy 3.2. It follows the upstream `T32` branch and packs a broad selection of Hemisphere applets, including backports from newer Phazerville versions, alongside Captain MIDI and eight presets.

## Download and choose a build

Download the matching `.hex` from [this fork’s releases](https://github.com/treyturner/O_C-Phazerville/releases).

| Hardware | Standard build | Without link-time optimization (LTO) |
| --- | --- | --- |
| Standard Ornament & Crime | `T32` | `T32_NoLTO` |
| Ornament & Crime with the VOR mod | `T32_VOR` | `T32_VOR_NoLTO` |

Start with the standard build for your hardware. Both build pairs make room for Captain MIDI by omitting the MIDI In and MIDI Out applets, BitBeat, and TruthCat4. Both also omit the Waveform Editor, Automatonnetz, and CVSeq. The `NoLTO` variants are useful for comparing optimization-related behavior and omit EuclidO, Seq32, and TruthCat3 to fit in flash.

## Build locally or profile startup

With Python 3 and PlatformIO installed, run `./software/build_custom_pair.sh` from the repository root to build all four variants into `artifacts/`.

The [firmware workflow](.github/workflows/firmware.yml) also builds `_profile` variants when they fit in flash. These measure framework and applet startup times and are available as workflow artifacts.

For installation, hardware, and applet documentation, see the [upstream Phazerville docs](https://firmware.phazerville.com/).
