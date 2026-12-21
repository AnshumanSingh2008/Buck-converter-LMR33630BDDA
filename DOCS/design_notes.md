# Design Notes: Adjustable 3 A Buck Converter (LMR33630BDDA)

**Status:** design complete, board not yet built or tested. Everything below is design intent and calculation. Thermal and EMI statements are estimates.


## 1. Specification

 Item  Value

 Input :  24 V nominal, through a screw terminal |
 Output : Adjustable, intended 5 V to 22 V (calculated trimmer range 3.0 V to 22.05 V)  Maximum output current 3 A
 Regulator : Texas Instruments LMR33630BDDA, 8-pin HSOIC, 1.4 MHz switching |
 Input protection :  5 A slow-blow fuse, then P-channel MOSFET reverse-polarity protection |
 Board : 56.71 mm (X) x 36.49 mm (Y), area : 20.7 cm², 4 layers, 2 oz outer copper |

Power path, in order: input terminal -> fuse -> reverse-polarity MOSFET-> bulk capacitor -> ceramic input capacitors-> 220 nF bypass capacitor -> IC VIN pin.

Output path: SW pin -> inductor -> output capacitors -> output terminal. The feedback divider on pin 5 sets the output voltage.

## 2. Input connection

Screw terminals are used for the input and output so that wires can be connected without soldering. The board is meant to be plug and play.

- **Part:** KF301-2P, 2 positions, 5.08 mm pitch.
- **Current rating:** listings quote up to 10 A. KF301 is a generic part made by many suppliers, and the figure comes from distributor listings rather than a manufacturer datasheet, so it is treated as unverified and the design does not rely on it. It stays well inside that figure: the fuse limits the current to 5 A, and the worst-case operating current is about 3.1 A at the input and 3 A at the output.
- **Practical limits:** the real current capacity depends on the manufacturer, the wire gauge and how well the screw is tightened. Use wire rated for at least the fuse current (for example 20 AWG or thicker). The solder pads and the 2 mm traces behind the terminals are adequate for a 5 A fuse.

## 3. Fuse

**Part:** Littelfuse 0452005.MRL, slow-blow, 5 A.

- **Purpose:** protects the wiring, the board and the source against overcurrent and short circuits. It sits first in the power path so that everything downstream is protected.
- **Why slow-blow:** the bulk and ceramic capacitors draw a short inrush current when the supply is connected. A slow-blow fuse tolerates that without a incorrect blow and still opens on a sustained overload.
- **Why 5 A:** the worst-case input current is about 3.1 A (22 V x 3 A = 66 W at roughly 90 % efficiency from 24 V). 5 A leaves margin for inrush and tolerance. It is also below the continuous capacity of the 2 mm power trace (see section 9), so the fuse, not the copper traces is the weakest link.
- **Footprint:** the standard KiCad libraries have no matching footprint, so a custom footprint (`custom_fuse_footprint`) was drawn from the datasheet.
- **Voltage rating:** 125 V, highly above the 24 V supply.
- **Limitation:** the fuse does not protect against reverse polarity. A reverse supply can drive current through the body diodes and capacitors before the fuse opens. For this purpose a reverse polarity logic is used.

## 4. Reverse-polarity protection

**Parts:** IRF4905STRLPBF (P-channel MOSFET, D2PAK), a 1N4742A Zener diode (12 V, 1 W) and a 47 kΩ gate resistor.

**Arrangement:** drain toward the input (fuse side), source toward the load (bulk capacitor and IC), gate pulled to GND through the resistor, Zener across gate and source (cathode on the source, anode on the gate).

