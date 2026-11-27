# PFD-1 results (virgin oil, alkali-catalysed) — Aspen Plus V14, NRTL/UNIFAC

## Basis
Feeds (25 °C, 1 bar, kg/h): OIL (triolein) 1050, MEOH 228 (6:1 molar), NAOH 10.5 (1 wt%), WASHWAT 11, ACID (H3PO4) 8.6
R-101 RStoic 60 °C, 4 bar, 95 % conversion of triolein
T-201 RadFrac 5 stg, RR 2, D = 112 kg/h, 0.2 bar | T-301 Sep (wash, 50 °C, 1.1 bar) | T-401 RadFrac 4 stg, RR 2, B = 70 kg/h, 0.1 bar
R-201 RStoic neutralisation 3NaOH + H3PO4 -> Na3PO4 + 3H2O | X-1 Sep (salt removal) | T-501 RadFrac 4 stg, RR 2, B = 104 kg/h, 0.4 bar

## Key product streams
| Stream | kg/h | Purity | T (°C) |
|---|---|---|---|
| GLYCEROL | 104.0 | 99.76 wt% glycerol | 243 |
| BIODSL | 984.5 | ~100 wt% FAME | 256 |
| MEOH-REC | 112.0 | ~100 wt% methanol | 28 |
| OILREC | 70.0 | 75 % oil / 25 % FAME | 280 |
| SALT | 14.4 | 99.8 % Na3PO4 | 50 |
| WASTEWAT | 23.2 | 67 % water / 33 % MeOH | 58 |
Mass balance: in 1308.1 kg/h = out 1308.1 kg/h. Glycerol formed 103.7 kg/h, fully recovered.

## Energy (kW; 1 cal/s = 0.004184 kW)
| Block | Duty |
|---|---|
| R-101 | -9.25 |
| T-301 | -18.60 |
| R-201 | -4.23 |
| X-1 | +0.02 |
| T-201 cond / reb | -109.10 / +117.81 (reb 79.9 °C) |
| T-401 cond / reb | -201.78 / +349.14 (reb 280 °C) |
| T-501 cond / reb | -38.76 / +52.33 (reb 243 °C) |
Total hot utility ≈ 519.3 kW; total cold utility ≈ 381.8 kW.
