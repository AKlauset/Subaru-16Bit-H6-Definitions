# Definitions for the Subaru EZ30D 16-bit ECU (2001 to 2004 H6)

Definition files for **EcuFlash** and **RomRaider**, and logger files for RomRaider, for 15 ROMs of the first Subaru 3.0 H6. 24,717 entries, each with a plain note: what it does, what a change does, the unit, and how sure we are.

**Version 0.1.0-beta, 2026-12-29.** First public beta.

> **Beta. Never tried on a car.** Everything here comes from reading the program and from running it in an emulator. No file made with these definitions was flashed to a real ECU by us. A wrong value can destroy an engine. You use this at your own risk.

## What is in here
| Folder | What |
|---|---|
| `EcuFlash/` | one definition per ROM |
| `RomRaider/` | the same tables, units and notes for the RomRaider editor |
| `Logger/` | one RomRaider logger file per ROM: scan tool values and the main memory values |
| `docs/` | the guides below |

Read first: [install](docs/INSTALL.md), [checksum and flashing](docs/FLASHING.md). Then: [how the maps work](docs/HOW_THE_MAPS_WORK.md), [what is not proven](docs/NOT_PROVEN.md), [change log](docs/CHANGELOG.md), [credits](docs/CREDITS.md).

There are **no ROM files** here. Use your own.

## The ROMs
Match the **ROM ID and the ECU ID**, not the car. The ROM ID stands in the file at address 0x200.

Two other ECUs carry a ROM ID of this list but a different ECU ID. **These definitions were not checked for them:**
- ROM ID D6JM000B with ECU ID 181A250405: part of the program and of the tables differs.
- ROM ID D6HE100B with ECU ID 261A257105: the program is the same, some data differs.

| ROM ID | ECU ID | Car it came from | Entries | Proven |
|---|---|---|---|---|
| D6JM000B | 181A250205 | USA, 2001 Outback VDC | 1,811 | 99.0 % |
| D6JR000B | 181A250605 | USA, 2001 Outback without VDC | 1,803 | 98.9 % |
| D6HE100B | 261A25A105 | USA, 2002 Outback (year not settled) | 1,799 | 98.4 % |
| D6HE000B | 261A257005 | USA, 2002 Outback | 1,799 | 98.4 % |
| D6HB200A | 260A254105 | Japan, 2001-2002 Legacy 3.0 | 1,655 | 97.3 % |
| D6JL000C | 184A350205 | Europe, 2000-2001 Legacy / Outback | 1,616 | 98.1 % |
| D6JN000A | 180A250405 | Japan, 2001 Legacy Lancaster | 1,621 | 98.2 % |
| D6QB001A | 2D0A264005 | Japan, 2002 Legacy 3.0 | 1,654 | 97.2 % |
| D6QF000A | 2D0A267105 | Japan, 2002-2003 Outback / Lancaster | 1,655 | 97.2 % |
| D6QD001C | 2D4A354005 | Australia, 2002 Outback (also posted as Europe 2003) | 1,622 | 98.3 % |
| D6QK000B | 2D1A257405 | USA, 2003-2004 Outback | 1,517 | 99.1 % |
| D6QH000B | 2D1A257105 | USA, 2003 Outback | 1,517 | 99.1 % |
| D6PC000B | 371A257105 | USA, 2004 Outback sedan | 1,522 | 99.1 % |
| D6PB020B | 371A253005 | USA, 2004 Outback | 1,524 | 99.0 % |
| D6HC000C | 264A354005 | Europe, 2003 Outback (year not settled) | 1,602 | 98.3 % |

"Proven" means that address, axes, unit, function and the moment of use were confirmed in the program code and in the emulator. About 29 % of the proven entries have their own full test in that ROM. The others have the same program code as an entry that was tested in full in another ROM; for them we also checked in their own ROM that a change has an effect. It is not a measurement on a car. Entries that are not proven say so in their note, with the open part named.

## User levels
| Level | For |
|---|---|
| 1 | Basic tune: main fuel, timing, idle speed, rev and speed limits, injector size and latency, ignition coil dwell, radiator fans |
| 2 | Normal tuning: corrections, tip-in, warm-up, cranking, closed loop targets, knock, the high rpm timer |
| 3 | Advanced: learning limits, filters, thresholds, transitions |
| 4 | Expert: trouble codes, monitors, timers, start-up values |
| 5 | Developer: values inside the program code, settings that are not used, most entries that are not proven, raw units |

How to show or hide levels in RomRaider: see [install](docs/INSTALL.md). EcuFlash lists the tables of all levels.

All units are metric.

## Limits
- Some memory ranges were left out on purpose. They are not described and not supported.
- Some units need measurements on real hardware. They stay marked as raw numbers.
- The min and max of an entry are what the ECU can store. They are **not** safe limits for an engine.
- Emulator proof is not a road test.
- Flashing, saving from EcuFlash, the logger window of RomRaider and logging on a car are not tested. What we did test in the programs: see [install](docs/INSTALL.md).

## How it was made
With a lot of help from AI: Claude, and in parts Codex and local language models, wrote most of the code, the texts and the analysis. Results were checked by scripts against the program code and the emulator.

## Licence
Definition and logger files and guides: [CC BY 4.0](LICENSE.md). Subaru and other names belong to their owners. This project has no link with them.
