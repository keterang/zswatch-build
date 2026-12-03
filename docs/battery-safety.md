# Battery safety

| Cell | Label | Concern |
|---|---|---|
| Small pouch | 352727, 3.7 V, 0.85 Wh (reads as 230 mAh) | **Visible dents and creases** |
| Samsung EB-BR800ABU | 3.85 V nominal, 4.4 V charge, 472 mAh, 1.81 Wh | Different charge voltage from standard cells |
| Third cell | HE3012142734, 04-2031 | Capacity and voltage not visible |

| Dented cell | Samsung cell |
|---|---|
| ![Dented](../media/2026-11-05_174002_lipo-230mah-dented.jpg) | ![Samsung](../media/2026-11-05_174045_galaxy-battery-label.jpg) |

## Rules for this build

1. **Do not charge or use the dented cell.** A damaged pouch can short inside. Take it to battery recycling.
2. **Match the charger to the cell.** A standard 3.7 V cell charges to 4.2 V. Charging it to 4.4 V is dangerous. A 4.4 V cell on a 4.2 V charger is only underfilled.
3. **Find out what the board charges to** before connecting any cell. My board's charge voltage is not recorded.
4. **Check the 4.26 V reading.** The Nov 5 screen showed `BAT(V)=4.26`. That is above full for a standard cell and within range for the Samsung cell behind it. The reading could also be off. Measure with a meter.
5. **Keep the protection circuit.** Salvaged cells can lose it when the original connector is cut. Confirm before relying on one.
6. **Solder fast, one lead at a time,** and never on the pouch.
7. **Leave room in the case.** Nothing sharp, such as leftover support or screw tips, should press on the cell.

The Samsung part is the battery for the 46 mm Galaxy Watch (SM-R800), per iFixit's listing, which gives the same 472 mAh, 3.85 V and 1.81 Wh. (**Source**)
