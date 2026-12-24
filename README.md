# X-band GaN power amplifier for a GEO satellite downlink

A two-stage solid-state power amplifier for 7.25–7.75 GHz, sized to send 16APSK from geostationary orbit to a 2.4 m ground dish.
This is a simulation and PCB design study. It has not been built.

![The whole system: amplifier, control board, isolator and output filter](system.jpg)

Both boards and the filter are drawn from their design files. The isolator, waveguide adapter and cables are generic shapes.

**Full report: [X-Band_SSPA_Report.pdf](X-Band_SSPA_Report.pdf)** (30 pages)

| Simulated result | Value |
|---|---|
| Average output with 16APSK | 10 W |
| Gain | 23–24 dB |
| Efficiency at 10 W average | 27–32% |
| Signal error (EVM) with predistortion | 2.5% or less |
| Tolerance runs that met every requirement | 97 of 100 |

## What's in the design

![Amplifier board](board.png)

- **Amplifier:** MACOM CGHV1F006S driver and CGHV1F025S final on RO4350B, simulated in Keysight ADS with the copper solved in Momentum
- **Heat:** the whole board in Ansys Icepak, at steady state and during warm-up
- **Control board:** gate supply, turn-on order and fault shutdown, tested in LTspice and laid out in KiCad
- **Output filter:** a nine-cavity waveguide filter in HFSS that blocks the satellite's receive band by 35 dB at 7.9 GHz

The report also covers the link budget, load-pull, matching, predistortion, tolerances, cost, and what is not proven yet.
