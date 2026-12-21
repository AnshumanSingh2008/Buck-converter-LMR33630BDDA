# Adjustable 3A Buck Converter

A custom-designed, adjustable DC-DC buck converter built around the **Texas Instruments LMR33630BDDA** synchronous buck regulator.

The project focuses on power electronics, PCB design, input protection, thermal management and EMI-conscious layout practices.

**Project status:** PCB design completed. Hardware assembly and testing pending.

<img width="1342" height="790" alt="Screenshot 2026-11-27 183131" src="https://github.com/user-attachments/assets/27c60c52-f38b-41bc-9d2a-a62123bca4d6" />



## Specifications

| Parameter | Specification |
|---|---|
| Input voltage | 24 V nominal |
| Output voltage | Adjustable, approximately 3–22 V |
| Maximum output current | 3 A |
| Switching frequency | 1.4 MHz |
| Regulator | TI LMR33630BDDA |
| Inductor | 6.8 µH |
| Input protection | Fuse + reverse-polarity MOSFET |
| PCB | 4-layer |
| Copper thickness | 2 oz outer layers |
| PCB dimensions | 56.71 × 36.49 mm |
| PCB area | 20.7 cm² |

## Key Design Features

### 1. Input Protection
- 5 A slow-blow fuse for overcurrent protection.
- P-channel MOSFET-based reverse-polarity protection.
- 12 V Zener diode for MOSFET gate-source voltage protection.

### 2. Power Stage
- LMR33630 synchronous buck regulator.
- 1.4 MHz switching frequency.
- 6.8 µH semi-shielded inductor.
- Inductor saturation current: 5.6 A.
- Adjustable feedback network using a 10 kΩ trimmer.

### 3. Input and Output Filtering

**Input:**
- 220 µF, 100 V aluminium electrolytic capacitor.
- Two 10 µF, 50 V X5R ceramic capacitors.
- 220 nF, 100 V X7R bypass capacitor.

**Output:**
- Two 47 µF, 35 V aluminium electrolytic capacitors.
- One 10 µF, 50 V X7R ceramic capacitor.

### 4. PCB Design

The PCB uses a four-layer stackup:

| Layer | Purpose |
|---|---|
| F.Cu | Components, power routing and switching node |
| In1.Cu | Ground plane |
| In2.Cu | Auxiliary signal routing |
| B.Cu | Ground plane |

Additional layout considerations:
- Short and compact switching node.
- Ground stitching vias across the PCB.
- 12 thermal vias beneath the regulator's exposed pad.
- Dedicated ground return paths for sensitive feedback circuitry.
- Wide power traces for input and output current handling.
- Separation between noisy switching circuitry and the feedback network.

## Design Considerations

The design incorporates several important power-electronics considerations:

- Input capacitor selection based on RMS ripple-current requirements.
- Ceramic capacitor DC-bias derating.
- Inductor saturation and ripple-current calculations.
- Output capacitor ESR and ripple-voltage considerations.
- MOSFET conduction losses.
- Thermal management through copper planes and thermal vias.
- EMI reduction through careful switching-node and feedback routing.

## Software and Tools

- **KiCad:** Schematic capture, PCB layout and DRC.
- **Datasheet analysis:** Component selection and electrical calculations.
- **PCB design:** Four-layer routing, copper zones and thermal-via placement.

## Current Status

The schematic and PCB layout have been completed.

The design has not yet been fabricated or tested. All efficiency, thermal and EMI performance figures are currently estimates based on component specifications and calculations.

### Planned Testing

1. Verify input protection and reverse-polarity operation.
2. Test the adjustable output-voltage range.
3. Measure output ripple under different loads.
4. Test full-load operation at 3 A.
5. Measure regulator and inductor temperatures.
6. Evaluate transient response and thermal performance.

## References

- Texas Instruments – LMR33630 Datasheet.
- Texas Instruments – AN-2020: Thermal Design by Insight, Not Hindsight.
- Texas Instruments – AN-2162: Simple Success With Conducted EMI From DC-DC Converters.
- KiCad PCB Design Documentation.

---

**Note:** This is an engineering design project. Actual performance and reliability will be evaluated after PCB fabrication and hardware testing.
