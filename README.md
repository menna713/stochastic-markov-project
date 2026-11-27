# Network Traffic State Modeling Using Discrete-Time Markov Chains (DTMC)

## 📌 Project Overview
This repository contains the implementation and analysis for **Project 1** of the **Stochastic Processes** course (Fall 2026) at the **Faculty of Computing and Data Science (FCDS), Alexandria University**. 

The objective of this project is to model sequential network traffic behavior as a **Discrete-Time Markov Chain (DTMC)** using real-world telemetry from the [Network Intelligence Traffic Dataset](https://www.kaggle.com/datasets/colabsss/network-intelligence-traffic-dataset). By discretizing network traffic into distinct operational states, we estimate transition dynamics, evaluate short-term and long-run steady-state distributions, and compute expected hitting times to critical network states via absorption analysis.

---

## 🎯 Course Requirements & Methodology

### R1 — Problem Formulation & State Space
- **System:** Sequential network traffic flow sampled across discrete time steps.
- **State Space ($S$):** Traffic records are mapped into finite, mutually exclusive states (e.g., `Normal`, `Moderate/Elevated`, `High-Load/Congested`, `Anomalous/Attack`).
- **Markov Property Justification:** Given the current network traffic state $X_t$, the immediate next state $X_{t+1}$ depends primarily on the present congestion/load condition rather than the full historical trajectory:
  $$P(X_{t+1} = j \mid X_t = i, X_{t-1}, \dots, X_0) = P(X_{t+1} = j \mid X_t = i) = p_{ij}$$

### R2 — Empirical Transition Matrix ($P$)
- Construct the one-step transition probability matrix $P = [p_{ij}]$ from sequential state transitions in the dataset.
- Validate row-stochasticity ($\sum_{j \in S} p_{ij} = 1$ for all $i \in S$) and visualize the state-transition diagram.

### R3 — $n$-Step Transition Behavior
- Given an initial state distribution $\pi^{(0)}$, compute the state distribution after $n$ steps:
  $$\pi^{(n)} = \pi^{(0)} P^n$$
- Evaluate $P^n$ and $\pi^{(n)}$ for $n = 2$, $n = 3$, and a large $n$ (e.g., $n = 50$).

### R4 — Steady-State Analysis
- Solve the stationary distribution $\pi$ analytically via:
  $$\pi = \pi P, \quad \text{subject to } \sum_{i \in S} \pi_i = 1$$
- Interpret the long-run proportion of time the network spends in each traffic state and verify convergence against $P^n$ for large $n$.

### R5 — Absorption & First-Passage Time Analysis
- Convert a target state of interest (e.g., `Congested` or `Anomalous`) into an **absorbing state** ($p_{kk} = 1$).
- Rewrite $P$ in canonical form:
  $$P_{\text{canonical}} = \begin{pmatrix} Q & R \\ \mathbf{0} & I \end{pmatrix}$$
- Compute:
  - **Fundamental Matrix:** $N = (I - Q)^{-1}$
  - **Absorption Probabilities:** $B = N R$
  - **Expected Steps Until Absorption:** $\mathbf{t} = N \mathbf{1}$ (expected time to reach the target state starting from each transient state).

---

## 📂 Repository Structure

```text
stochastic-markov-network-traffic/
├── data/
│   ├── raw/                  # Raw Kaggle CSV files (excluded from Git via .gitignore)
│   └── processed/            # Cleaned and state-encoded time-series data
├── src/
│   ├── __init__.py
│   ├── preprocessing.py      # Data cleaning, sorting, and state discretization
│   ├── markov_model.py       # Transition matrix, n-step, steady-state & absorption math
│   └── visualization.py      # State-transition diagrams and convergence plots
├── notebooks/
│   └── eda_exploration.ipynb # Exploratory Data Analysis & threshold selection
├── outputs/
│   ├── figures/              # Saved plots and transition diagrams for the report
│   └── tables/               # Exported matrices (P, P^n, N, B, t)
├── report/
│   └── Project1_Report.pdf   # Final written report with team details and interpretations
├── main.py                   # End-to-end execution script
├── requirements.txt          # Python dependencies
├── .gitignore
└── README.md
