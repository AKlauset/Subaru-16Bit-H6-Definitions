# How the maps work (EZ30D, 16-bit ECU)

This guide explains how the ECU picks its maps and combines them, from sensor to injector, spark and idle valve. Numbers are the stock numbers of **D6JM000B** (automatic). Names in **bold** are the names in the definition files. The other 14 ROMs work in the same way, but their numbers differ and a few functions are missing or extra.

**Other ROMs:** up to 22 of the tables named here are missing or have another name in D6PB020B and D6PC000B, and up to 14 in D6QH000B and D6QK000B. When you do not find a name, do not guess: read the notes in the definition file of your ROM.

**How sure is this?** It comes from reading the program and from running the unchanged ROM in an emulator. Nothing here was measured on a running engine.

**Test Mode** in a name: the ECU uses this value only while a dealer tester or the test plug has put it in test mode. In normal driving it does nothing.

## 1. The idea
```
 sensors --> load (manifold pressure) and rpm
                |--> base pulse x VE x corrections --> injectors
                |--> base timing + corrections -----> coils
                |--> EGR, purge, intake valve
 throttle, coolant --> idle valve
```
The engine has **no air flow meter**. The ECU works out the air from manifold pressure and rpm (speed density). So "Engine Load" on an axis is absolute manifold pressure in kPa: about 30 at idle, about 100 at full throttle at sea level.

Between two cells the ECU interpolates. Outside the axis it uses the last cell.

## 2. Fuel
### The formula
> injector pulse = base pulse x VE x outside pressure x intake air x rpm change x closed loop x enrichment
> injector on time = pulse + latency

| Factor | Table | Neutral |
|---|---|---|
| base pulse, ms | **Initial Fuel Load (Injector Scaling)**, by load | |
| VE | **Volumetric Efficiency**, load x rpm | 1.0 |
| outside pressure | 1 + **Atmospheric Pressure Correction** x **Manifold Pressure Compensation** | 1.0 at sea level |
| intake air | **Fuel IAT Compensation** | 1.0 |
| rpm change | **Idle Fuel Correction (RPM Change)** | always 1.0 in the stock ROM |
| closed loop | A/F sensor correction x learned correction | 1.0 |
| enrichment | the sum in the next part | 1.0 |
| latency, ms | **Injector Latency**, by battery voltage | |

### Worked example: 3,000 rpm, 65 kPa, warm, closed loop off
| Step | Value |
|---|---|
| base pulse at 65 kPa | 6.440 ms |
| x VE | 0.9545 |
| x outside pressure (101.5 kPa) | 1.000 |
| x intake air (30 degrees C) | 1.0059 |
| x closed loop | 1.000 |
| x enrichment | 1.1011 |
| **= pulse by hand** | **6.81 ms** |
| pulse in the emulator | 6.78 ms |
| + latency at 14 V | 0.552 ms |

Full load, 5,000 rpm and 95 kPa: 9.97 ms x 1.307 x 1.0059 x 1.3062 = **17.12 ms** (emulator 17.14 ms). The enrichment 1.306 comes from **Primary Open Loop Fueling A**: the map says air/fuel ratio 11.23, and 14.7 / 11.23 = 1.309. The knock advance of 0.35 degrees moves it a little towards **Primary Open Loop Fueling B**, which says 11.40.

At idle, 750 rpm, 32 kPa, 40 degrees C: 2.818 ms x 0.7284 x 1.0059 x closed loop 1.3516 x enrichment 1.1367 = **3.17 ms** (emulator 3.14 ms). The large closed loop value comes from the simple test engine in the emulator, not from a real one.

This sum was done for 142 running points: 135 agree with the emulator within 1 %, the worst is 2 % off (very short pulses, where the ECU rounds more).