- **Correct polarity:** the gate sits near 0 V while the source is near VIN, so Vgs is about minus VIN and the MOSFET turns fully on. The conduction loss is only I²R. With about 20 mΩ of on-resistance and 3 A, that is roughly 0.18 W, much less than a diode's forward drop would cost.
- **Reversed polarity:** the gate and source stay near 0 V, so the MOSFET stays off and its body diode is reverse-biased. Nothing reaches the circuit. The -55 V drain-source rating covers a reversed 24 V supply with margin.
- **Why the Zener is required:** the gate-source rating of this MOSFET is about 20 V, and at 24 V input Vgs would reach -24 V. The Zener clamps the gate-source voltage to its breakdown voltage, which must be low enough to stay inside the rating and high enough for full enhancement (roughly 10 V to 15 V). The 12 V of the 1N4742A (±5 %, so 11.4 V to 12.6 V) satisfies both and leaves about 7 V of margin to the 20 V rating.
- **Why the resistor is needed, and why 47 kΩ:** it limits the current through the Zener when it clamps: I = (VIN - Vz) / R. At 24 V with a 12 V Zener, I = 12 V / 47 kΩ, about 0.26 mA, so the resistor and the Zener each dissipate only about 3 mW. The resistor also charges the MOSFET's gate capacitance (a few nF), so the gate time constant is on the order of 0.1 ms to 0.2 ms. During that short time the body diode carries the current, which is harmless. At 24 V the Zener runs close to its knee current, so its clamp voltage may sit slightly below 12 V, which is still enough for full enhancement.
- **Why it sits before the bulk capacitor:** the electrolytic capacitor never sees a reversed voltage.
- **Layout:** the D2PAK tab is the drain, so it is a VIN copper area. It is not connected to GND.

## 5. Input capacitors

 Part | Value | Role :
 Bulk capacitor (through-hole, electrolytic) | 100ZLJ220M (Rubycon ZLJ series): 220 µF, 100 V | Energy storage for load steps. Its moderate ESR also damps the resonance between the input wiring inductance and the low-ESR ceramics. |
 Two ceramic capacitors in parallel | 10 µF, 50 V, X5R each | Supply the switching ripple current. The datasheet lists this input capacitance. |
 Bypass capacitor | 220 nF, 100 V, X7R | Placed as close as possible to the VIN pin to keep the hot loop area as small as possible. It supplies the fastest current edges, which the larger capacitors are too slow for. |

- **Bulk capacitor details:** distributor listings for the 12.5 x 25 mm version of this part give an impedance of about 47 mΩ at 100 kHz and a ripple-current rating of about 2.2 A at 100 kHz. The worst-case ripple current in the whole input capacitor bank is about half the load current, 1.5 A (at 12 V out), so even if the bulk capacitor carried all of it, it would stay below its rating. In practice the ceramics carry most of it. The 100 V rating is far above the 24 V input, and 220 µF is above the 20 µF to 100 µF the datasheet calls usually sufficient for input damping.
- **Order along the VIN path:** bulk, then ceramics, then the 220 nF bypass, then pin 2. The current passes through each capacitor on the way to the IC, with the smallest capacitor closest to the pin.
- **Ceramic derating:** Class 2 ceramic capacitors lose capacitance under DC bias. A commonly quoted estimate is about 10 % loss at 10 % of the rated voltage and about 60 % at 50 %. At 24 V the 50 V parts run at about 48 % of their rating, so each 10 µF capacitor is expected to keep roughly 4 µF, which gives about 10 µF to 12 µF in total for the pair. This is an estimate, not a measured value. The datasheet requires at least 10 µF of ceramic capacitance at the input, so this estimate sits right at the limit. The 50 V and 100 V ratings leave plenty of voltage margin for a 24 V input, and X5R is rated to 85 °C. 

## 6. Buck regulator

**LMR33630BDDA** is a synchronous step-down converter with integrated power MOSFETs. It accepts 3.8 V to 36 V at the input and delivers up to 3 A, with an output range of 1 V to 24 V. It uses peak-current-mode control with integrated compensation.

