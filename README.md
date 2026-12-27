# MetroSync AI
### Multimodal Urban Transit Intelligence & Stochastic Route Optimization

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=flat-square&logo=openstreetmap&logoColor=white)
![NetworkX](https://img.shields.io/badge/NetworkX-Graph_Analytics-blue?style=flat-square)
![Research](https://img.shields.io/badge/Focus-Computational_Research-8B5CF6?style=flat-square)
![Day](https://img.shields.io/badge/Daily_Challenge-Day_47-black?style=flat-square)

## Overview

MetroSync AI is a computational transportation research framework designed to investigate Mumbai's multimodal public transportation network using real geographical data, graph algorithms, statistical analysis and stochastic decision-making.

The project integrates OpenStreetMap transportation infrastructure with mathematical optimization techniques to evaluate route efficiency, network connectivity, destination accessibility and journey uncertainty.

Unlike conventional shortest-path implementations, MetroSync AI extends deterministic routing into risk-aware transportation intelligence by considering expected journey duration, transfer complexity and hypothetical disruption scenarios.

## Motivation

The inspiration for this project originated from a Mumbai local train journey to Bandra.

Mumbai's transportation ecosystem represents a complex interaction between suburban railways, metro services, buses and pedestrian transfers. Navigating such a network involves more than simply minimizing geographical distance.

MetroSync AI explores how data science, graph theory and operations research can be combined to study these transportation challenges through a reproducible computational framework.

## Research Objectives

- Construct a multimodal transportation graph using real OpenStreetMap records.
- Evaluate heuristic shortest-path optimization against conventional graph search.
- Investigate geographical accessibility to Bandra.
- Analyze structural transportation network connectivity.
- Model journey uncertainty using stochastic simulations.
- Evaluate trade-offs between journey duration, transfers and tail risk.
- Establish computational correctness through independent validation.
- Communicate research findings through scientific visualizations and reports.

## Dataset

| Attribute | Description |
|---|---|
| Source | OpenStreetMap |
| Geographical region | Mumbai, Maharashtra, India |
| Data acquisition | Overpass API |
| Data type | Real geographical transportation infrastructure |
| Network representation | Directed weighted graph |
| Spatial features | Latitude, longitude and transport stop locations |
| Transportation modes | Available mapped railway, metro, bus and other transit routes |
| Journey costs | Model-based estimates |
| Delay distributions | Hypothetical stochastic scenarios |

Transportation infrastructure is retrieved from real geographical records. Travel times and uncertainty parameters are model-based and are not presented as observed operational measurements.

## System Architecture

```mermaid
flowchart TD
    A[OpenStreetMap Data] --> B[Data Extraction and Validation]
    B --> C[Geospatial Processing]
    C --> D[Multimodal Graph Construction]
    D --> E[A Star and Dijkstra]
    D --> F[Tarjan Network Analysis]
    D --> G[Accessibility Intelligence]
    E --> H[Candidate Route Generation]
    H --> I[Monte Carlo Simulation]
    I --> J[CVaR Risk Optimization]
    J --> K[Pareto and Regret Analysis]
    F --> L[Statistical Validation]
    G --> L
    K --> L
    L --> M[Scientific Visualizations]
    M --> N[Research Reports]
```

## Core Research Modules

### 1. Geospatial Transportation Intelligence

- Real OpenStreetMap data acquisition
- Transportation route extraction
- Haversine distance computation
- KD-tree spatial indexing
- Multimodal transfer generation
- Three-dimensional transportation visualization

### 2. Graph-Based Route Optimization

- Directed weighted transportation graph
- A* heuristic search
- Dijkstra shortest-path baseline
- Independent NetworkX verification
- Search-space efficiency analysis
- Heuristic consistency validation

### 3. Accessibility Intelligence

- Destination-oriented accessibility analysis
- Stop-to-Bandra travel-time estimation
- Geographical accessibility zones
- Transportation mode dependency analysis
- Lorenz curve and Gini coefficient

### 4. Structural Network Analysis

- Strongly connected component analysis
- Graph degree distribution
- Tarjan articulation point detection
- Structural connectivity experiments
- Network topology visualization

### 5. Stochastic Mobility Intelligence

- Monte Carlo journey simulation
- Correlated transportation mode shocks
- Common random number methodology
- Hypothetical disruption modelling
- Journey completion probability estimation
- Extreme-delay quantile analysis

### 6. Risk-Aware Route Optimization

- Value at Risk (VaR)
- Conditional Value at Risk (CVaR)
- Expected regret minimization
- Multi-objective Pareto analysis
- Risk-aversion sensitivity
- Commuter preference modelling

### 7. Information Theory and Statistical Research

- Shannon entropy
- Jensen–Shannon divergence
- Spearman correlation
- Paired Wilcoxon signed-rank testing
- Bootstrap confidence intervals
- Computational speedup analysis

## Mathematical Foundation

### A* Search

The evaluation function combines accumulated journey cost with a heuristic estimate of the remaining cost.

$$
f(n)=g(n)+h(n)
$$

The geographical heuristic uses Haversine distance and the maximum assumed transportation speed.

### Stochastic Journey Modelling

Journey duration is evaluated under shared hypothetical uncertainty scenarios.

$$
T_r^{(s)}=\sum_{e\in r}w_eX_e^{(s)}
$$

Where:

- \(r\) represents a candidate route.
- \(w_e\) represents the baseline edge cost.
- \(X_e^{(s)}\) represents the combined stochastic multiplier for scenario \(s\).

### Conditional Value at Risk

CVaR evaluates the expected journey duration within the worst-performing tail of the simulated distribution.

$$
CVaR_\alpha(T)=\frac{1}{1-\alpha}\int_\alpha^1 VaR_u(T)\,du
$$

### Risk-Aware Decision Function

$$
J(r)=(1-\lambda)E[T_r]+\lambda CVaR_{0.95}(T_r)
$$

The risk-aversion coefficient balances expected journey duration against extreme-delay exposure.

### Shannon Entropy

$$
H(X)=-\sum_{i=1}^{n}p_i\log_2(p_i)
$$

Entropy measures diversity in modelled transport-mode time allocation.

## Data Structures and Algorithms

### Problem 1: A* Shortest Path

**Objective:** Find a minimum-cost route through a weighted transportation graph using an admissible geographical heuristic.

**Approach:** Priority queue, adjacency representation and heuristic-guided graph traversal.

- Time complexity: O((V + E) log(V + E))
- Auxiliary space complexity: O(V + E)

### Problem 2: Dijkstra's Algorithm

**Objective:** Compute an independent shortest-path baseline for nonnegative weighted graph edges.

**Approach:** Greedy relaxation using a binary heap.

- Time complexity: O((V + E) log(V + E))
- Auxiliary space complexity: O(V + E)

### Problem 3: Tarjan's Articulation Point Algorithm

**Objective:** Identify vertices whose removal increases the number of connected components in the undirected structural graph.

**Approach:** Iterative depth-first search using discovery timestamps and low-link values.

- Time complexity: O(V + E)
- Auxiliary space complexity: O(V)

## Experimental Framework

| Experiment | Configured scale |
|---|---:|
| Independent shortest-path validation | 100 queries |
| Initial Monte Carlo simulation | 10,000 scenarios |
| Advanced stochastic simulation | 20,000 scenarios per candidate |
| Statistical bootstrap analysis | 5,000 iterations |
| Paired stochastic bootstrap | 2,000 iterations |
| Additional scientific visualizations | 17 |
| Core DSA algorithms | 3 |

Actual experimental findings are generated dynamically from the retrieved transportation network.

## Scientific Visualizations

The project includes visualization modules for:

- Three-dimensional transportation network layers
- Animated geographical journey simulation
- Spatial infrastructure density
- Transportation accessibility maps
- Network degree distribution
- Strongly connected components
- Correlation heatmaps
- Empirical cumulative distribution functions
- Journey exceedance probability
- Multidimensional risk radar charts
- Three-dimensional Pareto frontiers
- Transport-mode Sankey diagrams
- Accessibility Lorenz curves
- Algorithm speedup distributions
- Stochastic journey quantile profiles
- Jensen–Shannon divergence matrices
- Executive research dashboards

## Research Validation

The experimental framework incorporates multiple verification mechanisms:

- Independent shortest-path cost comparisons
- Mathematical heuristic consistency checks
- Graph path validity verification
- Data quality and geographical coordinate auditing
- Tarjan implementation verification against NetworkX
- Paired statistical hypothesis testing
- Bootstrap uncertainty estimation
- SHA-256 dataset integrity manifests
- Fixed random seeds and dependency version recording

Computational validation establishes algorithm correctness within the constructed graph. It does not establish operational transportation accuracy.

## Repository Structure

```text
MetroSync-AI/
│
├── data/
├── algorithms/
├── maps/
├── visualizations/
├── reports/
├── research/
├── advanced_research/
├── final_research/
├── ultimate_intelligence/
│
├── scientific_reporting/
│   ├── graphs/
│   ├── tables/
│   ├── MetroSync_AI_Research_Report.pdf
│   ├── MetroSync_Research_Dashboard.html
│   ├── SCIENTIFIC_RESEARCH_REPORT.md
│   └── MASTER_RESEARCH_METRICS.json
│
├── MetroSync_AI_Complete.ipynb
├── requirements.txt
├── DATA_LICENSE.md
├── ULTIMATE_RELEASE_MANIFEST.json
├── .gitignore
└── README.md
```

Optional generated outputs may be excluded from the compact release package and can be regenerated by executing the corresponding research cells.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Core research implementation |
| NumPy | Numerical computing |
| Pandas | Data processing |
| NetworkX | Graph construction and validation |
| SciPy | Spatial indexing and statistical analysis |
| Matplotlib | Scientific visualization |
| Plotly | Interactive analytics |
| Folium | Geospatial mapping |
| OpenStreetMap | Real transportation infrastructure |
| Overpass API | Geographical data retrieval |
| Google Colab | Research execution environment |

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/MetroSync-AI-Mumbai-Multimodal-Transit-Intelligence.git
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Open the research notebook in Google Colab and execute the phases sequentially.

Internet connectivity is required for initial OpenStreetMap retrieval and certain interactive visualizations.

Run the scientific reporting cell separately if it has not been included in the exported notebook.

## Potential Applications

- Computational transportation planning
- Urban accessibility research
- Multimodal network optimization
- Transportation connectivity analysis
- Risk-aware commuter decision research
- Geospatial data science education
- Graph algorithm benchmarking
- Smart city mobility research

## Research Limitations

- OpenStreetMap transportation coverage may be incomplete.
- Travel times are estimated using assumed transportation speeds.
- Walking transfers are based on geographical proximity rather than verified pedestrian paths.
- Live schedules, passenger demand and actual fare information are unavailable.
- Stochastic delay distributions are hypothetical.
- Candidate-based optimization does not establish global stochastic optimality.
- Accessibility metrics represent mapped stop objects rather than population-level accessibility.
- The framework is not validated for operational navigation.

## Future Research

- Integration of verified GTFS transportation schedules
- GPS-based journey-time calibration
- Time-dependent graph optimization
- Real passenger demand forecasting
- Pedestrian street-network integration
- Empirical delay distribution estimation
- Dynamic transportation digital twins
- Reinforcement learning for adaptive routing

## Data Attribution

Transportation infrastructure data is derived from OpenStreetMap.

Copyright OpenStreetMap contributors.

OpenStreetMap data is available under the Open Database License (ODbL).

https://www.openstreetmap.org/copyright

## Author

**Aditya Dhage**

Aspiring Data Scientist

Research interests: Applied Data Science, Artificial Intelligence
