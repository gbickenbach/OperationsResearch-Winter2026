# Route Optimization with Time Windows and Uncertainty

## Overview

This project implements a vehicle routing and scheduling optimization model using **Gurobi**. The model determines an optimal sequence of visits between multiple locations while minimizing travel time (or another selected objective) subject to operational constraints.

Travel times are obtained dynamically through the **DistanceMatrix.ai API**, allowing the optimization to use realistic road network travel times instead of straight-line distances.

The project also includes:

- Monte Carlo simulation for uncertainty analysis
- Sensitivity analysis on travel time variability
- Interactive Gantt chart visualization of optimized schedules
- Automatic generation of travel-time matrices from geographic coordinates

---

## Features

- Real-world travel times from DistanceMatrix.ai
- Mixed-Integer Linear Programming (MILP) optimization using Gurobi
- Scheduling with time windows
- Route sequencing
- Monte Carlo robustness analysis
- Sensitivity analysis under stochastic travel times
- Interactive Plotly Gantt charts for schedule visualization

---

## Project Structure

```
Project.ipynb
│
├── Data collection
│   ├── DistanceMatrix.ai API requests
│   ├── Travel time matrix generation
│   └── Coordinate preprocessing
│
├── Optimization model
│   ├── Decision variables
│   ├── Routing constraints
│   ├── Scheduling constraints
│   ├── Objective function
│   └── Gurobi solver
│
├── Visualization
│   └── Interactive Gantt charts
│
└── Sensitivity Analysis
    ├── Monte Carlo simulation
    └── Robustness evaluation
```

---

## Requirements

Install the required packages:

```bash
pip install gurobipy numpy pandas matplotlib plotly requests scipy
```

You will also need:

- A valid **Gurobi license**
- A **DistanceMatrix.ai API key**

---

## Main Components

### 1. Travel Time Collection

The function `viaja()` queries the DistanceMatrix.ai API to retrieve travel times between every origin-destination pair.

Inputs:

- Origin coordinates
- Destination coordinates
- Day of week
- Departure time

Outputs:

- Estimated travel times
- Distance matrix

---

### 2. Travel Matrix Construction

`obtaindata()` builds the complete travel-time matrix used by the optimization model.

This includes every origin-destination combination needed by the solver.

---

### 3. Optimization Model

The optimization model is implemented in Gurobi as a Mixed Integer Linear Program.

Typical decision variables include:

- Visit order
- Arrival times
- Route selection

The model enforces routing and scheduling constraints while minimizing the chosen objective.

---

### 4. Schedule Visualization

Two Plotly functions generate interactive Gantt charts showing:

- Arrival times
- Service durations
- Overall schedule

These visualizations make it easy to inspect the optimized route.

---

### 5. Monte Carlo Simulation

The project evaluates solution robustness by repeatedly perturbing travel times according to a stochastic model.

For each simulation:

- Travel times are randomly modified
- The solution is re-evaluated
- Feasibility and objective performance are recorded

This provides an estimate of how sensitive the schedule is to travel-time uncertainty.

---

## Workflow

1. Define location coordinates.
2. Query DistanceMatrix.ai for travel times.
3. Build the travel-time matrix.
4. Solve the optimization model using Gurobi.
5. Visualize the resulting schedule.
6. Perform Monte Carlo sensitivity analysis.

---

## Example Applications

This framework can be adapted for:

- Technician scheduling
- Vehicle routing
- Field service operations
- Delivery optimization
- Inspection planning
- Healthcare home visits
- Facility maintenance scheduling

---

## Technologies Used

- Python
- Gurobi Optimizer
- NumPy
- Pandas
- Plotly
- Matplotlib
- SciPy
- DistanceMatrix.ai API

---

## Notes

- The optimization relies on live travel-time estimates from the API.
- A valid Gurobi license is required to solve the optimization model.
- Monte Carlo analysis is optional but provides valuable insight into schedule robustness under uncertain travel conditions.

---

## Future Improvements

- Multi-vehicle routing
- Multiple depots
- Dynamic traffic updates
- Time-dependent travel times
- Soft time windows
- Service priorities
- Capacity constraints
- GIS map visualization
