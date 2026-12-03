# Thought process

Anything marked **Inferred** is reconstructed from the evidence and should be confirmed or rewritten.

## From parts to a project

I went through a handful of iterations before I found ZSWatch (**Told**). The bench photo lines up what is left: a display module, a board out of a finished smartwatch, a bare ZSWatch PCB and a populated one (**Photo**).

Read left to right, they tell a likely story (**Inferred**):

| Attempt | What it offers | Where it falls short |
|---|---|---|
| Display module | Easy screen to drive | Not a watch: no battery, radio or sensors of its own |
| Donor watch board | Already watch-sized | Closed design, undocumented firmware |
| Bare ZSWatch PCB | Open design, right size | Very fine parts to place by hand |
| Populated ZSWatch PCB | Open design, parts already placed | Needs wiring, battery, case and firmware |

## Decisions

### 1. Use an open design

ZSWatch publishes both hardware and firmware. On Nov 5 I had its site open at the bench. (**Photo**)

### 2. Buy the board populated

The main board came assembled, and I did the wiring and battery soldering (**Told**). Hand assembly is hard: in 2023 the ZSWatch creator needed three attempts at the first version because of shorts under the module (**Source**). That is a good reason to buy it populated, though I have not recorded whether it was mine.

### 3. Make the case thinner

In Dec 2024 the electronics stuck out below the case. The note on the CAD says to raise the whole assembly to a line on the bezel and save about 3 mm (**Photo**). If the 14.6 mm measurement is the stack being shortened, that would bring it to roughly 11.6 mm (**Inferred**).

### 4. Compare batteries

Three cells appear, from a small 0.85 Wh pouch to a Samsung 1.81 Wh cell (**Photo**). More capacity means longer life but a bigger case, and the two cells charge to different voltages. See [battery safety](battery-safety.md).

### 5. Build a dock instead of buying one

A magnetic 5-pin connector was joined to a micro-USB breakout (**Photo**).

### 6. Test screens in the real case

A lit display was placed in a print before all the supports were cleaned out (**Photo**). That checks the window size early (**Inferred**).

## Still to write in my own words

- What did I want this watch to do that bought ones do not?
- What made me drop each earlier iteration?
- How did I find ZSWatch?
- What is blocking the final assembly?
