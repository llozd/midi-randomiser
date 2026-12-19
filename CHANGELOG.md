# Changelog

All notable changes to this project are documented in this file.

The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.20.0] - 2026-12-19

### Added

- Sequential Six-Trak

## [1.19.0] - 2026-12-16

### Added

- Arturia MiniFreak 49
- Teenage Engineering EP-136 K.O. Sidekick
- Teenage Engineering EP-40 Riddim

### Changed

- Arturia MiniFreak

## [1.18.2] - 2026-11-08

### Changed

- Jomox Alpha Base

## [1.18.1] - 2026-11-07

### Changed

- Cyma RND

## [1.18.0] - 2026-11-06

### Added

- KORG M3
- KORG TRITON
- Roland MC-808
- Roland MC-909
- Yamaha RM1x
- Zoom MS-50G
- Zoom MS-60B
- Zoom MS-70CDR
- Zoom MultiStomp MIDISTOMP

## [1.17.1] - 2026-11-03

### Changed

- Elektron Analog Four MKII
- Elektron Analog Heat +FX
- Elektron Analog Rytm MKII
- Elektron Digitakt II
- Elektron Digitone II
- Elektron Syntakt
- KORG phase8
- Zoom LiveTrak L6

## [1.17.0] - 2026-10-27

### Added

- M-VAVE FM1 Community

## [1.16.1] - 2026-10-16

### Changed

- Ensoniq ASR-X Pro

## [1.16.0] - 2026-10-15

### Added

- Twisted Electrons TWISTfm

## [1.15.0] - 2026-10-01

### Added

- HeadRush Gigboard
- HeadRush MX5
- HeadRush Pedalboard
- HeadRush Prime

## [1.14.0] - 2026-09-29

### Added

- Cyma RND
- Mooer GE300
- Mooer GE300 Lite
- Roland SP-404MKII

## [1.13.0] - 2026-09-28

### Added

- Darkglass Anagram
- VONGON Polyphrase

## [1.12.0] - 2026-09-23

### Added

- Neural DSP Nano Cortex

### Changed

- Neural DSP Quad Cortex

## [1.11.0] - 2026-09-22

### Added

- BOSS GT-1000
- BOSS GT-1000CORE
- BOSS KATANA-Artist MkII
- BOSS KATANA-Artist MkII Head
- BOSS KATANA-Head MkII
- Neural DSP Quad Cortex

## [1.10.0] - 2026-09-21

### Added

- Fractal Audio Systems Axe-Fx III
- Fractal Audio Systems FM3
- Fractal Audio Systems FM9
- Kemper PROFILER Player
- Kemper PROFILER PowerHead
- Kemper PROFILER PowerRack
- Kemper PROFILER Stage
- Universal Audio ANTI 1992
- Universal Audio Dream '65
- Universal Audio Ruby '63
- and 1 other

### Changed

- 1010music bento

## [1.9.0] - 2026-09-16

### Added

- Line 6 HX Effects
- Line 6 HX Stomp
- Line 6 HX Stomp XL
- Line 6 Helix LT
- Line 6 Helix Rack
- Line 6 POD Go

## [1.8.0] - 2026-09-16

### Added

- IK Multimedia ToneX One+
- IK Multimedia ToneX Pedal

## [1.7.0] - 2026-09-16

### Added

- Jomox Alpha Base

### Changed

- Behringer Pro VS Mini

## [1.6.0] - 2026-09-07

### Added

- Behringer LM DRUM

## [1.5.0] - 2026-09-06

### Added

- Meris Mercury7
- Vermona meloDICER

## [1.4.0] - 2026-09-02

### Added

- Kinotone Ghosts

## [1.3.0] - 2026-08-28

### Added

- Modal Electronics COBALT8

## [1.2.0] - 2026-08-26

### Added

- Plinky Plinky 12
- Sonicware deconstruct MINIMAL
- Strymon Deco

### Changed

- KORG volca fm

## [1.1.0] - 2026-08-12

### Added

- Light and dark mode setting.

### Changed

- Enable/disable all button positioning.

## [1.0.0] - 2026-08-11

### Added

- Initial sync with the MIDI Guide dataset, which now supplies every device.
- A manufacturer and model picker, and a button to enable or disable every
  parameter at once.
- 14-bit CC parameters, sent as a coarse and a fine control change.

### Changed

- Parameter changes are remembered per device rather than saved as whole
  devices.
- A parameter's name, type and number are shown as text, not form controls.

### Removed

- Creating, saving, importing, exporting and deleting devices. Missing or wrong
  devices are fixed in the dataset instead.

## [0.1.0] - 2026-08-03

### Added

- MIDI output over the Web MIDI API, with output port and channel selection.
- Randomise, sending one fresh random value to every enabled parameter as either
  a CC message or a 14-bit NRPN sequence.
- Devices as JSON files describing an instrument's parameters, validated against
  `devices/schema.json`. Korg Volca FM ships with the app.
- A parameter list showing each parameter's type, number, range and whether it is
  included in the randomisation, all editable in place.
- A device editor: create devices, save them to the browser's local storage,
  import and export them as JSON, and delete saved devices.
- A dark interface sized for desktop browsers.

[Unreleased]: https://github.com/llozd/midi-randomiser/compare/v1.20.0...HEAD
[1.20.0]: https://github.com/llozd/midi-randomiser/compare/v1.19.0...v1.20.0
[1.19.0]: https://github.com/llozd/midi-randomiser/compare/v1.18.2...v1.19.0
[1.18.2]: https://github.com/llozd/midi-randomiser/compare/v1.18.1...v1.18.2
[1.18.1]: https://github.com/llozd/midi-randomiser/compare/v1.18.0...v1.18.1
[1.18.0]: https://github.com/llozd/midi-randomiser/compare/v1.17.1...v1.18.0
[1.17.1]: https://github.com/llozd/midi-randomiser/compare/v1.17.0...v1.17.1
[1.17.0]: https://github.com/llozd/midi-randomiser/compare/v1.16.1...v1.17.0
[1.16.1]: https://github.com/llozd/midi-randomiser/compare/v1.16.0...v1.16.1
[1.16.0]: https://github.com/llozd/midi-randomiser/compare/v1.15.0...v1.16.0
[1.15.0]: https://github.com/llozd/midi-randomiser/compare/v1.14.0...v1.15.0
[1.14.0]: https://github.com/llozd/midi-randomiser/compare/v1.13.0...v1.14.0
[1.13.0]: https://github.com/llozd/midi-randomiser/compare/v1.12.0...v1.13.0
[1.12.0]: https://github.com/llozd/midi-randomiser/compare/v1.11.0...v1.12.0
[1.11.0]: https://github.com/llozd/midi-randomiser/compare/v1.10.0...v1.11.0
[1.10.0]: https://github.com/llozd/midi-randomiser/compare/v1.9.0...v1.10.0
[1.9.0]: https://github.com/llozd/midi-randomiser/compare/v1.8.0...v1.9.0
[1.8.0]: https://github.com/llozd/midi-randomiser/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/llozd/midi-randomiser/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/llozd/midi-randomiser/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/llozd/midi-randomiser/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/llozd/midi-randomiser/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/llozd/midi-randomiser/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/llozd/midi-randomiser/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/llozd/midi-randomiser/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/llozd/midi-randomiser/compare/v0.1.0...v1.0.0
[0.1.0]: https://github.com/llozd/midi-randomiser/releases/tag/v0.1.0
