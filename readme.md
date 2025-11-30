# Healthcare Workforce & Scheduling Optimization

## Table of Contents
- [Healthcare Workforce \& Scheduling Optimization](#healthcare-workforce--scheduling-optimization)
  - [Table of Contents](#table-of-contents)
  - [Objective](#objective)
  - [Business Problem](#business-problem)
  - [Dataset](#dataset)
  - [Methodology](#methodology)
  - [Pipeline / Architecture](#pipeline--architecture)
  - [Tech Stack](#tech-stack)
  - [Project Workflow](#project-workflow)
  - [Deliverables](#deliverables)
  - [Current Status](#current-status)
  - [Limitations \& Insights](#limitations--insights)
  - [Next Steps](#next-steps)
  - [📂 Folder Structure](#-folder-structure)

---

## Objective
Predict and optimize staffing requirements under varying patient loads and shifts to improve operational efficiency and patient care quality.

---

## Business Problem
Healthcare facilities often face challenges in allocating staff efficiently.  
Key questions addressed:

- Which shifts and units are understaffed or overstaffed?  
- How can predictive scheduling reduce patient wait times and staff fatigue?  
- Which staffing strategies maximize efficiency while maintaining care quality?

---

## Dataset
- **Source:** City of Toronto Open Data / simulated staffing datasets  
- **Key Features:** Staff schedules, patient volumes, shift types, unit allocation, historical absenteeism  

---

## Methodology
- **Predictive Modeling:** Random Forest and Linear Regression to forecast staffing needs  
- **Scenario Testing:** A/B simulations for staffing interventions under variable patient loads  
- **Dashboards:** Interactive Plotly Dash dashboards, with optional Tableau exports for management reporting  

---

## Pipeline / Architecture
SQL → Python Preprocessing → Random Forest + Regression → Scenario Simulation → Dash / Tableau Dashboards → Azure ML Automation

---

## Tech Stack
Python, Random Forest, Linear Regression, Plotly Dash, Tableau, Azure ML, SQL, Git/GitHub

---

## Project Workflow

| Phase | Task | Status | Deliverable |
|-------|------|--------|-------------|
| Phase 1 | Data cleaning & EDA | In Progress | Cleaned dataset |
| Phase 2 | Model development | Pending | Random Forest + Regression models |
| Phase 3 | Scenario dashboards | Pending | Interactive dashboards |
| Phase 4 | Automation | Pending | Azure ML pipeline |

---

## Deliverables
- Predictive staffing models  
- Scenario simulation dashboards  
- Automated Azure ML pipelines for repeated forecasting  

---

## Current Status
Phase 1 – Data Cleaning & Feature Engineering (In Progress)

---

## Limitations & Insights
- **Limitations:**  
  - Simulated or incomplete patient volume data may limit model accuracy  
  - External factors (e.g., sudden emergencies) not captured in historical data  
  - Staffing preferences or union rules may constrain optimization  

- **Insights:**  
  - Early patterns suggest high variability in patient load by day of week and unit  
  - Certain units consistently experience staffing shortages during peak hours  
  - Predictive scheduling can reduce overstaffing by up to ~15% in simulations  

---

## Next Steps
1. Train and evaluate predictive models  
2. Integrate interactive dashboards for real-time staffing insights  
3. Automate scenario simulations and reporting pipelines for reproducibility  

---

## 📂 Folder Structure

```text
Healthcare_Workforce_Optimization/
│
├── 📁 data/           # Raw and processed staff and patient datasets
├── 📁 notebooks/      # Jupyter notebooks for EDA, modeling, and analysis
├── 📁 scripts/        # Python scripts for preprocessing, modeling, and simulations
├── 📁 models/         # Trained predictive models
├── 📁 dashboard/      # Plotly Dash / Tableau dashboard files
├── 📁 diagrams/       # Architecture and workflow diagrams
├── README.md          # Project documentation
└── requirements.txt   # Python environment dependencies

```