- **Why this part:** high efficiency, compact solution, and simple layout. The integrated MOSFETs remove the need for an external catch diode or switch.
- **Why the 1.4 MHz option ("B"):** the higher switching frequency allows a smaller inductor and smaller output capacitors, which suits a compact board. The cost is higher switching loss.
- **DDA package MOSFETs:** about 95 mΩ (high side) and 66 mΩ (low side) typical.
- **Dropout behavior:** at the top of the range (22 V from 24 V, about 92 % duty cycle) the device lowers its switching frequency automatically to extend the duty cycle, up to a specified maximum of 98 %. This is feasible, but the headroom is small, since voltage drops across the fuse, MOSFET, high-side switch and inductor all reduce the effective voltage. To be confirmed by measurement when the board is tested.
- **Enable pin and power-good:** EN is tied to VIN, taken from the input capacitor rail after the protection stage, so the converter starts as soon as the input rises above its enable and undervoltage-lockout thresholds. No external UVLO divider is used, and the datasheet allows EN to be tied directly to VIN. PG is an open-drain output with a 100 kΩ pull-up resistor to the VCC pin, routed on In2.Cu. The datasheet allows this: it says the VCC pin should generally not be loaded, but that it may supply the power-good pull-up, and it suggests 100 kΩ. When PG is low the pull-up draws about 5 V / 100 kΩ = 50 µA, well under the 5 mA DC limit on the PG pin. 

## 7. Output voltage setting

The feedback divider sets the output. The reference voltage is nominally 1 V.


VOUT = VREF x (1 + Rt1 / Rb_total)
Rb_total = Rb1 + trimmer
Rt1 = 22.1 kΩ, Rb1 = 1.05 kΩ, trimmer = 10 kΩ
Trimmer needed for a given output: R_trim = Rt1 / (VOUT - 1 V) - Rb1


| Trimmer | Rb_total | VOUT |
 
| 0 Ω     | 1.05 kΩ   | 22.05 V |
| 0.96 kΩ | 2.01 kΩ   | 12.0 V  |
| 1.71 kΩ | 2.76 kΩ   | 9.0 V   |
| 4.48 kΩ | 5.53 kΩ   | 5.0 V   |
| 8.56 kΩ | 9.61 kΩ   | 3.3 V   |
| 10 kΩ   | 11.05 kΩ  | 3.0 V   | 

- **Why these values:** with Rb1 = 1.05 kΩ the top of the range is about 22 V, and the 10 kΩ trimmer covers 5 V with some range below it. The trimmer's tolerance (typically ±20 %) means the dial position must not be trusted. Adjust by measuring the output.
- **Low divider impedance:** the resistance seen by the FB pin is only about 1.0 kΩ to 7.4 kΩ. A low impedance makes the node less sensitive to coupled noise (the same injected current produces a smaller voltage). The divider draws about 0.1 mA at 3 V and about 1 mA at 22 V, which is negligible against a 3 A converter.
- **Cff1 is not fitted:** the datasheet only calls for a feed-forward capacitor when the top resistor is very large. The footprint is kept in case it is needed later.
- **Trimmer wiring:** the wiper is tied to one end, so a lost wiper contact can only raise the resistance to the trimmer's maximum. It can never leave the divider open, which would push the output voltage up.
- **Warning:** the 0 Ω end of the trimmer gives about 22 V, and the output changes quickly with small movements there. Output capacitors and the load must be rated for the highest voltage the trimmer can set.

## 8. Inductor and output capacitors

**Inductor:** SRN8040TA series, 6.8 µH, semi-shielded, saturation current 5.6 A, RMS current 5.1 A, DCR 25 mΩ.

- **Saturation margin:** the IC's high-side current limit is 3.85 A minimum, 4.5 A typical and 5.05 A maximum (tested open loop). The 5.6 A saturation rating is above the maximum limit, so the inductor does not saturate even if the limit is reached.
- **RMS margin:** 5.1 A against a 3 A load.
- **Conduction loss:** 3 A² x 25 mΩ = 0.225 W at full load, before core loss.
- **Ripple current:** ΔI_L = (VIN - VOUT) x VOUT / (VIN x L x fsw). At VIN = 24 V, L = 6.8 µH and fsw = 1.4 MHz this gives about 0.42 A at 5 V out, 0.63 A at 12 V out (the maximum, at VOUT = VIN / 2) and 0.19 A at 22 V out. The worst case is about 21 % of the 3 A load, so the peak inductor current is about 3.3 A, below the IC's minimum high-side current limit of 3.85 A and well below the 5.6 A saturation rating. Near the top of the output range the switching frequency can fold back, which increases the ripple.
- **Ripple ratio:** the datasheet suggests choosing the inductor for a ripple of 20 % to 40 % of the maximum output current (30 % is called best) and keeping it above about 10 % under nominal conditions. At 6.8 µH the ripple is about 14 % of 3 A at 5 V out and peaks at 21 % at 12 V out, so it sits at the low end of the suggested range, which keeps the ripple current in the capacitors small. At 22 V out it falls to about 6 %, which is an extreme operating point rather than a nominal one.

