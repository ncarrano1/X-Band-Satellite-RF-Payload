# X-Band Satellite RF Payload

The RF side of a geostationary communications satellite: it receives at 7.9–8.4 GHz and transmits at 7.25–7.75 GHz through one 0.9 m dish.
This is a simulation and design study. It has not been built.

![Antenna, feed, filters and electronics](antenna.jpg)

The dish curve, horn, polarizer, filter lengths and both circuit boards come from their design files. The panel, legs, cables, waveguide arms and plain boxes are generic.

**Full report: [X-Band_Satellite_RF_Payload_Report.pdf](X-Band_Satellite_RF_Payload_Report.pdf)** (36 pages)

![Block diagram](payload.png)

| Part | Simulated result | Tools |
|---|---|---|
| Antenna | 35.2–35.7 dBi transmit, 35.9–36.7 dBi receive | HFSS feed, physical optics in Python |
| Polarizer and horn | 25 dB between transmit and receive, axial ratio 0.6 dB | HFSS |
| Receive filter | 0.17 dB loss mid-band, 49 dB blocking at 7.75 GHz | HFSS |
| Low-noise amplifier | 38.7 dB gain, 0.55 dB noise figure | Circuit model in Python |
| Power amplifier | 10 W average with 16APSK, 23–24 dB gain, 27–32% efficiency | Keysight ADS, Momentum, Icepak, KiCad |
| Control board | Turn-on order and fault shutdown | LTspice, KiCad |
| Output filter | 0.16 dB loss mid-band, 35 dB blocking at 7.9 GHz | HFSS |

A 36 Msym/s 16APSK signal sent through the simulated chain, from ground to satellite to ground, arrives at about 15 dB. It needs 10.2 dB.

![Amplifier board](board.png)

The LNA has no ADS check or board layout yet, and the preamp and digital processor are not designed. The report lists everything that is not proven.
