EPANET Net1 – Gaussian Contaminant Injection Simulation Using WNTR

Overview

This project simulates contaminant propagation in the EPANET Net1 water distribution network using the Water Network Tool for Resilience (WNTR) and EPANET hydraulic and water quality simulation engine.

The main objective is to investigate how contaminant concentration changes over time at different network nodes when a time-dependent Gaussian contaminant injection is introduced at the reservoir (Node 9).

Three different source concentrations (50, 100, and 200 mg/L) are investigated to analyze contaminant transport and compare concentration profiles throughout the network.

Objectives

Simulate contaminant injection and propagation in the Net1 water distribution network.

Introduce a time-dependent Gaussian contaminant injection pattern.

Analyze contaminant concentration at selected network nodes.

Compare contaminant propagation under different source concentrations.

Evaluate normalized concentration profiles (C/C0).

Visualize contaminant distribution across the network.

Generate CSV datasets for further analysis.

Network Information

The simulation uses the standard EPANET Net1 network.

Parameter

Value

Input file

Net1.inp

Number of nodes

11

Number of links

13

Injection node

Node 9 (Reservoir)

Monitoring nodes

9, 10, 11, 21, 31

Simulation duration

10 hours

Hydraulic timestep

60 seconds

Water quality timestep

60 seconds

Quality parameter

CHEMICAL

Contaminant

Contaminant

Methodology

1. Network Configuration

The Net1 network is loaded using WNTR:

wn = wntr.network.WaterNetworkModel("Net1.inp")

The simulation duration is set to 10 hours, with hydraulic and water quality calculations performed every 60 seconds.

2. Gaussian Contaminant Injection

A Gaussian function is used to model the time-dependent contaminant injection:

[
C(t)=C_0 \exp\left(-\frac{(t-\mu)^2}{2\sigma^2}\right)
]

Where:

(C_0): Maximum source concentration.

(t): Time in hours.

(\mu): Injection peak time (2 hours).

(\sigma): Standard deviation (0.4 hours).

The Gaussian injection pattern is normalized between 0 and 1.

Values below 0.001 are set to zero to eliminate negligible injection concentrations.

3. Source Concentrations

Three different maximum source concentrations are considered:

50 mg/L

100 mg/L

200 mg/L

The contaminant is introduced at Node 9 using a concentration source (CONCEN).

4. Water Quality Simulation

The EPANET simulator is executed through WNTR:

results = wntr.sim.EpanetSimulator(wn).run_sim()

Contaminant concentrations are extracted at the following nodes:

Node 9

Node 10

Node 11

Node 21

Node 31

The concentration profiles are analyzed over the entire 10-hour simulation period.

5. Data Processing

The following processing steps are applied:

Simulation time is converted from seconds to hours.

Concentrations below 0.2% of the corresponding source concentration are set to zero.

The final simulation row is set to zero for visualization and data processing.

6. Normalized Concentration Analysis

To compare the effect of different source concentrations, normalized concentration is calculated as:

[
C_{normalized}(t)=\frac{C(t)}{C_0}
]

This allows comparison of contaminant propagation independently of the initial source concentration.

Visualizations

The project generates three main visualizations.

1. Contaminant Concentration Profiles

Shows the variation of contaminant concentration (mg/L) over time at the selected monitoring nodes for all three source concentrations.

Output: concentration_profiles.png

2. Normalized Concentration Profiles

Compares normalized contaminant concentration (C/C0) over time for the three injection scenarios.

Output: normalized_profiles.png

3. Network Contamination Map

Displays the spatial distribution of contaminant concentration across the Net1 network at 2 hours, considering a source concentration of 100 mg/L.

Node colors represent contaminant concentrations.

Output: network_map.png

Generated Files

After running the Python script, the following files are generated:

File

Description

concentration_profiles.png

Contaminant concentration profiles over time

normalized_profiles.png

Normalized concentration profiles (C/C0)

network_map.png

Spatial contaminant concentration distribution

concentration_data.csv

Combined concentration data for all scenarios

peak_comparison.csv

Maximum concentration at each monitoring node

Requirements

The project requires Python 3 and the following libraries:

WNTR

NumPy

Pandas

Matplotlib

NetworkX

Install the dependencies:

pip install wntr numpy pandas matplotlib networkx

How to Run

Clone the repository:

git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git

Navigate to the project directory:

cd YOUR_REPOSITORY

Make sure Net1.inp is available in the project directory.

Run the Python script:

python main.py

The generated plots and CSV files will be saved in the project directory.

Technologies Used

Python: Main programming language.

WNTR: Water distribution network modeling and analysis.

EPANET: Hydraulic and water quality simulation.

NumPy: Gaussian injection pattern generation.

Pandas: Data processing and CSV generation.

Matplotlib: Data visualization.

NetworkX: Water network graph visualization.

License

This project is intended for research and academic purposes.