**Output capacitors:** two Nichicon UPV1V470MGD1TD (PV series, 47 µF, 35 V aluminum electrolytic) in parallel, 94 µF in total, with a 10 µF, 50 V X7R ceramic capacitor added in parallel on the output rail. Distributor listings give each electrolytic a ripple-current rating of 270 mA and a maximum impedance of 0.58 Ω (100 kHz, 20 °C). The 35 V rating is above the 22 V maximum output. 

- **Ripple-current check:** the capacitor RMS current is about the inductor ripple divided by 2√3, where
  ```
  ΔI_L = (VIN - VOUT) x VOUT / (VIN x L x fsw)
  I_C,rms ≈ ΔI_L / (2√3)
  ```
  With L = 6.8 µH the worst case is ΔI_L = 0.63 A (at 12 V out), so the total capacitor RMS ripple current is about 0.18 A. Two capacitors in parallel share it, about 0.09 A each, roughly three times below the 270 mA rating. At 5 V out the total is about 0.12 A, and at 22 V out about 0.06 A. With the ceramic capacitor in parallel, which has the lowest impedance at 1.4 MHz, it takes most of this current, so the electrolytics carry less than these figures.
- **Output ripple voltage:** it is dominated by the capacitors' ESR, not their capacitance: ΔV ≈ ΔI_L x ESR_parallel (the capacitive part is below 1 mV for 94 µF at 1.4 MHz). With the listed maximum impedance of 0.58 Ω per capacitor, the two in parallel give about 0.29 Ω, so ΔV is about 0.12 V peak to peak at 5 V out, 0.18 V at 12 V out and 0.06 V at 22 V out. These are estimates from a maximum value for the electrolytics alone, which would leave a noticeable ripple at 1.4 MHz, so the 10 µF, 50 V X7R ceramic capacitor is added in parallel. Class 2 ceramics lose capacitance under DC bias (a commonly quoted estimate is about 10 % at 10 % of the rated voltage and about 60 % at 50 %), so it keeps roughly 9 µF at 5 V out, 7 µF at 12 V out and 5 µF at 22 V out. The ceramic has the lowest impedance at 1.4 MHz and takes most of the ripple current, so the ripple is set mainly by its capacitance, ΔI_L / (8 x fsw x C). That gives about 4 mV at 5 V out, 8 mV at 12 V out and 4 mV at 22 V out, plus a few mV from its ESR. This is an estimate that excludes high-frequency spikes from the SW edges, which depend on the layout.
- **Specification each output capacitor must meet** (two in parallel, N = 2). The worst case for ripple is 12 V out, where ΔI_L = 0.63 A.

  | Parameter | Requirement | Reason | UPV1V470MGD1TD |
  
  | Rated voltage | At least 35 V | The maximum output is about 22.7 V in the worst case (trimmer at 0 Ω, assuming 1 % resistors and a 1 % reference). The voltage is kept under about 80 % of the rating. | 35 V, about 65 % |
  
  | Ripple current | At least 0.09 A each, preferably twice that | The total RMS ripple current is ΔI_L / (2√3), about 0.18 A at worst, shared by two capacitors. | 270 mA, about 3 times the share |

  | ESR or impedance | At most N x ΔV_ripple / ΔI_L (table below) | Sets the output ripple voltage. | 0.58 Ω maximum; about 0.18 V peak to peak at worst without the ceramic, about 10 mV with it |

  | Capacitance | Enough for the allowed droop at the largest load step, using the equations in Section 9.2.2.5, after allowing for -20 % tolerance and the loss at low temperature | Sets the load-transient response. | 94 µF nominal, about 75 µF after tolerance |

  | Temperature and life | 105 °C rating, 5000 hours or more at 105 °C | Life roughly doubles for every 10 °C below the rated temperature, so about 80 000 hours at 65 °C. | 105 °C, 5000 hours (listing) |

  | Package | Radial through-hole, lead spacing matching the footprint | | 6.3 x 11 mm; check the lead spacing against the footprint |

  | Allowed peak-to-peak ripple | Maximum ESR of each capacitor (two in parallel) | Maximum ESR (single capacitor) |
  | 200 mV | 0.63 Ω | 0.32 Ω |
  | 100 mV | 0.32 Ω | 0.16 Ω |
  | 50 mV  | 0.16 Ω | 0.08 Ω |
  | 25 mV  | 0.08 Ω | 0.04 Ω |

  The listed 0.58 Ω alone supports a ripple budget of about 0.18 V. The ceramic capacitor lowers the ripple well below that. ESR also rises at low temperature: a similar low-ESR 47 µF, 35 V part is listed at twice its room-temperature impedance at -10 °C, which matters much less with the ceramic in parallel. 

