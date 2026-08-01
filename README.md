# ☀️ Grid-Connected PV System Design for Kuwait University

[![PVsyst](https://img.shields.io/badge/PVsyst-8.0.21-F6B800?style=flat-square)](https://www.pvsyst.com/)
![System](https://img.shields.io/badge/system-grid--connected-1565C0?style=flat-square)
![DC capacity](https://img.shields.io/badge/DC%20capacity-92.4%20kWp-2E7D32?style=flat-square)
![Performance ratio](https://img.shields.io/badge/PR-83.35%25-00897B?style=flat-square)
![Annual energy](https://img.shields.io/badge/annual%20energy-163.67%20MWh-6A1B9A?style=flat-square)

An academic design and simulation of a **92.4 kWp grid-connected photovoltaic system** for Substation 54 at Kuwait University's College of Engineering and Petroleum. The project combines PVsyst system sizing and annual-yield simulation with MATLAB-based analysis of the exported monthly results.

The final design uses **168 LONGi 550 W modules**, arranged as **12 parallel strings of 14 modules**, and **two 50 kW SMA three-phase inverters**. PVsyst predicts **163.67 MWh/year**, a **specific yield of 1,771 kWh/kWp/year**, and an annual **Performance Ratio of 83.35%**.

![Monthly energy injected into the grid](docs/figures/monthly-energy-injected-to-grid.png)

> [!IMPORTANT]
> This repository documents an academic simulation, not a construction-ready electrical design. Protection coordination, cable sizing, earthing, structural verification, permits, detailed shading, and field validation would be required before implementation.

## 📑 Contents

- [Project Objective](#-project-objective)
- [Design at a Glance](#-design-at-a-glance)
- [System Architecture](#-system-architecture)
- [Site and Meteorological Inputs](#-site-and-meteorological-inputs)
- [PV Array and Inverter Selection](#-pv-array-and-inverter-selection)
- [Design Methodology](#-design-methodology)
- [Simulation Results](#-simulation-results)
- [Loss Analysis](#-loss-analysis)
- [Software and Source Files](#-software-and-source-files)
- [Reproducing the Study](#-reproducing-the-study)
- [Parameters That Can Be Modified](#-parameters-that-can-be-modified)
- [Scope and Limitations](#-scope-and-limitations)
- [Repository Structure](#-repository-structure)
- [Future Work](#-future-work)
- [Academic Context](#-academic-context)

## 🎯 Project Objective

The project investigates how the available **21 m × 21 m (441 m²)** area at Substation 54 can be used for a fixed-tilt, grid-connected solar PV installation. Its objectives were to:

- size the PV array within the available area;
- select an orientation and tilt suited to Kuwait;
- verify module-string voltage against the inverter operating limits;
- select inverter capacity and evaluate the DC-to-AC power ratio;
- simulate annual energy production and system losses in PVsyst;
- export monthly results for analysis and visualization in MATLAB; and
- perform a preliminary economic assessment in the accompanying report.

## 📌 Design at a Glance

| Parameter | Final design |
|---|---:|
| Site | Substation 54, Kuwait University |
| System type | Grid-connected, fixed plane |
| Available installation area | 441 m² |
| Module area used | 429 m² |
| PV modules | 168 × LONGi LR5-72HPH-550M |
| Module nominal power | 550 Wp |
| Total DC capacity | 92.4 kWp |
| String configuration | 12 strings × 14 modules in series |
| Inverters | 2 × SMA Sunny Tripower CORE1 STP 50-40 |
| Total inverter capacity | 100 kWac |
| DC/AC ratio | 0.92 |
| Orientation | 29° tilt, south-facing, azimuth 0° |
| Simulated annual grid energy | 163.67 MWh/year |
| Specific production | 1,771 kWh/kWp/year |
| Performance Ratio | 83.35% |

## ⚡ System Architecture

```mermaid
flowchart LR
    A["Solar resource<br/>Meteonorm 8.2 synthetic data"] --> B["PV array<br/>168 × 550 Wp modules"]
    B --> C["12 parallel strings<br/>14 modules per string"]
    C --> D["2 × 50 kWac SMA inverters<br/>100 kWac total"]
    D --> E["University grid connection<br/>163.67 MWh/year simulated"]
```

The project is a power-system simulation rather than an embedded system, so GPIO pins and electronic breadboard connections are not applicable. The relevant electrical mapping is the module-to-string-to-inverter configuration shown above and in the supplied PVsyst single-line diagram.

<p align="center">
  <img src="docs/figures/pvsyst-single-line-diagram.png" alt="PVsyst single-line diagram" width="620">
</p>

## 🌍 Site and Meteorological Inputs

| Input | Value |
|---|---:|
| Location | Jalib ash Shuyukh, Kuwait |
| Latitude | 29.26° N |
| Longitude | 47.89° E |
| Altitude | 37 m |
| Time zone | UTC+3 |
| Weather source | Meteonorm 8.2 synthetic hourly data, 1998-2000 |
| Satellite coverage reported by PVsyst | 100% |
| Annual global horizontal irradiation | 1,941.4 kWh/m² |
| Annual incident irradiation at 29° tilt | 2,125.1 kWh/m² |
| Albedo | 0.20 |

Tilting the collector plane at 29° increases simulated annual incident irradiation by **9.5%** relative to the horizontal value used in the study.

## 🔋 PV Array and Inverter Selection

### PV array

| Specification | Value |
|---|---:|
| Module | LONGi LR5-72HPH-550M |
| Technology | Monocrystalline silicon |
| Nominal power | 550 Wp |
| Module efficiency | 21.56% |
| Total module count | 168 |
| Total nominal capacity | 92.4 kWp |
| Modules per string | 14 |
| Parallel strings | 12 |

### Inverter stage

| Specification | Value |
|---|---:|
| Inverter | SMA Sunny Tripower CORE1 STP 50-40 |
| Quantity | 2 |
| Nominal AC power | 50 kWac per unit |
| Total AC power | 100 kWac |
| MPPT operating range | 188-800 V |
| Maximum DC voltage | 1,000 V |
| MPPT inputs | 6 per inverter |
| Maximum efficiency | 98.10% |
| Output | 400 V, three-phase, 50 Hz |

### String-voltage checks

| Check | Calculated value | Inverter constraint | Result |
|---|---:|---:|---|
| String Vmpp at 60°C | 14 × 36.7 V = **513.8 V** | 188-800 V MPPT range | Within range |
| String Voc at -10°C | 14 × 54.3 V = **760.2 V** | 1,000 V maximum | Within limit |

Two inverters were selected to support the 92.4 kWp array without simulated overload clipping. The resulting DC/AC ratio is 0.92, and PVsyst reports 0.0% inverter loss from nominal-power overload for this variant.

## 🧭 Design Methodology

1. **Define the site** using the Kuwait location, roof-area constraint, and Meteonorm weather file.
2. **Optimize orientation** using a fixed south-facing plane and a 29° tilt.
3. **Select components** from the PVsyst database: the LONGi 550 W module and SMA 50 kW inverter.
4. **Size the array** to 168 modules within the available area.
5. **Configure strings** as 12 strings of 14 modules and verify voltage compatibility.
6. **Select inverter quantity** to obtain 100 kWac total capacity and avoid modeled clipping.
7. **Run the annual simulation** and review energy, PR, normalized production, and the loss diagram.
8. **Export monthly data** to CSV and use MATLAB to visualize energy, irradiation, temperature, PR, and detailed losses.

## 📈 Simulation Results

| Metric | Result |
|---|---:|
| Energy injected into the grid | **163.67 MWh/year** |
| Effective array energy | 168.34 MWh/year |
| Specific production | **1,771 kWh/kWp/year** |
| Annual Performance Ratio | **83.35%** |
| Peak monthly grid energy | 15.01 MWh in July |
| Lowest monthly grid energy | 11.74 MWh in December |

### Monthly performance

| Month | Incident irradiation (kWh/m²) | Ambient temperature (°C) | Grid energy (MWh) | PR |
|---|---:|---:|---:|---:|
| January | 158.2 | 12.68 | 13.13 | 0.898 |
| February | 152.4 | 15.35 | 12.43 | 0.882 |
| March | 170.2 | 20.98 | 13.52 | 0.860 |
| April | 186.4 | 26.50 | 14.43 | 0.838 |
| May | 196.2 | 33.68 | 14.73 | 0.812 |
| June | 200.8 | 37.75 | 14.71 | 0.793 |
| July | 206.8 | 39.82 | 15.01 | 0.786 |
| August | 204.4 | 39.20 | 14.87 | 0.788 |
| September | 190.4 | 34.91 | 14.14 | 0.804 |
| October | 170.0 | 29.30 | 13.08 | 0.832 |
| November | 147.4 | 19.92 | 11.89 | 0.873 |
| December | 142.0 | 14.49 | 11.74 | 0.895 |

<p align="center">
  <img src="docs/figures/performance-ratio-vs-temperature.png" alt="Performance ratio versus ambient temperature" width="48%">
  <img src="docs/figures/monthly-performance-ratio.png" alt="Monthly performance ratio" width="48%">
</p>

The monthly data show the central thermal trade-off in Kuwait: energy remains high during the high-irradiation summer, while PR falls as ambient temperature rises. The simulated PR decreases from 0.898 in January to 0.786 in July.

<p align="center">
  <img src="docs/figures/irradiation-vs-energy-output.png" alt="Monthly irradiation versus grid energy" width="700">
</p>

## 📉 Loss Analysis

| Loss mechanism | PVsyst result |
|---|---:|
| Incident irradiation gain from collector-plane tilt | +9.5% |
| Incidence-angle modifier loss | -1.5% |
| Irradiance-level effect | +0.4% |
| Temperature loss | **-10.9%** |
| Module quality effect | +0.2% |
| Array mismatch loss | -2.0% |
| Ohmic wiring loss | -1.1% |
| Inverter operating-efficiency loss | -2.8% |
| Inverter overload loss | 0.0% |

The dominant modeled loss is the **10.9% PV temperature loss**, consistent with the lower summer PR values in the exported data.

<p align="center">
  <img src="docs/figures/pvsyst-loss-diagram.png" alt="PVsyst energy loss diagram" width="620">
</p>

## 🧰 Software and Source Files

| Tool or data source | Role in the project |
|---|---|
| PVsyst 8.0.21 | System definition, component selection, string sizing, annual simulation, loss analysis, and report generation |
| Meteonorm 8.2 | Synthetic meteorological dataset used by the PVsyst project |
| MATLAB | Analysis and visualization of PVsyst CSV exports |
| CSV exports | Monthly main results, weather variables, and detailed system losses |
| PDF/DOCX reports | Final academic report and original PVsyst simulation report |

The supplied PVsyst report was generated in **Evaluation mode** and therefore contains PVsyst trial watermarks. MATLAB version information was not recorded in the project files, so this repository does not claim a specific MATLAB release.

## ▶️ Reproducing the Study

### PVsyst simulation

1. Install PVsyst 8.0.21 or a compatible version.
2. Download or clone this repository.
3. In PVsyst, open **File → Import components**.
4. Select `pvsyst/PVsyst_Project2_Import_Archive.zip` as the import source.
5. Import the `Project2` project, the `VC0` simulation variant, and the referenced meteorological file.
6. Open `Project2`, select `Variant1`, and verify the 92.4 kWp array, two-inverter configuration, 29° tilt, and 0° azimuth.
7. Run the simulation and compare the output with `docs/reports/PVsyst_Variant1_Simulation_Report.pdf` and the CSV files.

The uncompressed `.PRJ`, `.VC0`, and `.MET` files are also available under `pvsyst/workspace-files/` for inspection. See the [official PVsyst import guide](https://www.pvsyst.com/help/getting-started/file-organisation/user-data/projects-and-pv-components/import-projects-and-components.html) for workspace-specific import details.

### MATLAB plots

1. Open MATLAB.
2. Set the MATLAB **Current Folder** to `analysis/matlab/`.
3. Open `EE440_PV_System_Plots.mlx`.
4. Run the Live Script.

The original CSV filenames are intentionally preserved because the Live Script references them directly. The script reads the monthly grid energy, PR, ambient temperature, and collector-plane irradiation to generate the four supplied plots.

## 🎛️ Parameters That Can Be Modified

The following study inputs can be changed in PVsyst to investigate alternative designs:

| Parameter | Baseline value | Design impact |
|---|---:|---|
| Tilt / azimuth | 29° / 0° | Changes incident irradiation and seasonal production |
| Modules per string | 14 | Changes string operating and open-circuit voltage |
| Number of strings | 12 | Changes array current and total DC capacity |
| Number of inverters | 2 | Changes AC capacity, loading ratio, and clipping behavior |
| Albedo | 0.20 | Affects reflected irradiance |
| Thermal loss coefficient `Uc` | 20 W/m²K | Affects modeled module temperature and thermal losses |
| Wind-dependent coefficient `Uv` | 0 W/m²K per m/s | Affects the thermal model if enabled |
| DC wiring loss | 1.5% at STC | Changes array ohmic losses |
| Module mismatch loss | 2.0% at MPP | Changes array mismatch losses |
| IAM profile | User-defined | Changes incidence-angle losses |
| Near-shading model | None | Adding a 3D scene would introduce geometry-dependent shading losses |

Any change to string length, module type, or inverter must be followed by new voltage/current compatibility checks and a fresh simulation. Published results in this repository apply only to the documented `Variant1` configuration.

## ⚠️ Scope and Limitations

- Results are simulated annual estimates, not measured plant performance.
- The weather file is Meteonorm synthetic data for 1998-2000 rather than on-site measurements.
- No 3D scene or near-shading model is defined in the PVsyst variant.
- Soiling and dust losses are not explicitly modeled, despite their relevance in Kuwait.
- The study uses a free-horizon assumption.
- Structural loading, row spacing, inter-row shading, cable ampacity, protection devices, grounding, and grid-interconnection studies are outside the supplied simulation scope.
- The economic section in the final report is preliminary and depends strongly on assumed equipment costs, tariff, O&M, degradation, and project lifetime.

These limitations are opportunities for further engineering work rather than features of the current model.

## 📁 Repository Structure

```text
kuwait-university-grid-connected-pv-system/
├── analysis/
│   └── matlab/
│       ├── EE440_PV_System_Plots.mlx
│       ├── EE440_PV_System_Plots_Code_Listing.pdf
│       ├── Main-Results.csv
│       ├── Detailed system losses.csv
│       └── weather data.csv
├── docs/
│   ├── figures/
│   │   ├── irradiation-vs-energy-output.png
│   │   ├── monthly-energy-injected-to-grid.png
│   │   ├── monthly-performance-ratio.png
│   │   ├── performance-ratio-vs-temperature.png
│   │   ├── pvsyst-loss-diagram.png
│   │   ├── pvsyst-main-results.png
│   │   └── pvsyst-single-line-diagram.png
│   └── reports/
│       ├── EE440_Grid_Connected_PV_System_Final_Report.docx
│       ├── EE440_Grid_Connected_PV_System_Final_Report.pdf
│       └── PVsyst_Variant1_Simulation_Report.pdf
├── pvsyst/
│   ├── workspace-files/
│   │   ├── Project2.PRJ
│   │   ├── Project2.VC0
│   │   └── Jal_b ash Shuy_kh_MN82_SYN.MET
│   └── PVsyst_Project2_Import_Archive.zip
├── .gitattributes
├── .gitignore
├── CITATION.cff
└── README.md
```

## 🔭 Future Work

- Model soiling and dust accumulation using a justified monthly loss profile.
- Build an accurate 3D scene for near-shading analysis.
- Validate the simulation with measured irradiance and operating data.
- Develop the protection, cable-sizing, grounding, and grid-interconnection design.
- Compare the baseline module with a bifacial alternative.
- Evaluate storage only after defining an actual university load profile and operating objective.
- Refine the financial model with sourced quotations, tariff scenarios, replacement costs, and discounted cash flow.

## 🎓 Academic Context

| Item | Details |
|---|---|
| University | Kuwait University |
| College | College of Engineering and Petroleum |
| Department | Electrical Engineering |
| Course | EE440 — Sustainable Energy Technologies |
| Project | Project 2: Sizing a Grid-Connected PV System Using PVsyst |
| Authors | Ibrahim Khalil Anany and Muhammed Iqbal |
| Instructors | Dr. Sultan Alanzi and Eng. Olfat Hamdan |
| Submission date | April 12, 2026 |

The full analysis, assumptions, figures, preliminary economics, references, and conclusions are available in the [final project report](docs/reports/EE440_Grid_Connected_PV_System_Final_Report.pdf). The original [PVsyst simulation report](docs/reports/PVsyst_Variant1_Simulation_Report.pdf) provides the detailed configuration, main results, loss diagram, predefined graphs, and single-line diagram.
