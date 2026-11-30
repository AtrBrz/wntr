# EPANET Net1: Gaussian Contaminant Injection Simulation

<p align="center">
  <strong>Contaminant Transport and Water Quality Analysis Using WNTR and EPANET</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/EPANET-Simulation-orange" alt="EPANET">
  <img src="https://img.shields.io/badge/WNTR-Water%20Network%20Modeling-green" alt="WNTR">
  <img src="https://img.shields.io/badge/Research-Water%20Quality-purple" alt="Research">
</p>

---

## Overview

This project presents a water quality simulation of the **EPANET Net1 water distribution network** using the Water Network Tool for Resilience (WNTR).

A time-dependent Gaussian contaminant injection is introduced at reservoir Node 9 to investigate contaminant propagation throughout the network.

Three different source concentration scenarios (50, 100, and 200 mg/L) are evaluated over a 10-hour simulation period.

The simulation analyzes concentration variations at selected monitoring nodes and provides graphical and numerical representations of contaminant transport.

## Table of Contents

- [Objectives](#objectives)
- [Network Configuration](#network-configuration)
- [Methodology](#methodology)
- [Simulation Parameters](#simulation-parameters)
- [Results and Visualizations](#results-and-visualizations)
- [Generated Data](#generated-data)
- [Installation](#installation)
- [How to Run](#how-to-run)
- [Technologies](#technologies)
- [Future Work](#future-work)

## Objectives

- Simulate contaminant injection in a water distribution network.
- Model a time-dependent Gaussian injection pattern.
- Investigate contaminant propagation at different network nodes.
- Compare three source concentration scenarios.
- Analyze normalized concentration profiles.
- Visualize spatial contaminant distribution.
- Export simulation results for further research.

## Network Configuration

The simulation uses the standard EPANET Net1 network.

| Network Property | Value |
|:---|:---|
| Network | Net1 |
| Number of nodes | 11 |
| Number of links | 13 |
| Injection node | Node 9 (Reservoir) |
| Monitoring nodes | 9, 10, 11, 21, 31 |
| Simulation duration | 10 hours |

## Methodology

### 1. Network Modeling

The Net1 network is loaded using WNTR and simulated using the EPANET water quality engine.

### 2. Gaussian Contaminant Injection

A Gaussian function defines the time-dependent contaminant injection:

\[
C(t)=C_0 \exp\left(-\frac{(t-\mu)^2}{2\sigma^2}\right)
\]

Where:

- \(C_0\): Maximum source concentration.
- \(\mu\): Injection peak time (2 hours).
- \(\sigma\): Standard deviation (0.4 hours).
- \(t\): Simulation time.

### 3. Source Concentration Scenarios

Three injection scenarios are considered:

| Scenario | Source Concentration |
|:---:|:---:|
| 1 | 50 mg/L |
| 2 | 100 mg/L |
| 3 | 200 mg/L |

### 4. Normalized Concentration Analysis

Normalized concentration is calculated as:

\[
C_{norm}(t)=\frac{C(t)}{C_0}
\]

This allows comparison of concentration profiles independently of the source concentration magnitude.

## Simulation Parameters

| Parameter | Configuration |
|:---|:---|
| Simulation duration | 10 hours |
| Hydraulic timestep | 60 seconds |
| Quality timestep | 60 seconds |
| Pattern timestep | 60 seconds |
| Report timestep | 60 seconds |
| Injection peak | 2 hours |
| Gaussian standard deviation | 0.4 hours |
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

The simulation generates the following outputs:

| File | Description |
|:---|:---|
| `concentration_data.csv` | Concentration measurements for all scenarios |
| `peak_comparison.csv` | Maximum concentration at each monitoring node |
| `concentration_profiles.png` | Concentration profiles |
| `normalized_profiles.png` | Normalized concentration profiles |
| `network_map.png` | Network contamination map |

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

Install the required Python libraries:

```bash
pip install -r requirements.txt
```

## How to Run

Make sure `Net1.inp` is available in the project directory.

Execute the simulation:

```bash
python main.py
```

The output plots and CSV files will be generated automatically.

## Project Structure

```text
EPANET-Net1-Contaminant-Simulation/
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

## Technologies

| Technology | Purpose |
|:---|:---|
| Python | Main programming language |
| WNTR | Water network modeling |
| EPANET | Hydraulic and water quality simulation |
| NumPy | Gaussian injection generation |
| Pandas | Data processing |
| Matplotlib | Visualization |
| NetworkX | Network graph visualization |

## Future Work

- Investigate different contaminant injection locations.
- Evaluate the influence of injection duration and intensity.
- Analyze contaminant propagation under different hydraulic conditions.
- Develop machine learning models for contaminant detection and prediction.

---

<p align="center">
  <strong>Research Project | Water Distribution Networks | Contaminant Transport Simulation</strong>
</p>