## 9. PCB design

### 9.1 Stackup: 4 layers, 2 oz outer copper

| Layer | Use |

| F.Cu (2 oz) | Components, power and switching routing |
| In1.Cu      | thermal relief GND plane, directly under the top layer |
| In2.Cu      | Not a ground layer. It is the fourth layer of the stackup and carries one short trace from the via at the VCC pin to the PG pull-up resistor. The stitching and thermal vias pass through it without connecting to it. |
| B.Cu (2 oz) | GND plane |

- **Why 4 layers:** In1 is a solid ground plane directly beneath F.Cu (the neighboring layer, not In2). Every switching current on the top layer returns through the plane right underneath it, which keeps the loop area small and cancels the fields. This reduces radiated EMI and shields the layers below. With only two layers, ground would have to share a layer with the power routing, which means slots, long return paths and larger loops. The ground copper on In1.Cu and B.Cu also carries heat away from the thermal via array.
- **Why 2 oz outer copper:** the datasheet recommends two-ounce outer layers (one ounce at minimum). Thicker copper lowers the resistance and inductance of the VIN, VOUT and GND paths and spreads heat from the IC pad more effectively. It also carries more current for a given width: with the IPC-2221 external-layer estimate (10 °C rise), a 2 mm trace carries about 6.5 A on 2 oz but only about 4 A on 1 oz, which would be below the 5 A fuse.
- **Fully poured ground:** In1.Cu and B.Cu are completely covered by GND zones.
- **Ceramic capacitors:** every SMD ceramic capacitor on F.Cu has vias connecting its GND pad to the ground planes, so the return path of each capacitor goes straight down to In1. Through-hole capacitors need no extra via, since their pins connect to every ground layer by themselves.

### 9.2 Trace widths

| Net | Width | Reason |

| Main power line | 2 mm | About 6.5 A at a 10 °C rise on 2 oz (IPC-2221 estimate). This is above the 5 A fuse and the 3.1 A worst-case input current. Wide and direct paths also keep the voltage drop and inductance low. |

| All GND traces  | 0.5 mm | Short stubs from pads to stitching vias, about 2.4 A each by the same estimate. The return current mostly flows in the planes, not in these stubs. |

| SW | 2 mm | Carries the full inductor current. Kept short so the total copper area of the node stays small. |

| VOUT | 2 mm | Carries the full load current. |

| BOOT | 1 mm | Short, wide connection for the bootstrap loop. |

| VCC | 0.7 mm | Short, wide connection to the VCC capacitor, which supplies gate-drive current peaks. |

