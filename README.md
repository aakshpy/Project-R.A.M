# R.A.M.S. (Risk & Mitigation System): Impactor-2025

**R.A.M.S.** is an interactive simulation and visualization suite developed for the NASA Space Apps Challenge. It translates complex orbital mechanics and planetary science data into intuitive, layman-friendly metrics to help the public and decision-makers understand asteroid threats and the effectiveness of mitigation strategies.

## 🚀 Project Overview

A newly identified near-Earth asteroid, "Impactor-2025," poses a potential threat. Our project integrates real-time datasets from NASA and the USGS to model impact scenarios, calculate measurable disaster metrics, and simulate deflection missions. We transitioned from a CLI-based analysis tool to a full-stack API architecture to power a dynamic frontend visualizer.

## 🛠️ Key Features

* **Real-Time Risk Retrieval**: Dynamically fetches asteroid data, including impact probability and velocity, using the **NASA SSD/CNEOS Sentry API**.
* **Impact Severity Modeling**: Calculates physical consequences such as heavy destruction radii ($r_h$), seismic magnitude ($M_w$), and crater dimensions based on kinetic energy scaling laws.
* **Mitigation Simulation**: Models kinetic deflection attempts, calculating the required $\Delta v$ (Delta V) to ensure a safe miss distance from Earth.
* **Mission Safety Assessment**: Monitors space weather via the **NASA DONKI API** to determine if Coronal Mass Ejections (CMEs) pose a risk to launch electronics.
* **Human-Centric Comparisons**: Contextualizes abstract energy values (Megatons) by comparing them to historical events like the Chicxulub impact or the Tsar Bomba.

## 📂 Module Breakdown

The system is powered by three specialized backend modules:

### 1. Risk & Mitigation Engine (`R.A.M.S.py`)
The "brain" of the project that handles physics calculations.
* **Sentry Integration**: Fetches data for designations like **2000 SG344**.
* **Blast Radii**: Uses airblast scaling laws to predict destruction zones (4 psi and 1 psi).
* **Deflection Logic**: Simulates how a small nudge applied years in advance results in a significant Earth-miss distance.

### 2. Space Weather Sentinel (`mission_conditions.py`)
A safety check for hypothetical deep-space missions.
* **DONKI Integration**: Analyzes solar activity from the last 7 days.
* **Risk Levels**: Provides "Nominal," "Caution," or "Warning" statuses based on recent CME counts to advise on launch safety.

### 3. Impact Energy Comparator (`impact_energy_comp.py`)
Translates scientific data into understandable context.
* **Benchmarking**: Compares asteroid energy in Joules and Megatons to world energy consumption and natural disasters.
* **Dynamic Scaling**: Only displays comparisons that are relevant to the asteroid's specific energy scale.

## 📡 Data Sources

* **NASA CNEOS Sentry API**: For asteroid orbital data and impact probabilities.
* **NASA DONKI API**: For real-time monitoring of solar events (CMEs).
* **USGS Data Models**: Used as the basis for scaling laws regarding seismic and cratering effects.

## ⚙️ Installation & Usage

1.  **Clone the Repo**:
    ```bash
    git clone [https://github.com/](https://github.com/)[Your-Username]/[Your-Repo-Name].git
    ```
2.  **Install Dependencies**:
    ```bash
    pip install flask requests
    ```
3.  **Run the Backend Services**:
    * **RAMS Engine**: `python R.A.M.S.py` (Runs on Port 5000)
    * **Energy Comparator**: `python impact_energy_comp.py` (Runs on Port 5001)
    * **Mission Sentinel**: `python mission_conditions.py` (Runs on Port 5002)

---
*Developed for the NASA Space Apps Challenge.*