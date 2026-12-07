# Flash ADC Voltmeter — Lab Completion Checklist

Circuit as built matches the Proteus schematic. This covers what the schematic
omits, plus verification steps.

---

## Part 1 — Parts to add

### A. Segment current-limiting resistors (7 x 330 Ohm) — DO THIS FIRST

The 74LS47 has open-collector outputs. The datasheet requires external
current limiting. Without it the chip sinks far more than its 24 mA rating.

Cut each wire between U5 and the display, insert a 330 Ohm resistor in series:

| U5 pin | Segment | Goes to display pin |
|---|---|---|
| 13 | a | a |
| 12 | b | b |
| 11 | c | c |
| 10 | d | d |
| 9  | e | e |
| 15 | f | f |
| 14 | g | g |

Display common anode pin -> +5 V.

### B. Pull-up resistors (7 x 10 kOhm)

LM339 outputs are open-collector. They pull LOW but cannot drive HIGH.
Add one resistor from each output to the +5 V rail. The output already
connects to its encoder input — just add the resistor to that same node.

| Comparator | Ladder node | Output pin | Encoder pin |
|---|---|---|---|
| U2:C | v7 | 14 | 4  (input 7) |
| U2:B | v6 | 2  | 3  (input 6) |
| U2:A | v5 | 1  | 2  (input 5) |
| U1:D | v4 | 13 | 1  (input 4) |
| U1:C | v3 | 14 | 13 (input 3) |
| U1:B | v2 | 2  | 12 (input 2) |
| U1:A | v1 | 1  | 11 (input 1) |

### C. Decoupling capacitors (4 x 100 nF)

One across each IC's supply pins, legs as short as possible:

| IC | + pin | GND pin |
|---|---|---|
| U1 LM339 | 3  | 12 |
| U2 LM339 | 3  | 12 |
| U3 7404  | 14 | 7  |
| U4 74LS148 | 16 | 8 |
| U5 74LS47  | 16 | 8 |

Note U1/U2 run on +9 V; U3/U4/U5 run on +5 V. Shared ground.

---

## Part 2 — Verification checklist (power OFF)

Confirm each of these with a continuity tester. A floating TTL input reads
HIGH, so an unconnected pin here produces wrong output that looks like a
logic fault.

- [ ] U4 pin 5 (EI) -> GND
- [ ] U4 pin 10 (input 0) -> GND
- [ ] U5 pin 6 (D input) -> GND
- [ ] U5 pin 3 (LT) -> +5 V
- [ ] U5 pin 4 (BI/RBO) -> +5 V
- [ ] U5 pin 5 (RBI) -> +5 V
- [ ] U1 pin 3 and U2 pin 3 -> +9 V
- [ ] U1 pin 12 and U2 pin 12 -> GND
- [ ] U3 pin 14, U4 pin 16, U5 pin 16 -> +5 V
- [ ] U3 pin 7, U4 pin 8, U5 pin 8 -> GND
- [ ] Vin source ground shares circuit ground

Signal path:

- [ ] U4 pin 9  (A0) -> U3 pin 1;  U3 pin 2 -> U5 pin 7 (A)
- [ ] U4 pin 7  (A1) -> U3 pin 3;  U3 pin 4 -> U5 pin 1 (B)
- [ ] U4 pin 6  (A2) -> U3 pin 5;  U3 pin 6 -> U5 pin 2 (C)

Vin to all seven inverting inputs:

- [ ] U1 pins 4, 6, 8, 10
- [ ] U2 pins 4, 6, 8

Ladder nodes to non-inverting inputs:

- [ ] v7 -> U2 pin 9
- [ ] v6 -> U2 pin 5
- [ ] v5 -> U2 pin 7
- [ ] v4 -> U1 pin 11
- [ ] v3 -> U1 pin 9
- [ ] v2 -> U1 pin 5
- [ ] v1 -> U1 pin 7

---

## Part 3 — Bring-up (power ON)

### Step 1 — Rails
Measure +9 V rail and +5 V rail against ground.
Expected: 8.5-9.5 V and 4.75-5.25 V.
If the 5 V rail reads 9 V, stop — the 74LS chips are being over-driven.

### Step 2 — Zener node
Measure the Zener cathode (junction of pot, Zener, R9).
Expected: approximately 7.5 V.
If it reads about 4.7 V you have a 1N4732 fitted, not the 1N4737A.
Everything downstream depends on this.

### Step 3 — Ladder calibration
Disconnect Vin. Measure each node against ground and adjust the pot
until v7 reads 7.00 V.

| Node | Target | Measured |
|---|---|---|
| v7 | 7.00 V | |
| v6 | 6.00 V | |
| v5 | 5.00 V | |
| v4 | 4.00 V | |
| v3 | 3.00 V | |
| v2 | 2.00 V | |
| v1 | 1.00 V | |

Steps should be even to within about 50 mV. Uneven spacing means a
resistor is out of tolerance or a node has a solder bridge.

### Step 4 — Comparator outputs
Set Vin to 3.5 V. Measure each of the seven output pins.

Expected: v1, v2, v3 comparators LOW (under 0.4 V);
v4 through v7 comparators HIGH (above 4.5 V).

Any pin reading between 0.8 V and 2.0 V means its pull-up is missing
or wired to the wrong rail.

### Step 5 — Full sweep
Sweep Vin slowly from 0 to 7.5 V and record where the display changes.

| Vin range | Expected display |
|---|---|
| 0.0 - 0.99 | 0 |
| 1.0 - 1.99 | 1 |
| 2.0 - 2.99 | 2 |
| 3.0 - 3.99 | 3 |
| 4.0 - 4.99 | 4 |
| 5.0 - 5.99 | 5 |
| 6.0 - 6.99 | 6 |
| 7.0 and above | 7 |

Transitions should occur within about 0.05 V of each integer.

---

## Part 4 — Troubleshooting

**Display stuck blank**
D input (U5 pin 6) floating HIGH. TTL floats high, so codes 8-15 are
selected and the 74LS47 blanks. Ground pin 6.

**Display stuck on one digit**
EI (U4 pin 5) not grounded — the encoder is disabled. Ground it.

**Digit flickers or jumps between two values**
Missing pull-ups, or missing decoupling caps. Add both.

**Reading is consistently one step low or high**
Ladder not calibrated. Return to Step 3 and trim the pot.

**Reading correct at low voltages, wrong near 7 V**
Zener not regulating. Check current through the pot — if the Zener is
starved it will not hold 7.5 V.

**Segments dim or chip runs hot**
Segment resistors missing or wrong value. Check Part 1A.