| FB | 0.5 mm | Carries almost no current. Kept short, and the low divider impedance (about 1 kΩ to 7.4 kΩ) reduces its sensitivity to coupled noise. |

### 9.3 Thermal via array under the IC

The exposed pad of the IC (pad 9) is the main heat path and the ground connection. It is soldered to the board and tied into the ground planes by an array of 12 vias.

- **Geometry:** 3 columns x 4 rows, 0.7 mm pitch, 0.6 mm via pad, 0.2 mm drill. The array is centered on the center of the exposed pad.
- **How it was placed:** one GND via was placed at the pad center in the PCB editor and copied with the array tool (3 x 4, 0.7 mm spacing, centered on the source via). All 12 vias are through vias on the GND net, tented, and connect to the ground planes with solid (no thermal relief) connections.
- **Why this size:** TI application note AN-2020 suggested a 4 x 4 array, but it assumed a larger exposed pad (3.1 x 3.2 mm). This device's package pad is smaller (2.0 to 2.6 mm by 2.5 to 3.1 mm), so the array was sized to stay inside the minimum pad, 2.0 x 2.5 mm, with every via under real package copper. The array spans 1.4 x 2.1 mm.
- **Why 0.7 mm pitch and 0.2 mm drill:** the gap between holes is 0.7 - 0.2 = 0.5 mm, which meets the fabricator's hole-to-hole rules. The ring is (0.6 - 0.2) / 2 = 0.2 mm, which meets the minimum annular ring. The small drill also reduces solder wicking out of the pad.
- **Why solid connections:** vias are never soldered, so thermal reliefs would only add thermal resistance.
- **Thermal resistance estimate:** the application note gives 261 °C/W for one standard 12 mil (0.3 mm) via and 128 °C/W for one 8 mil via plated closed. A 0.2 mm open via has less copper in its barrel than a 0.3 mm via, so I scale the 12 mil figure by roughly 12/8.

| Case | Per via | 12 vias in parallel |

| 12 mil open via (reference, not this design) | 261 °C/W       | about 22 °C/W |
| 8 mil (0.2 mm) open via, scaled estimate     | about 390 °C/W | about 33 °C/W |
| 8 mil via plated closed                      | 128 °C/W                       | about 11 °C/W |

  These are estimates for the via array alone. They add to the junction-to-case resistance (about 4.3 °C/W for the exposed pad, from the datasheet) and the spreading and convection resistance of the board.

### 9.4 Stitching vias

120 stitching vias on the GND net are placed across the board, in addition to the 12 thermal vias under the IC (116 GND through vias in total). They tie the ground copper on F.Cu, In1.Cu and B.Cu together, and pass through In2.Cu, which is not a ground layer.

- **Low-impedance ground:** a single connected ground at every location. Without them, the planes would be joined at only a few points and the return currents would take long detours.
- **Return paths:** a via next to each SMD capacitor GND pad and next to the PGND pin gives the current the shortest way down to In1.
- **Heat:** the vias carry heat from the IC area into the ground layers (In1.Cu and B.Cu) so the board's copper takes part in spreading it.
- **EMI:** vias spaced a few millimeters apart keep the planes at the same potential and stop slots or edges from acting as radiators.
- **Placement:** a planned grid of about 4 mm pitch later manually edited  to achieve clean DRC results plus extra vias beside the capacitor GND pads and the PGND pin. Vias were removed from the SW and feedback areas, from pads and from places that violated the fabricator's spacing rules.

## 10. EMI-driven layout

### 10.1 Aggressors and victims

| Net | Role | Why |

| SW node (pin 8, inductor pad, Cboot) | Aggressor | Swings between VIN and GND with fast edges at 1.4 MHz. |

| BOOT node (pin 7, Cboot) | Aggressor | Rides on top of SW with the same fast edges. |

| Inductor | Aggressor | Its changing magnetic field couples into nearby loops. |

| VIN hot loop (input capacitors, pins 1 and 2) | Aggressor | Carries the fastest current edges. |

| FB node (pin 5, divider junction) | Victim | High impedance: a tiny injected current produces a large voltage error. |

