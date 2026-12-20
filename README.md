# Flappy Santa Christmas Tree Ornament

![3D Render](images/pcb3d.png)

## What it is
A custom LED chaser PCB ornament shaped like a Christmas tree, built for Day 6 of the Hack Club Advent Calendar. It lights up 10 LEDs in sequence without using any microcontroller!

## How It Works
The circuit uses two classic integrated circuits:
- **NE555P timer** running in astable mode to generate continuous clock pulses.
- **CD4017 decade counter** that advances through 10 output pins (Q0–Q9) with every clock pulse, driving 10 LEDs in a continuous chase sequence.
- **Potentiometer (RV1)** lets you manually tune the flashing speed.
- The board is fully autonomous and powered by 5V DC via a 2-pin header.

## What I Added
- **Christmas Tree Shape** – custom board outline on `Edge.Cuts` with an integrated top mounting hole for hanging on a tree or keychain.
- **Thematic LED Placement** – positioned all 10 red LEDs across the branches like real festive lights.
- **Easter Egg QR Code** – placed a scannable QR code on the trunk (`B.Silkscreen`) linking straight to my Day 2 game: [Flappy Santa on itch.io](https://maslohaslo.itch.io/flappy-santa).

## Bill of Materials (BOM) & Cost

| Designator | Component | Description / Footprint | Qty | Unit Price (USD) | Total (USD) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| U1 | NE555P | Precision Timer IC (DIP-8) | 1 | $0.25 | $0.25 |
| U2 | CD4017BE | Decade Counter / Divider IC (DIP-16) | 1 | $0.35 | $0.35 |
| D1–D10 | 5mm Red LEDs | 2V Forward Voltage (LED_D5.0mm) | 10 | $0.05 | $0.50 |
| RV1 | 50k Potentiometer | Trimmer / Variable Resistor | 1 | $0.40 | $0.40 |
| R1 | 1kΩ Resistor | 1/4W Through-Hole Resistor | 1 | $0.02 | $0.02 |
| R2 | 470Ω Resistor | 1/4W Current Limiting Resistor | 1 | $0.02 | $0.02 |
| C1 | 0.01µF (10nF) Capacitor | Ceramic Disc Capacitor | 1 | $0.03 | $0.03 |
| C2 | 1µF Capacitor | Electrolytic Radial Capacitor | 1 | $0.05 | $0.05 |
| J1 | 1x02 Pin Header | 2.54mm Pitch Power Socket | 1 | $0.08 | $0.08 |
| - | Custom PCB | JLCPCB (5 pcs, blue soldermask) | 1 | ~$0.40 / board | $2.00 (min 5) |

**Total estimated component cost per unit:** ~$1.70  
*(Manufacturing quote from JLCPCB: $2.00 for 5 PCBs + shipping)*

## Screenshots

### Schematic
![Schematic](images/schematic.png)

### PCB 2D Layout
![PCB Layout](images/pcb_layout.png)


## Built With
- KiCad 10
- Lapse (for recording the design process)
