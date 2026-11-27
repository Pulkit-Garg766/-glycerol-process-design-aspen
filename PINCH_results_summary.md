# Pinch analysis of PFD-2 -> PFD-3 (ΔTmin = 10 °C)

Source: Aspen Plus V14 Energy Analysis (stream data) + Problem Table Algorithm (own calculation, identical targets).

## Stream data
| Stream | Type | Tin (°C) | Tout (°C) | Duty (kW) |
|---|---|---|---|---|
| T-401 condenser | hot | 256.2 | 256.1 | 177.5 |
| T-501 condenser | hot | 77.1 | 58.4 | 46.5 |
| T-201 condenser | hot | 31.6 | 28.4 | 73.2 |
| R-101 cooling | hot | 65.0 | 60.0 | 36.4 |
| R-201 cooling | hot | 50.0 | 49.5 | 4.3 |
| T-401 reboiler | cold | 256.2 | 276.9 | 349.9 |
| T-501 reboiler | cold | 112.8 | 234.1 | 58.7 |
| T-201 reboiler | cold | 31.8 | 73.1 | 113.7 |
| R-100 heating | cold | 25.0 | 65.0 | 30.6 |

## Targets
| | Current (PFD-2) | Target / PFD-3 | Saving |
|---|---|---|---|
| Hot utility | 552.8 kW | 349.9 kW | 202.9 kW (36.7 %) |
| Cold utility | 337.9 kW | 135.0 kW | 202.9 kW (60.0 %) |
Pinch: 251.2 °C shifted (hot 256.2 °C / cold 246.2 °C). Aspen Energy Analysis: total energy savings 9.698E4 cal/s (45.57 %).

## PFD-3 heat-exchanger network (meets both targets with 3 new exchangers)
| HX | Hot side | Cold side | Duty (kW) | Approach temps | Est. area* |
|---|---|---|---|---|---|
| E-1 | T-401 overhead vapour (256 °C) | T-501 reboiler (112.8->234.1 °C) | 58.7 | 143.4 / 22.1 °C, LMTD 64.9 | ~1.1 m² (U 800) |
| E-2 | T-401 overhead vapour (256 °C) | T-201 reboiler (31.8->73.1 °C) | 113.7 | 224.4 / 183.1 °C, LMTD 203 | ~0.7 m² (U 800) |
| E-3 | T-501 overhead (77.1->64.8 °C) | R-100 feed heating (25->65 °C) | 30.6 | 12.1 / 39.8 °C, LMTD 23.3 | ~4.4 m² (U 300) |
Remaining utilities: fired heater for T-401 reboiler 349.9 kW; cooling 135.0 kW (T-401 cond 5.1, T-501 cond 15.9, R-101 36.4, T-201 cond 73.2 (chilled water), R-201 4.3).
*U in W/m²K, assumed: condensing/boiling 800, liquid-liquid 300.

Figures: Fig_composite_curves_PFD2.png, Fig_grand_composite_PFD2.png

## FINAL PFD-3 as implemented in Aspen Energy Analysis (Scenario 1, retrofit)
| HX | Hot side -> Cold side | Duty (cal/s) | Duty (kW) | New area (m²) | Extra capital (USD) |
|---|---|---|---|---|---|
| E-100 | T-501 condenser -> T-201 reboiler | 9,909 | 41.5 | 2.33 | 11,573 |
| E-101 | R-101 cooling -> T-201 reboiler | 7,509 | 31.4 | 5.78 | 13,255 |
| E-102 | T-401 condenser -> T-501 reboiler | 13,780 | 57.7 | 1.64 | 11,189 |
| Total | | | 130.6 | 9.75 | 36,017 |
Hot utility 1.321E5 -> 1.009E5 cal/s (552.8 -> 422.2 kW, -23.6 %); cold utility 8.075E4 -> 4.954E4 cal/s (337.9 -> 207.3 kW, -38.6 %).
Total energy saving 6.241E4 cal/s = 29.3 % (target 45.6 %). Aspen energy cost saving 4,939 USD/yr at its default prices, payback 7.3 yr.
A fourth match (T-401 condenser -> T-201 reboiler / R-100) returned "no solution found" in the Aspen retrofit tool, so the retrofit reaches 29.3 % of the 45.6 % grassroots target.