| Rb1 and trimmer leg | Victim | Part of the divider. Noise injected here shifts FB equally. |

| VOUT sense line to Rt1 | Victim (less sensitive) | Low impedance, but a long run beside SW picks up noise and carries it into the divider. |

### 10.2 What goes wrong when FB and SW are close

1. **Capacitive coupling (the dominant mechanism).** Any two conductors form a capacitor, and a changing voltage across it drives a current: i = C x dV/dt. For example, SW moving 24 V in about 5 ns is 4.8 V/ns. With only 0.1 pF of stray capacitance to the FB node, that injects about 0.5 mA at each edge. Into a divider impedance of 1 kΩ to 7 kΩ, this is a spike of up to a few volts, compared with a 1 V reference. The numbers are an order-of-magnitude illustration, not a measurement, and the pin's internal filtering and parasitic capacitance reduce the real value. But they show why even tiny stray capacitance matters at this node.
2. **What the regulator does with it.** FB sees a spike at every switching edge. The control loop mistakes it for a real change in the output voltage, so the switching shows pulse-width jitter, the output ripple has bursts of noise synchronized to the SW edges, the average output voltage can shift as the noise is rectified, and in the worst case the converter becomes erratic or unstable. Light-load behavior can also become audible.
3. **Magnetic coupling.** The inductor and the SW loop produce a changing magnetic field. A voltage is induced in any loop it passes through (V = M x dI/dt). The FB trace and its return path form such a loop, so the loop area has to be small: the divider sits right at pin 5 and its GND via is next to it.
4. **Shared ground impedance.** If the divider's ground return shares a path with the PGND switching current, the voltage drop along the shared path adds directly to the FB voltage. The divider returns to the plane through its own via, away from the PGND and input-capacitor return.
5. **Parallel traces.** Coupling grows with the length over which two traces run parallel and shrinks with spacing. No two traces run parallel and close to each other, and any crossing of a noisy and a sensitive trace is done at 90°.
6. **Sensing at the wrong point.** Taking the VOUT sense from the inductor pad would import the inductor's ripple. It is taken from the output capacitor, which is cleaner.

### 10.3 Measures taken

- SW is at the top right of the IC and FB at the bottom right of the IC, with BOOT and VCC pins between them. The inductor goes on the SW side and the divider goes beyond pin 5, on the far side from the inductor.
- The SW copper is short, wide and as small as possible. It is on the top layer only, with no vias on SW or BOOT and no GND copper or vias beside it.
- The FB trace is short (0.5 mm wide), runs over the solid In1 plane, has no vias, and stays away from SW, BOOT and the inductor.
- The VOUT sense line is taken from the output capacitor and routed away from the inductor.
- In1 is a solid ground plane under the IC, the inductor and the divider. It acts as a shield between the top layer and the layers below.
- The divider's impedance is low (1 kΩ to 7.4 kΩ), which lowers its sensitivity to injected current.

### 10.4 Datasheet layout guidelines and how they were applied

The datasheet's layout guidance is summarized below (paraphrased). Items 1 and 3 refer to the VQFN package and do not apply to the HSOIC package used here.

| # | Guideline (summary) | Applied |

| 1 | Input capacitors as close as possible to VIN and GND; with the VQFN package, two VIN/PGND pairs and a VIN plane on a lower layer. | Capacitors placed at the VIN and PGND pins with the 220 nF closest. The VQFN-specific part does not apply to the HSOIC. |

| 2 | VCC capacitor close to the VCC pin, short wide traces to VCC and GND. | Done, with a GND via next to its pad. |

| 3 | Short wide traces for the bootstrap capacitor between BOOT and SW; on the VQFN, route SW under the device to the NC pin. | Cboot sits right at pins 7 and 8. The VQFN-specific part does not apply to the HSOIC. |

| 4 | Feedback divider close to the FB pin with short FB and GND connections; the VOUT connection can be longer but must be away from noise sources. | Divider at pin 5 on the side away from SW; VOUT leg taken from the output capacitor. |

