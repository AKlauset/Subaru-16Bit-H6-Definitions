# Checksum and flashing

We did not flash an ECU with these files. This page says what the ROM needs, and what to check yourself.

## Before you change anything
1. Read your own ECU, two times, and compare the two files. They must be equal.
2. Keep that file safe in two places. It is your way back.
3. Compare the ROM ID and the size: 163,840 bytes (160 KB) or 196,608 bytes (192 KB).

The definitions name the flash method `wrx02`, the method of the other 16-bit Subaru ECUs of these years.

## The checksum
The ECU adds up its whole program as 16-bit numbers. The sum must be **0x5AA5**.

| File | What is added |
|---|---|
| 160 KB | words from 0x00000 up to and including 0x27FF2 |
| 192 KB | the same, but skip 0x20000 to 0x27FFF; the last word is then at 0x2FFF2 |

The very last word of that range is free to balance the sum; it is different in every ROM. After an edit: new correction = old correction + 0x5AA5 - sum (keep 16 bits).

Our copies of all 15 ROMs give 0x5AA5. For D6JL000C we only had a working copy, not a file we know to be original. Four edited files from other people do not. So saving a file does not always correct it.

**RomRaider does not correct it with these files.** After a change saved with RomRaider 1.2.0 the sum was wrong in 4 of 4 tests. Never flash a file saved there before you have corrected the checksum (rule above) and checked it with the script below. The rule gave 0x5AA5 in all four files.

Whether your flash tool corrects it while writing: **not tested by us**. Check it: read the ECU back after flashing and add up the file.

A small check in Python (reads only):
```python
import sys
b = open(sys.argv[1], 'rb').read()
if len(b) == 196608: b = b[:0x20000] + b[0x28000:]
s = sum(int.from_bytes(b[i:i+2], 'big') for i in range(0, 0x27FF4, 2)) & 0xFFFF
print(hex(s), 'good' if s == 0x5AA5 else 'NOT good')
```

## While flashing
Strong battery with a charger, everything else in the car off, laptop on mains power, no sleep mode. Do not touch anything until the tool says it is done.

## After a change
- Change one thing, then log: mixture, knock correction, coolant temperature.
- Learned fuel and knock values stay in the ECU. Reset them after a change, or you see the old correction.
- Go back to the stock file when something is strange.
