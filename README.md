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
Predict patient inflow and optimize healthcare staffing requirements under varying demand conditions using machine learning forecasting models and simulation-based decision systems.

---

## Business Problem
Healthcare facilities struggle with inefficient staffing due to unpredictable patient demand.

Key questions addressed:

- How can patient inflow be accurately forecasted?
- What is the optimal staffing level under varying demand scenarios?
- How can uncertainty in patient arrivals be modeled for better scheduling decisions?
- Which staffing strategies minimize bottlenecks and improve operational efficiency?

---

## Dataset
- **Source:** City of Toronto Open Data (healthcare utilization datasets) + simulated hospital staffing data  
- **Key Features:**
  - Patient admissions and visit volumes  
  - Staff schedules and shift allocations  
  - Unit-level staffing distribution  
  - Temporal patterns (daily, weekly, seasonal trends)  
  - Historical demand variability  

---

## Methodology
- **Predictive Modeling:**  
  Linear Regression, Random Forest, and ARIMA for forecasting patient inflow and staffing demand  

- **Scenario Testing:**  
  Monte Carlo simulation to model uncertainty in patient arrivals and staffing variability  

- **Optimization Logic:**  
  Constraint-based evaluation of staffing strategies under different demand conditions  

- **Dashboards:**  
  Interactive Streamlit application for scenario simulation and decision support  

---

## Pipeline / Architecture
SQL / CSV → Python Preprocessing → Feature Engineering (Lag, Rolling, Seasonal Stats) → Forecasting Models (Linear Regression, Random Forest, ARIMA) → Monte Carlo Simulation → Scenario Optimization → Streamlit Decision-Support App


---

## Tech Stack
Python, Pandas, Scikit-learn, Statsmodels, ARIMA, Monte Carlo Simulation, Streamlit, SQL, Git/GitHub

---

## Project Workflow

| Phase | Task | Status | Deliverable |
|-------|------|--------|-------------|
| Phase 1 | Data cleaning & EDA | In Progress | Cleaned dataset |
| Phase 2 | Feature engineering | In Progress | Time-series features |
| Phase 3 | Model development | In Progress | Forecasting models |
| Phase 4 | Simulation modeling | In Progress | Monte Carlo outputs |
| Phase 5 | Streamlit deployment | Planned | Interactive dashboard |

---

## Deliverables
- Patient inflow forecasting models  
- Monte Carlo simulation engine for uncertainty modeling  
- Staffing optimization framework  
- Streamlit decision-support application 

---

## Current Status
Phase 1 – Data Cleaning & Feature Engineering (In Progress)

---

## Limitations & Insights
- **Limitations:**  
  - Some data is simulated or aggregated, reducing real-world granularity  
  - External disruptions (emergencies, pandemics) not explicitly modeled  
  - Staffing constraints (policy, union rules) not fully integrated  

- **Insights:**  
  - Strong seasonal and weekly variation in patient inflow  
  - Peak demand periods are consistently identifiable using time-series features  
  - Monte Carlo simulation shows high variability in staffing needs during peak loads  
  - Certain units experience persistent under-staffing during high-demand periods  


---

## Next Steps
1. Improve ARIMA and Random Forest forecasting accuracy  
2. Refine Monte Carlo simulation assumptions  
3. Add constraint-based optimization layer  
4. Complete Streamlit deployment  
5. Add dashboard visualization layer for monitoring  
---


## 📂 Folder Structure

```text
Healthcare_Workforce_Optimization/
│
├── 📁 data/           # Raw and processed staff and patient datasets
├── 📁 notebooks/      # EDA, modeling, and analysis notebooks
├── 📁 scripts/        # Feature engineering, forecasting, simulations
├── 📁 models/         # Trained predictive models
├── 📁 app/            # Streamlit application
├── 📁 diagrams/       # Architecture and workflow diagrams
├── README.md          # Project documentation
└── requirements.txt   # Python environment dependencies
```