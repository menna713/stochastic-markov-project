$readme = @'
# Earthquake Magnitude State Modeling Using Discrete-Time Markov Chains (DTMC)

## Project Overview

This repository contains the implementation and analysis for **Project 1** of the **Stochastic Processes** course (Fall 2026) at the **Faculty of Computing and Data Science (FCDS), Alexandria University**.

The objective is to explore transitions between the reported magnitude categories of consecutive recorded earthquakes using a **Discrete-Time Markov Chain (DTMC)**.

The data were downloaded from the [USGS Earthquake Catalog](https://earthquake.usgs.gov/earthquakes/search/) for a selected search region around Japan. The actual recorded period extends from **20 November 2012 to 26 November 2026**; exact geographic search bounds are not documented here.

The original CSV contains **13,790 seismic events and 22 columns**. Excluding five non-earthquake events leaves **13,785 earthquakes**.

**Current progress:** The notebook covers data inspection, preprocessing, state definition, consecutive-state pairing, and transition counting. Transition-matrix estimation and the remaining analyses below are planned, not yet implemented in the uploaded notebook.

The model is exploratory and educational; it is not a validated earthquake forecasting system.

---

## Course Requirements & Methodology

### R1 - Problem Formulation & State Space

- **System:** The chronological sequence of earthquakes recorded within the selected search region.
- **State variable:** X_t is the reported magnitude category of the t-th recorded earthquake.
- **State space:** Three project-defined categories:

| State | Reported magnitude M |
|---|---|
| Lower | M < 4.5 |
| Medium | 4.5 <= M < 5.5 |
| Higher | M >= 5.5 |

- **Step definition:** One step means the next recorded earthquake, not a day or another fixed time interval.
- **Markov assumption:** The current category is used as a compact summary for estimating the next category, providing a simple first-order baseline without modeling the full event history.
- **Limitations:** Preprocessing does not establish the Markov property. Earlier events, location, and elapsed time may contain additional information; using one transition matrix also assumes constant transition probabilities.
- **Magnitude handling:** Reported magnitudes are retained alongside `magType`; different magnitude scales have not been standardized.

### R2 - Empirical Transition Matrix (P)

**Prepared:** The notebook constructs **13,784 consecutive-state pairs** and their transition-count table.

**Remaining:**
- Estimate each transition probability by dividing its count by the total outgoing count for the current state.
- Preserve the state order: `Lower`, `Medium`, `Higher`.
- Verify that probabilities are nonnegative and every row sums to one.
- Draw the state-transition diagram, including self-transitions.

### R3 - n-Step Transition Behavior

**Planned:**
- Specify an initial state distribution.
- Compute P^n and the resulting state distribution for n = 2, n = 3, and a large n.
- Interpret results in event steps rather than calendar time.

### R4 - Steady-State Analysis

**Planned:**
- Solve pi = pi P with the distribution summing to one.
- Check the conditions required for convergence.
- Interpret long-run proportions of recorded earthquake categories, rather than proportions of elapsed time.
- Compare the stationary distribution with P^n for a large n.

### R5 - Absorption & First-Passage Analysis

**Planned:**
- Create a separate copy of P with `Higher` made absorbing to study the first occurrence of an earthquake in that category.
- Preserve the original P for the preceding analyses.
- Arrange the modified matrix in canonical form and compute:
  - **Fundamental matrix:** N = (I - Q)^(-1)
  - **Absorption probabilities:** B = N R
  - **Expected steps until absorption:** t = N 1
- Verify that the target is reachable with probability one from the transient states before applying these calculations.
- Interpret expected steps as subsequent recorded earthquakes, not days.

---

## Repository Structure

| File | Description |
|---|---|
| `Japan_Region_Earthquakes_2012_2026.csv` | Original downloaded seismic-event data, including the five events excluded during preprocessing |
| `P1_Markov Chain Analysis of Earthquake.ipynb` | Data inspection, preprocessing, state definition, and transition counting |
| `README.md` | Project description, methodology, and implementation status |
| `.gitignore` | Git exclusion rules |

The notebook and CSV are stored together in the repository root. Run the notebook from this directory with the dataset filename used in its loading cell.
'@

$utf8NoBom = New-Object System.Text.UTF8Encoding($false)
[System.IO.File]::WriteAllText(
    (Join-Path $repoDir "README.md"),
    $readme,
    $utf8NoBom
)