### Enrichment: these are added, then multiply the pulse
- **High load:** **Primary Open Loop Fueling A** and **Primary Open Loop Fueling B**, both load x rpm. Without knock correction the first one is used. As knock control adds timing the ECU moves towards the second one. When it takes timing away, it moves past the first one in the other direction. Always change both.
- **Correction for coolant:** **Primary Open Loop Fueling Compensation (ECT)**. **Lower limit by throttle:** **Open Loop Minimum Enrichment (Throttle)**.
- **Full throttle:** **Open Loop WOT Enrichment (RPM)** takes over from the high load maps.
- **Cold engine:** **Warm-Up Enrichment (ECT)**, **Warm-Up Enrichment RPM Curve**, **Warm-Up Enrichment MAP Factor**.
- **After the start:** two parts that fade out. The first starts from **After-Start Enrichment 1 Initial Start 1A** or **After-Start Enrichment 1 Initial Start 2A**, the second from **After-Start Enrichment 2 Initial Start 1A** and **After-Start Enrichment 2 Initial Start 1B** together (first cranking) or **After-Start Enrichment 2 Initial Start 2A** and **After-Start Enrichment 2 Initial Start 2B** together (repeated cranking). They fade at different rates and the larger one counts. The second is held for **After-Start Enrichment 2 Hold Time (ECT)** and then fades.
- **Poor start:** after a start with rpm too long below the target the ECU assumes heavy fuel and uses the Alt tables as well.
- **Hot engine:** Hot Engine Enrichment works only with a hot engine, the throttle past its limit, and after the manifold pressure has been above the limit Hot Engine Enrichment High Load MAP for 20 s. A short pull does not reach it.
- **Throttle and load changes:** see below.
- **EGR:** while the EGR valve is open, **EGR Fuel Compensation** takes fuel away. Its value is scaled by outside pressure (**EGR Fuel Compensation Barometric Factor**), smoothed, and added to the other enrichment terms, not multiplied with them.

### Cranking
The normal formula is not used. The pulse is **Cranking Fuel Injector Pulse Width A (ECT)** or **Cranking Fuel Injector Pulse Width B (ECT)**, times the corrections for pressure **Cranking Fuel IPW Compensation (MAP)**, rpm **Cranking Fuel IPW Compensation (RPM) A** / **Cranking Fuel IPW Compensation (RPM) B** and throttle **Cranking Fuel IPW Compensation (Throttle)**. With the throttle wide open the throttle factor is 0: that is the flood clear function. The ECU leaves this mode above the rpm in **Cranking Flag Release RPM vs ECT**.

Table B is for repeated cranking without the ECU having powered down (it powers down 4 to 180 s after key off), if the engine had passed 300 rpm or the starter had run 0.5 s. A normal hot start uses table A.

### Tip-in
A fast throttle opening fires one **extra** pulse on all six injectors. It does not make the normal pulse longer.
> extra pulse = **Throttle Tip-in Enrichment** x **Tip-in Enrichment Compensation (RPM)** x **Tip-in Enrichment Compensation (Vacuum)** x **Tip-in Enrichment Compensation A (ECT)**

When manifold pressure rises or falls, the normal pulse also changes for a short time: **Transient Fuel Ch1 Gain (ECT) - Load Rising** and **Transient Fuel Ch1 Gain (RPM) - Load Rising** when it rises, **Transient Fuel Ch1 Gain (ECT) - Load Falling** and **Transient Fuel Ch1 Gain (RPM) - Load Falling** when it falls.

### Fuel cuts
| Cut | Table |
|---|---|
| Closed throttle, above an rpm | **Decel Fuel Cut RPM Threshold (ECT)**, after the delay **Decel Fuel Cut Delay (Neutral)** (neutral) or **Decel Fuel Cut Delay (In Gear)** (in gear) |
| Rev limit | **Rev Limit (Fuel Cut)** |
| Too long at high rpm | **High RPM Timer On / Off RPM**, **High RPM Timer Limits** |
| Speed limit | **Speed Limiting (Fuel Cut) - AT** |

## 3. Closed loop
Closed loop holds the measured lambda at a target:
> target = 1 - **CL Fueling Target Compensation (ECT)** + **CL Fueling Target Compensation (Load)(AT)**, kept within **Closed Loop Fueling Target Limits**

Example at 1,500 rpm and 45 kPa: at -20 degrees C the target is 0.945 (emulator 0.945), warm it is 1.00. This was right in all 97 running points up to 4,000 rpm.

It is **off**:
- below the coolant temperature **CL Minimum ECT**, and for a time after the start **CL Startup Lockout (ECT at start)**;
- above the rpm in **Open Loop Switch RPM Hysteresis**: off above 4,400, on again at 4,200;
- while the car brakes on the engine: **Open Loop Switch Manifold Vacuum Hysteresis**;
- while high load enrichment is asked for. The change is delayed by **CL to OL Delay**, watched by **CL to OL Transition with Delay (Throttle)** and **CL to OL Transition with Delay (Base Pulse Width)**.

