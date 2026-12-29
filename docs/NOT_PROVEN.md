# What is not proven

Of 24,717 entries, 24,314 are proven, and **403 are not**. The full list, with the reason for each entry, is in [not_proven.csv](not_proven.csv). In the definition files these entries say so in their note, and most have user level 5.

| Reason | Entries |
|---|---|
| Needs a measurement (torque number for the stability control) | 129 |
| Not used in this ROM; a change has no effect | 122 |
| Needs a measurement (a/f sensor chip) | 30 |
| No use found in the program code that we read | 28 |
| Needs a measurement (a/f sensor signal) | 25 |
| Needs a measurement (knock signal) | 15 |
| It depends on a part of the program that we do not describe | 15 |
| Needs a measurement (fuel level) | 15 |
| Needs a measurement (speed input) | 14 |
| Not used in this ROM; no other value has an effect | 8 |
| Member 2 is proven, member 1 is not settled | 2 |

Also open:
- 30 entries do not say yet what a change does.
- 159 entries have a raw number with an unknown unit. Another 70 are halves of a 32-bit number; their note says how to put them together.
- Everything on a real ECU and a real engine.
- Programs: EcuFlash 1.44 opened all 15 ROMs, and the file reader of RomRaider 1.2.0 loads all 15 files with the right values. The RomRaider window was tested with D6JM000B only. Saving from EcuFlash and flashing were not tested.
- The logger files were checked against the emulator, not in a car.

"Proven" means that address, axes, unit, function and the moment of use were confirmed in the program code and in the emulator. About 29 % of the proven entries have their own full test in that ROM. The others have the same program code as an entry that was tested in full in another ROM; for them we also checked in their own ROM that a change has an effect. It is not a measurement on a car.
