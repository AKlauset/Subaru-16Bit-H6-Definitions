# Change log

## 0.1.0-beta (2026-12-29)
First public beta.

**In this version**
- Definitions for 15 ROMs of the EZ30D 16-bit ECU, for EcuFlash and RomRaider: 24,717 entries.
- The same plain names in all ROMs, metric units, and a note on every entry: what it does, the unit, how sure we are, and what a change does (still open for 30 entries).
- Five user levels, from basic tune to developer.
- One RomRaider logger file per ROM.
- Guides: install, checksum and flashing, how the maps work, what is not proven.

**How sure we are**
- 24,314 of 24,717 entries are proven in the program code and in an emulator. The other 403 say in their note what is open; the full list is in [what is not proven](NOT_PROVEN.md).

**Tested in the programs**
- EcuFlash 1.44 opened all 15 ROMs without an error.
- RomRaider 1.2.0: its file reader loads all 15 files. The window was tested with D6JM000B only: open, change a value, save, open again.

**Not tested**
- Nothing was tried on a real ECU, a car or an engine.
- Flashing, saving from EcuFlash, the logger window of RomRaider, and logging on a car.

**Good to know**
- RomRaider does not correct the checksum when it saves with these files. See [checksum and flashing](FLASHING.md) before you flash.
- The min and max of an entry are what the ECU can store, not safe limits for an engine.