What closed loop keeps correcting is **learned** in 6 x 6 areas per bank, by rpm **A/F Learning RPM Breakpoints** and load **A/F Learning MAP Breakpoints**. The learned value is also used in open loop, but not while cranking. So a wrong VE map is hidden in part by learning: reset the learned values after you change it.

## 4. Spark
> timing = base + coolant + intake air + knock + small corrections, kept within **Total Timing Upper and Lower Limit**

**Which base map:**
| Situation | Map |
|---|---|
| Driving | **Base Timing (Main)** |
| Driving, variable intake valve switched | **Base Timing (Variable Intake Valve)** |
| EGR open | **Base Timing (EGR) 1**, or **Base Timing (EGR) 2** with the intake valve switched |
| Idle in neutral | **Base Timing Idle (Neutral)** |
| Idle in gear | **Base Timing Idle (In-Gear)(Above Speed Threshold)** or **Base Timing Idle (In-Gear)(Below Speed Threshold)**, by speed |
| While cranking | none: fixed 10 degrees before top dead centre |

If you change timing for a load and rpm area, change it in **all four** driving maps.

**Corrections:** **Timing Compensation (ECT)** (at idle **Timing Compensation Idle (ECT)**), **Timing Compensation (IAT)**, tip-in **Tip-in Timing Retard (RPM)** x **Tip-in Timing Retard Factor (Vacuum)**, per cylinder **Timing Compensation Cylinder 6 (RPM)** and five more, start **Timing Startup Ramp Ceiling (RPM)** and **Timing Startup Ramp Ceiling (ECT at Start)**, gear shifts.

**Knock control** can add timing up to **Knock Correction Advance Maximum**, and takes it away when it hears knock. With good fuel the engine therefore runs base **plus** that table.

| Example | Map | Base | Coolant | Knock | Total by hand | Emulator |
|---|---|---|---|---|---|---|
| 3,000 rpm, 65 kPa, 88 C | Base Timing (Main) | 35.9 | 0.0 | 0.0 | 35.9 | 35.9 |
| 5,000 rpm, 95 kPa, 88 C | Base Timing (Main) | 17.3 | 0.0 | 0.35 | 17.6 | 17.6 |
| 2,000 rpm, 45 kPa, 88 C | Base Timing (EGR) 1 | 50.0 | 0.0 | 0.0 | 50.0 | 50.0 |
| Idle 750 rpm, 40 C | Base Timing Idle | 15.2 | 4.9 | 0.0 | 20.1 | 20.1 |

All in degrees before top dead centre. The base map was right in 122 of 122 driving points and the total in 142 of 142.

**Coils:** charging time is **Ignition Coil Dwell**, by battery voltage and rpm.

## 5. Idle
> idle valve = base air + feedback + learned value + extras, kept within **Idle Valve Command Minimum (ECT)** and **Idle Valve Command Maximum (ECT)**

- **Base air** by coolant: **Idle Valve Base Airflow A (ECT)**, **Idle Valve Base Airflow B (ECT)**, **Idle Valve Base Airflow C (ECT)** and **Idle Valve Base Airflow D (ECT)**. They follow the same rule as the target tables A to D below.
- **Feedback:** **Idle Speed Feedback Correction (RPM above target)** when the engine runs too fast, **Idle Speed Feedback Correction (RPM below target)** when it runs too slow.
- **Extras:** start **Idle Airflow Startup Compensation (ECT)** and **Idle Airflow Startup Compensation (IAT)**, air conditioning **Idle Airflow A/C Adder vs ECT (A/C Pressure Low)** / **Idle Airflow A/C Adder vs ECT (A/C Pressure High)**, power steering, open throttle **Idle Air Control Term (Rel. Throttle x RPM)**.
- **Target rpm** in normal running: **Idle Speed Target D (AT)**. **Idle Speed Target A (AT)** and **Idle Speed Target B (AT)** apply from the start until the first throttle opening or gear; so a warm engine idles at 700 rpm after a start and at 600 rpm once it has been driven. The target never goes below the minimums for air conditioning **Min Idle Speed A/C (AT)** and electrical load **Min Idle Speed High Electrical Load (AT)**. In gear it drops by **Idle Target In-Gear Drop, No Load Input**.