| 5 | At least one ground plane in a middle layer as a noise shield and heat path. | In1.Cu is a solid ground plane. |

| 6 | Solder the thermal pad to the ground plane. | The exposed pad is tied to the ground planes with the 12-via array. |

| 7 | Wide VIN, VOUT and GND paths. | 2 mm power line and wide pours; GND stubs 0.5 mm. |

| 8 | Enough board area and copper for heat sinking; two-ounce top and bottom layers; thermal via array under the pad. | 2 oz outer copper, 12-via array, ground planes on In1.Cu and B.Cu. See the area note in section 11. |

| 9 | Keep the SW copper short, wide and minimal in area to reduce radiated EMI. | Done: short top-layer connection, no vias, no ground copper beside it. |

## 11. Thermal design

- **Loss budget:** the total converter loss was first estimated at up to 2.5 W in the worst case. The inductor's DCR contributes about 0.225 W at 3 A, and the IC's MOSFETs (about 95 mΩ and 66 mΩ typical) account for most of the rest, together with switching loss at 1.4 MHz.
- **Method for the loss at each operating point** (the datasheet's approach: the efficiency is estimated from its curves):
  1. Read the efficiency η at the operating point from the efficiency curves in the Typical Characteristics section, interpolating between curves where needed.
  2. Converter loss: P_LOSS = VOUT x IOUT x (1/η - 1).
  3. IC dissipation: P_D = P_LOSS - IOUT² x R_L, where R_L is the DC resistance of the inductor on the evaluation module that produced the curve, not of the inductor on this board.
  4. Junction temperature: T_J = T_A + R_θJA x P_D, using the effective R_θJA for the board (the datasheet's R_θJA versus copper-area figure), not the 42.9 °C/W value in the thermal-information table. T_J must stay below 125 °C.

  
- **Ground layers and R_θJA:** In2.Cu is not a ground layer, so the inner-layer heat path is In1.Cu only. The datasheet's R_θJA versus copper-area figure assumes 1 oz inner layers, so the real R_θJA of this board may be somewhat worse than the typical curve.
- **Board area:** a rule of thumb from AN-2020 asks for at least 15.29 cm² per watt. For 2.5 W that is about 38 cm², while the board is about 19.15 cm² (which the same rule would support for about 1.25 W). The reasons for accepting this are:
  - the 2.5 W figure is a total converter loss, and some of it (the inductor) is not dissipated in the IC,
  - In1.Cu and B.Cu are solid ground copper, joined by the thermal and stitching vias, and the outer layers are 2 oz,
  - the load current can be derated at high ambient temperature if the measured temperatures require it.
- **Status:** these are estimates. They will be replaced by measured values once the board has been tested.

## 12. References

- Texas Instruments, *LMR33630 SIMPLE SWITCHER 3.8-V to 36-V, 3-A Synchronous Step-down Voltage Converter*, SNVSAN3F (Rev. F, November 2020).
- Texas Instruments, AN-2162, *Simple Success With Conducted EMI From DC-DC Converters*.
- Texas Instruments, AN-2020, *Thermal Design By Insight, Not Hindsight* (Rev. C), SNVA419C, https://www.ti.com/lit/an/snva419c/snva419c.pdf (board-area rule of thumb and the thermal-via resistance figures).
- Texas Instruments, SPRA953D, *Semiconductor and IC Package Thermal Metrics* (Rev. D), https://www.ti.com/lit/an/spra953d/spra953d.pdf (definitions of the junction-to-ambient, junction-to-case and related thermal metrics).
- IPC-2221, generic standard on printed board design (current-capacity estimates).
- IRF4905S datasheet (copy hosted by the supplier): https://robu-prod-media.s3.ap-south-1.amazonaws.com/uploads/2025/05/C2620.pdf
- Littelfuse 0452005.MRL fuse datasheet (copy hosted by the supplier): https://robu-prod-media.s3.ap-south-1.amazonaws.com/products/attachments/C7UR0F25SqjiZ6oj4Ov7Sudz9g0g5J4TdpwQoCA6.pdf