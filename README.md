# EPANET Net1 – Gaussian Contaminant Injection Simulation

<p align="center">
  <strong>Contaminant Transport and Water Quality Analysis Using WNTR and EPANET</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/EPANET-Simulation-orange" alt="EPANET">
  <img src="https://img.shields.io/badge/WNTR-Water%20Network%20Modeling-green" alt="WNTR">
  <img src="https://img.shields.io/badge/Research-Academic%20Project-purple" alt="Research">
</p>

---

## Overview

This project simulates contaminant propagation in the **EPANET Net1 water distribution network** using the Water Network Tool for Resilience (WNTR) and EPANET water quality simulation engine.

A time-dependent Gaussian contaminant injection is introduced at reservoir Node 9 to investigate contaminant transport throughout the network.

Three different source concentration scenarios (50, 100, and 200 mg/L) are evaluated over a 10-hour simulation period.

The project analyzes concentration variations at selected monitoring nodes, compares normalized concentration profiles, and visualizes the spatial distribution of the contaminant throughout the network.

## Table of Contents

- [Objectives](#objectives)
- [Network Configuration](#network-configuration)
- [Methodology](#methodology)
- [Simulation Parameters](#simulation-parameters)
- [Results and Visualizations](#results-and-visualizations)
- [Generated Data](#generated-data)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [How to Run](#how-to-run)
- [Technologies Used](#technologies-used)
- [Future Work](#future-work)
- [License](#license)

## Objectives

- Simulate contaminant injection in a water distribution network.
- Model a time-dependent Gaussian injection pattern.
- Investigate contaminant propagation at different network nodes.
- Compare three different source concentration scenarios.
- Analyze normalized concentration profiles (C/C0).
- Visualize contaminant distribution across the network.
- Generate datasets for further analysis and research.

## Network Configuration

The simulation uses the standard EPANET Net1 water distribution network.

| Network Property | Value |
|:---|:---|
| Network | Net1 |
| Number of nodes | 11 |
| Number of links | 13 |
| Injection location | Node 9 (Reservoir) |
| Monitoring nodes | 9, 10, 11, 21, 31 |
| Simulation duration | 10 hours |

## Methodology

### 1. Network Modeling

The Net1 network is loaded using WNTR and simulated using the EPANET water quality simulation engine.

### 2. Gaussian Contaminant Injection

A Gaussian function is used to model the time-dependent contaminant injection:

\[
C(t)=C_0 \exp\left(-\frac{(t-\mu)^2}{2\sigma^2}\right)
\]

Where:

- \(C_0\): Maximum source concentration.
- \(\mu\): Injection peak time (2 hours).
- \(\sigma\): Standard deviation (0.4 hours).
- \(t\): Simulation time.

The Gaussian injection pattern is normalized between 0 and 1 and applied as a source pattern at Node 9.

### 3. Source Concentration Scenarios

Three different maximum source concentrations are investigated:

| Scenario | Source Concentration |
|:---:|:---:|
| 1 | 50 mg/L |
| 2 | 100 mg/L |
| 3 | 200 mg/L |

### 4. Water Quality Simulation

The EPANET simulator is executed through WNTR. Contaminant concentrations are extracted at five monitoring nodes:

- Node 9
- Node 10
- Node 11
- Node 21
- Node 31

### 5. Normalized Concentration Analysis

Normalized concentration is calculated as:

\[
C_{norm}(t)=\frac{C(t)}{C_0}
\]

This allows comparison of contaminant propagation independently of the source concentration magnitude.

## Simulation Parameters

| Parameter | Value |
|:---|:---|
| Simulation duration | 10 hours |
| Hydraulic timestep | 60 seconds |
| Quality timestep | 60 seconds |
| Pattern timestep | 60 seconds |
| Report timestep | 60 seconds |
| Injection peak time | 2 hours |
| Gaussian standard deviation | 0.4 hours |
| Source concentrations | 50, 100, 200 mg/L |
| Quality parameter | CHEMICAL |
| Chemical name | Contaminant |
| Bulk reaction coefficient | 0 |
| Wall reaction coefficient | 0 |

## Results and Visualizations

### 1. Contaminant Concentration Profiles

Concentration variations over time at five monitoring nodes under three different injection scenarios.

<p align="center">
  <img src="outputs/concentration_profiles.png" width="90%" alt="Contaminant Concentration Profiles">
</p>

### 2. Normalized Concentration Profiles

Comparison of normalized concentration (C/C0) for the three source concentration scenarios.

<p align="center">
  <img src="outputs/normalized_profiles.png" width="90%" alt="Normalized Concentration Profiles">
</p>

### 3. Network Contamination Map

Spatial distribution of contaminant concentration across the Net1 network at 2 hours, considering a source concentration of 100 mg/L.

<p align="center">
  <img src="outputs/network_map.png" width="75%" alt="Net1 Contaminant Distribution Map">
</p>

## Generated Data

The simulation automatically generates the following output files:

| File | Description |
|:---|:---|
| `concentration_data.csv` | Concentration measurements for all scenarios |
| `peak_comparison.csv` | Maximum concentration at each monitoring node |
| `concentration_profiles.png` | Contaminant concentration profiles |
| `normalized_profiles.png` | Normalized concentration profiles |
| `network_map.png` | Spatial contaminant distribution map |

## Project Structure

```text
wntr/
│
├── README.md
├── main.py
├── Net1.inp
├── requirements.txt
│
└── outputs/
    ├── concentration_profiles.png
    ├── normalized_profiles.png
    ├── network_map.png
    ├── concentration_data.csv
    └── peak_comparison.csv
```

## Installation

Clone the repository:

```bash
git clone https://github.com/AtrBrz/wntr.git
```

Navigate to the project directory:

```bash
cd wntr
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

Alternatively, install the dependencies directly:

```bash
pip install wntr numpy pandas matplotlib networkx
```

## How to Run

Make sure that `Net1.inp` is available in the project directory.

Execute the Python script:

```bash
python main.py
```

The simulation will generate concentration profiles, normalized concentration profiles, a network contamination map, and CSV datasets.

## Technologies Used

| Technology | Purpose |
|:---|:---|
| Python | Main programming language |
| WNTR | Water distribution network modeling |
| EPANET | Hydraulic and water quality simulation |
| NumPy | Gaussian injection pattern generation |
| Pandas | Data processing and CSV generation |
| Matplotlib | Data visualization |
| NetworkX | Network graph visualization |

## Future Work

- Investigate different contaminant injection locations.
- Evaluate the influence of injection duration and intensity.
- Analyze contaminant propagation under different hydraulic conditions.
- Develop machine learning models for contaminant detection and prediction.

## License

This project is intended for research and academic purposes.

---

<p align="center">
  <strong>EPANET Net1 | Water Quality Simulation | Contaminant Transport Analysis</strong>
</p>
