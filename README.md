# UHF RFID Tag Antenna for NXP UCODE G2XM/G2XL (SL3ICS1002/1202)

Passive UHF RFID tag antenna designed for the European band (865–868 MHz, centre 866 MHz) and conjugately matched to the NXP UCODE G2XM/G2XL chip. The antenna is a meandered dipole with a T-match network, printed on a single copper layer. Simulated with a method-of-moments pre-design (NEC2) and verified in ANSYS HFSS.

Course project, EP530 UHF RFID (Grenoble INP – Esisar).

## Specifications

| Item | Value |
|---|---|
| Chip | NXP SL3ICS1002/1202 (UCODE G2XM/G2XL) |
| Chip impedance | 22 − j195 Ω @ 915 MHz, series model R = 22 Ω, C = 0.95 pF (22 − j193 Ω @ 866 MHz) |
| Chip sensitivity | −15 dBm (31 µW) |
| Target band | 865–868 MHz (ETSI), 2 W ERP |
| Topology | Meandered dipole + T-match, 1 mm copper tracks |
| Footprint | 87 × 19 mm (board 95 × 27 mm) |
| Chip gap | 1 mm |

## Design parameters

| Parameter | Symbol | Value |
|---|---|---|
| T-match length | a | 16 mm |
| T-match height | b | 6 mm |
| Straight section | x0 | 18 mm |
| Meander height | h | 12 mm |
| Meander pitch | p | 5 mm |
| Meanders per arm | n | 6 |
| Track width | w | 1 mm |

## Simulated performance (MoM pre-design, free space)

| Quantity | Value |
|---|---|
| Antenna impedance @ 866 MHz | 22.3 + j188.6 Ω |
| Power transmission coefficient τ | 0.988 |
| Bandwidth τ > 0.9 | 860–880 MHz |
| Bandwidth τ > 0.5 | 842–922 MHz |
| Gain | 1.73 dBi |
| Radiation efficiency | 94 % |
| Read range (EIRP 3.24 W, Pth 31 µW) | 10.7 m theoretical, ≈ 7.6 m with a 0.5 margin factor |

HFSS full-wave verification shows the same curve shape shifted about 20 MHz upwards (τ ≈ 0.70 at 866 MHz, peak ≈ 0.9 near 885 MHz). The design is retuned with the meander height `h` (≈ −20 MHz per mm); `h = 13 mm` brings the peak back to 866 MHz. See section 8.3 of the report.


1. Open ANSYS Electronics Desktop, create a new HFSS project.
2. `Tools → Run Script…` and select `HFSS/Creer_Antenne_Tag_HFSS.py`. The script creates the geometry, the copper boundary, the lumped port between the two T-match arms, the air box with radiation boundary, the solution setup (866 MHz), the frequency sweeps, the far-field sphere, the output variables and three reports (antenna impedance, CMF, S11 normalised to the chip).
3. `Validate`, then `Analyze All`.
4. Read `Impedance antenne` at 866 MHz (target 22 + j193 Ω) and the peak of `Coefficient de transmission CMF`.
5. If the peak is offset, change `h` in the design properties and re-run, or add a parametric sweep on `h` (12–14 mm, 0.5 mm step) under Optimetrics.

## Fabrication files

Send `Antenne_Tag_G2XL.dxf` (or the two Gerber files) with the board size 95 × 27 mm and units in millimetres. The 1 mm chip gap is the simulation port width; adjust it to the chip package footprint before assembly. The antenna was designed in free space on a thin substrate; a thick FR4 board detunes it downwards.