Example, warm idle at 88 degrees C: base air 26.0 % + feedback and limits 16.1 % + learned 36.0 % = **78.1 %** (emulator 78.1 %). The sum was right in all 142 points; in five of them the valve was at its 100 % limit. The large feedback comes from the test: the engine speed was fixed, so the ECU kept pushing.

## 6. Other outputs
- **EGR:** wanted opening **EGR Target (Load x RPM)**, by load and rpm. Only warm, at part load, throttle open, and below the top speed in **EGR Maximum Vehicle Speed (On Again Below / Off At or Above)** (stock: off at 128 km/h, back on below 123).
- **Variable intake valve:** switches at **Variable Intake Valve Switch RPM** or by vacuum **Variable Intake Valve Manifold Vacuum Hysteresis**.
- **Radiator fans:** coolant **Radiator Fan Modes (ECT)**, speed **Radiator Fan Modes (Veh. Speed)** and air conditioning together pick off, low, mid or high in **Radiator Fan Switching Determination (Modes)**.
- **Purge valve:** **Canister Purge Duty Map**. The fuel it brings is taken off the injector pulse.

## 7. What to change for what
| Goal | Change | Remember |
|---|---|---|
| Other injectors | **Initial Fuel Load (Injector Scaling)**: old value x old flow / new flow. **Airflow Constant (Injector Size)**: x new flow / old flow. **Injector Latency**: from the injector's data | Cranking and tip-in pulses are separate times: scale them too. See the list below |
| Mixture at part load | **Volumetric Efficiency** | Learning hides small errors |
| Mixture at full load | **Primary Open Loop Fueling A**, **Primary Open Loop Fueling B** and **Open Loop WOT Enrichment (RPM)** | Knock control moves between the first two |
| Timing | all four driving maps | **Knock Correction Advance Maximum** comes on top |
| Rev limit | **Rev Limit (Fuel Cut)** | **High RPM Timer On / Off RPM** can cut earlier (user level 2; four ROMs do not have it, see below) |
| Idle speed | **Idle Speed Target D (AT)** and the other targets | The minimum speeds still count |
| Engine without EGR | both values of **EGR Minimum ECT (Off At or Below / On Above)** to the highest value | EGR then never starts, and the ECU uses the normal timing maps (emulator, D6JM000B and D6PB020B). Do not only set **EGR Target (Load x RPM)** to 0: that closes the valve, but D6JM000B keeps the higher EGR timing: 50.0 instead of 39.4 degrees at 2,000 rpm and 45 kPa in the emulator. D6PB020B does not; the other ROMs were not run. What the EGR trouble code test does then was not tested |

### Other injectors: the rest of the list
Not all of these are shown at a low user level; the level stands behind each name. The tables in the row above are level 1, and so are the cranking and tip-in pulses, except Cranking Fuel Injector Pulse Width C (level 2; D6QB001A, D6QD001C and D6QF000A only).
- Torque Estimate Gain (**level 5**) x new flow / old flow, and Torque Estimate Friction Offset (level 3) x old flow / new flow. Without this the engine torque the ECU works out for the gearbox and the stability control is too low.
- In D6HB200A, D6PB020B, D6PC000B, D6QB001A, D6QD001C, D6QF000A, D6QH000B and D6QK000B: the four fuel pump limits by injector pulse (level 3) x old flow / new flow.
- CL to OL Transition with Delay (Base Pulse Width) (level 2) and Decel Cut Recovery Extra Pulse Width (level 3) x old flow / new flow.

The combined change was run in the emulator in five states, not on an engine.

### Settings that four ROMs do not have
D6PB020B, D6PC000B, D6QH000B and D6QK000B have no entry for about 200 settings that the others have, because there they are fixed numbers in the program. Among them: Airflow Constant (Injector Size), Open Loop Switch RPM Hysteresis, High RPM Timer On / Off RPM, Total Timing Upper and Lower Limit, Radiator Fan Modes (ECT) and (Veh. Speed), CL Minimum ECT. With other injectors the airflow the ECU calculates stays wrong in these four ROMs.

### Misfire test
"Induced Misfire Test" settings can take the spark away from a cylinder on purpose. Leave them at stock (255 = off).

Change one thing at a time, in small steps, and log it. Too much timing or too little fuel at high load can break the engine.
