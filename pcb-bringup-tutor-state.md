# Socratic Tutor: Saved State — PCB Bring-Up

## How to resume
Paste this file into a new session and say: "resume from: this file" (using the socratic-tutor skill if available).
The tutor should restore the skill map below, keep strict evaluation rules, ask ONE question at a time,
and pick up with the **pending question** at the bottom.

## Source material
Cadence blog: "The Definitive Guide to PCB Bring-Up" (Oct 2023)
https://resources.pcb.cadence.com/blog/the-definitive-guide-to-pcb-bring-up

Summary of the guide (paraphrased), used as the curriculum:

1. **Physical inspection (power off, no code)**
   - Continuity: each power rail should be ~0 Ω from regulator output to IC power pins; separate rails should read very high/OL to each other (unless a resistor divider joins them).
   - Fab defects (microscope): burrs, haloing, scratches/opens, delamination, crazing, copper bridges, bow/twist, missing or wandered drills (Class 3: no breakout, ≥2 mil annular ring; Class 2: breakout up to 90° allowed). Tape test for copper adhesion.
   - Assembly defects: tombstoning, cold joints, solder bridges, wrong parts, wrong orientation. Prefer assembler-sourced parts over consigned.
2. **Power supply setup (not connected yet)**: verify polarity and no shorts; verify supply voltage with a meter; set current limit (or inline fuses on unprotected sources); decide how to handle floating ground.
3. **First power-on**: thermal camera for hot spots (cut power immediately if found); measure rails vs ground; check oscillator frequency with near-field probe (wrong clock breaks UART timing); confirm JTAG pinout/cable fit (e.g. Tag-Connect); pre-flash thermal profile.
4. **First programming**: match programmer voltage to board (1.8/3.3/5 V); read and back up existing firmware; add abundant debug prints; open debug port or USB-UART (e.g. CP2102N + PuTTY); toggle a GPIO to prove control; post-flash thermal profile (delta ≈ firmware power use).
5. **When things go wrong**: prove the toolchain on a vendor eval kit first, removing it as a failure point.

## Skill map (levels 0–5: 0 unaware · 1 heard of it · 2 can follow along · 3 can do with help · 4 independent · 5 can teach/edge cases)

```
Topic: PCB Bring-Up                      overall: ███░░░░░░░ 26%
-----------------------------------------------------------------
1 Continuity checks     [████░░░░░░]  2/5  <- current focus
2 Fabrication defects   [██░░░░░░░░]  1/5  (not tested yet)
3 Assembly defects      [██░░░░░░░░]  1/5  (not tested yet)
4 Power supply setup    [██░░░░░░░░]  1/5
5 First power-on checks [██░░░░░░░░]  1/5
6 First programming     [██░░░░░░░░]  1/5
7 Troubleshooting       [████░░░░░░]  2/5
-----------------------------------------------------------------
```
Target: 4/5 on every subskill, then a final mixed assessment.

## Diagnostic results and misconceptions
- **Continuity (Q1):** Learner said a 2 Ω reading between separate 3.3 V and 1.8 V rails meant they were "electrically separated." Misconception: low resistance = isolation. Also initially said two unconnected wires read 0 Ω.
  - *Since corrected with guidance:* learner now reasons that no path → very high / infinite resistance (meter shows OL); 2 Ω ≈ near-short between rails; powering it would push large current (~0.75 A) and heat, stress the regulators, and put ~3.3 V on 1.8 V parts (likely destroying them). Not yet shown in unprompted recall → held at 2/5.
- **Power supply setup (Q2):** Asked what to check on the bench supply before connecting; learner said "AC vs DC" and "constant voltage vs constant current mode." Missed: set the correct output voltage (and verify polarity) and set a current limit, and the *why* behind each. Not yet taught.
- **First power-on (Q3):** Rails good, JTAG flashing works, but no UART output. Learner guessed "UART is faulty, run internal checks." Missed the guide's point: a wrong or non-running clock/oscillator throws off baud timing; check frequency with a scope / near-field probe. Not yet taught.
- **Troubleshooting (Q4):** Why buy the eval kit early? Learner said to write checkout firmware ahead of time. Partially right; missed the main point: it proves the toolchain works, removing it as a failure point during bring-up. Not yet taught.

## Covered so far
- Subskill 1 (continuity): what resistance means, OL = open/no connection, interpreting low resistance between rails as a short, consequences of powering a rail-to-rail short.

## Suggested next steps
1. Get an answer to the pending question (unprompted check for subskill 1); if it's solid, try an edge case (e.g. why a rail-to-GND reading may start low and climb, because decoupling caps are charging) before raising subskill 1 to 3–4.
2. Then move to subskill 4 (power supply setup), using the Q2 gaps.
3. Then subskill 5 (clock → UART misconception from Q3).
4. Interleave a surprise review of subskill 1 later.

## Pending question (asked, not yet answered)
> You put one probe on the 3.3 V regulator's output pin and the other on the microcontroller's VDD pin; they're connected by a trace on the board. What reading do you expect on a good board, and what would it mean if the meter showed OL instead?

(Expected: ~0 Ω / near-zero; OL means an open: broken or scratched trace, missing via or drill, cold joint or lifted pin, so the chip wouldn't get power.)
