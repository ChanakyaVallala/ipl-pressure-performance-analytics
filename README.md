# IPL Pressure Performance Analytics (2022–2026)

A data-driven sports analytics project to identify the most reliable IPL batters and bowlers under pressure using ball-by-ball data, performance metrics, match-level consistency, and exposure-based scoring.

## Project Overview

This project analyzes IPL seasons 2022–2026 to evaluate how batters and bowlers perform in high-pressure match situations.

Rather than ranking players using overall statistics alone, the framework reconstructs pressure states and evaluates player performance using a combined rating model.

## Objectives

- Identify the top 10 batters under pressure.
- Identify the top 10 bowlers under pressure.
- Evaluate performance consistency across qualifying matches.
- Account for differences in player exposure.
- Test ranking robustness using alternative scoring weights.

## Methodology

### 1. Data Preparation
- Explored and cleaned IPL ball-by-ball data.
- Prepared match-level and delivery-level datasets.
- Reconstructed innings progression and chase situations.

### 2. Pressure-State Reconstruction

Chase pressure was classified using Required Run Rate (RRR):

| Pressure Category | Required Run Rate |
|---|---:|
| Baseline | Below 10 |
| Moderate | 10–12 |
| High | 12–18 |
| Extreme | 18 or above |

High and Extreme states were combined for the primary pressure analysis.

### 3. Batter Evaluation

Batters were evaluated using:
- Pressure strike rate
- Strike-rate improvement
- Adjusted runs per delivery
- Boundary rate
- Sample confidence

### 4. Bowler Evaluation

Bowlers were evaluated using:
- Pressure wickets
- Pressure economy
- Bowling strike rate
- Bowling average
- Dot-ball percentage
- Sample confidence

### 5. Final Selection Rating

The final rating combines three components:

| Component | Weight |
|---|---:|
| Performance | 60% |
| Match-level consistency | 25% |
| Exposure confidence | 15% |

**Final Rating = (0.60 × Performance) + (0.25 × Consistency) + (0.15 × Exposure)**

## Key Results

### Top 10 Batters

| Rank | Player | Final Rating |
|---:|---|---:|
| 1 | Tristan Stubbs | 80.98 |
| 2 | Rinku Singh | 75.16 |
| 3 | David Miller | 75.00 |
| 4 | Namboori Tilak Varma | 72.69 |
| 5 | Sai Sudharsan | 72.09 |
| 6 | Marcus Stoinis | 71.76 |
| 7 | Tim David | 70.57 |
| 8 | Ayush Badoni | 68.17 |
| 9 | Heinrich Klaasen | 61.79 |
| 10 | Suryakumar Yadav | 61.49 |

### Top 10 Bowlers

| Rank | Player | Final Rating |
|---:|---|---:|
| 1 | Eshan Malinga | 89.72 |
| 2 | Mohit Sharma | 88.27 |
| 3 | Matheesha Pathirana | 88.13 |
| 4 | Varun Chakravarthy | 80.93 |
| 5 | Sunil Narine | 80.01 |
| 6 | Rashid Khan | 75.60 |
| 7 | Yuzvendra Chahal | 73.89 |
| 8 | Prasidh Krishna | 73.48 |
| 9 | Maheesh Theekshana | 72.90 |
| 10 | Jasprit Bumrah | 72.02 |

## Validation and Sensitivity Analysis

| Metric | Batters | Bowlers |
|---|---:|---:|
| Eligible players | 45 | 53 |
| Validated players | 16 | 47 |
| Reserve players | 29 | 6 |
| Top 10 stability — performance-focused | 100% | 90% |
| Top 10 stability — consistency-focused | 100% | 90% |

Alternative weighting scenarios were used to evaluate the robustness of the final rankings.

## Visualizations

The project includes:
- Top 10 batter and bowler rankings
- Performance component breakdowns
- Rating distributions
- Exposure distributions
- Exposure versus final rating plots

See the `outputs/charts/` directory.

## Technology Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Statistical analysis and percentile-based scoring

## Repository Structure

```text
ipl-pressure-performance-analytics/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── notebooks/
│   └── IPL_Pressure_Analysis.ipynb
│
├── data/
│   └── README.md
│
├── outputs/
│   ├── charts/
│   ├── tables/
│   └── validation/
│
└── docs/
    └── methodology_report.md
```

## Limitations

- Some delivery classifications and extras-accounting interpretations are provisional.
- Interrupted innings and revised targets may affect pressure-state reconstruction.
- Pressure thresholds and scoring weights are analytical choices, not official IPL definitions.
- Ratings are comparative analytical indicators and do not guarantee future player performance.

## Reproducibility

The analysis notebook and exported results are provided in this repository.

The original competition dataset is not included. Users must obtain the source data independently and ensure they have permission to use it.

## Project Context

Developed as part of the **CRP SupeRR Selector Season 2** challenge.

---

**Note:** This project is an independent analytical exercise. Player rankings represent the output of the stated methodology and should not be interpreted as official IPL rankings.
