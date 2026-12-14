# Corvane Utility Network

Copyright (c) 2026 CircuitWorkbench.

Corvane Utility Network is a **fictional regional electric utility** used as a worked example and test bed for EGridFlow. It is a made-up company with no real-world counterpart. All names, ratings and impedances are invented, and no real network data was used.

![Corvane Utility Network area diagram](Corvane-Utility-Network-Area-Diagram.svg)

The diagram shows the ten stations as colour-coded voltage-level circles (230, 115, 25 and 13.8 kV), the lines between them, and the transformers and equipment at each station.

## What kind of utility is it?

Corvane is a vertically integrated utility. It owns the generation, the high-voltage transmission backbone and the substations that step power down toward customers. It serves two regions, **Northern** and **Eastern**, from ten substations, and it is interconnected with two neighbouring grids.

| Station ID | Station | Region | Role |
|---|---|---|---|
| 2035 | Marrow Hill | Northern | 230 kV transmission hub |
| 2077 | Wexford | Northern | 230 kV hub, tie to Redmoor |
| 2126 | Thornfield | Eastern | 230 kV hub, wind farm, tie to Highfen |
| 2090 | Alder Dam | Northern | Hydro generation |
| 2118 | Quarry Bend | Eastern | Gas turbine generation |
| 2058 | Pinecrest | Eastern | Solar generation |
| 2041 | Tollgate | Eastern | Battery storage |
| 2104 | Brindle Park | Eastern | Distribution substation |
| 2143 | Kestrel Point | Northern | Distribution substation |
| 2159 | Larkmoor | Northern | Distribution substation |

## How the network is built

- **Three voltage tiers plus generator level.** A 230 kV backbone links the three hubs in a triangle. A 115 kV sub-transmission network meshes all ten stations. Load is served at 25 kV, with 13.8 kV at some stations. Plant equipment runs at lower voltages such as 0.69 kV.
- **Lines.** There are 19 internal lines (3 at 230 kV and 16 circuits at 115 kV, including one double-circuit pair between Wexford and Alder Dam) and 2 ties to outside grids. Lines are named by their ends, for example "Marrow Hill-Wexford 230kV line".
- **Outside grids.** Redmoor connects to Wexford and Highfen connects to Thornfield, both at 230 kV. They act as the system's connection to the wider grid.
- **Generation mix** (roughly 500 MVA in total):
  - Hydro: 4 x 50 MVA at Alder Dam.
  - Gas turbines: 2 x 80 MVA at Quarry Bend.
  - Solar: 10 x 5 MVA inverters (50 MVA) at Pinecrest.
  - Wind: 8 turbines of 7.5 MVA (a mix of Type 3 and Type 4) at Thornfield.
  - Battery storage: 25 MVA / 100 MWh at Tollgate.
- **Reactive-power support.** Capacitor banks, inductors, SVCs and STATCOMs are placed around the system.

## Why it is designed this way

The network is deliberately varied so that every kind of study has something meaningful to act on:

| Design choice | What it exercises |
|---|---|
| Meshed 230 kV and 115 kV paths, plus a double circuit | Contingency (N-1) analysis |
| Several voltage levels, parallel transformers, three-winding units | Transformer modelling and tap control |
| Hydro, gas, solar, wind and battery together | Load flow with different source types, and short-circuit contributions from synchronous machines and inverters |
| Outside grids at two corners | A slack source and import/export paths |
| Hub stations and small distribution stations side by side | Both large and small diagrams |

It is a test bed, not a planning model. Real utilities rarely pack this much variety into ten stations, and the ratings and impedances are plausible, not engineered.

## How the projects are organised

This repository, `corvane`, holds the whole system. Each station is its own Eclipse project, a folder named for the station (for example `MarrowHill`) with its own `.project` file, and all ten live side by side in this one repository. Opening one station, or all of them, is a choice you make when importing. A change that spans several stations is a single commit.

To use the stations in EGridFlow:

1. Clone this repository, or download it.
2. In Eclipse, choose **File > Import > General > Existing Projects into Workspace**.
3. Select the `corvane` folder as the root directory and tick **Search for nested projects**.
4. Select the stations you want and finish.

Drawings are named `[station ID]-SL[number].sld`:

- **SL1** is the full station one-line diagram. Every station has one.
- **SL2** is a detailed drawing of the generation or storage plant. It exists only at Alder Dam, Quarry Bend, Pinecrest, Tollgate and Thornfield. SL2 expands the plant that SL1 shows as one block. It connects to the rest of the system through a boundary equivalent at its grid connection, and it is not wired to SL1.

Elements use standard prefixes: PCB (breakers), SW (disconnectors), T (transformers), CAP (capacitors), IND (inductors), SVC, SCOM (STATCOMs), BATT (batteries), G (generators), INV (inverters) and LD (loads). Neighbouring stations appear as boundary equivalents (UTIL sources) solved from a shared ten-station base case.

## Contents

- One folder per station: `AlderDam`, `BrindlePark`, `KestrelPoint`, `Larkmoor`, `MarrowHill`, `Pinecrest`, `QuarryBend`, `Thornfield`, `Tollgate` and `Wexford`. Each holds that station's drawings and its own README.
- `Corvane-Utility-Network-Area-Diagram.svg` is the system overview diagram. Voltage levels are colour-coded circles, ac lines connect them, and transformers use the IEC symbol. Hover over an item in a browser for its ratings.
