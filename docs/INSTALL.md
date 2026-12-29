# Install

Not yet tried on many PCs. If a step does not work for you, please report it.

## EcuFlash
1. Close EcuFlash. Find its metadata folder: menu **File > Options > Metadata Directory**.
2. Make a folder `EZ30D` inside its `subaru` folder and copy the files from `EcuFlash/` into it.
3. **Remove or rename older definitions with the same ROM ID.** With two files for one ID you cannot tell which one is used.
4. Start EcuFlash and open your ROM. Top left it should show the ROM ID and groups such as "Fueling - Primary Open Loop".
5. Open a table (double-click), then press **F1** in the table window, or use **Help > Map Help** there: this shows the note with what the table does.

EcuFlash lists the tables of all levels, whatever its own user level is (seen with user level 1). Names of level 1 tables are blue. Read the note before you change something.

The files need no base file. File size may be 160 KB or 192 KB; EcuFlash handles both.

## RomRaider editor
Menu names are those of RomRaider 1.2.0. Older versions call the menu **ECU Definitions > ECU Definition Manager**.
1. **Definitions > Definition Manager > Add**: choose the file for your ROM from `RomRaider/`.
2. Put it above other definitions in the list (**Move Up**), then **Save**.
3. Open your ROM: **File > Open Image**.
4. Set the level with **View > User Level**. RomRaider starts at level 1. **A change to a table above your level is ignored, without a message.** If a value does not change, raise the level.
5. Tables above your level are still in the list, because "List tables that are above my userlevel" is on by default. Turn it off in the RomRaider settings for a shorter list.
6. To change a level 5 table, check that "Save changes made on tables in debug mode" is on in the settings (it is on by default in 1.2.0). Without it, changes to level 5 tables are not saved.
7. **RomRaider does not correct the checksum when it saves with these files.** Correct it before you flash: see [checksum and flashing](FLASHING.md).
8. Labels cut off? Set **Cell Width** in the settings (Table Display) to about 90. The default of 42 is too narrow for our labels.

The files are written for the 192 KB form with the 160 KB addresses marked, as in older definitions for these ECUs. The file reader of RomRaider 1.2.0 loaded all 15 files with their stock ROMs without an error, and its values are the same as ours. In four ROMs we also changed a table and saved a copy with RomRaider's own code: only the wanted bytes changed.

## RomRaider logger
1. **Settings > Logger Definition Location**: choose the file for your ROM from `Logger/`.
2. Cable: a K-line cable (for example Tactrix OpenPort). Connect, ignition on.
3. Names with a `*` are read directly from memory. They only show with the ECU ID of that ROM.

Not tried on a car. If a value looks impossible, trust your gauge, not the logger.

## What we tested
| Tested | Result |
|---|---|
| EcuFlash 1.44, program window | opened all 15 ROMs, each with its own file and without an error; the values we compared in three ROMs were right |
| RomRaider 1.2.0, program window | D6JM000B only: opened, one value changed, saved under a new name and opened again; one byte changed, as it should |
| RomRaider 1.2.0, file reader | all 15 files, all values |

**Not tested:** the other 14 ROMs in the RomRaider window, the logger window, logging on a car, saving from EcuFlash, flashing.
