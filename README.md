# A* Route Planner

> Notebook-based A* search implementation for shortest-path planning on road-network graphs with interactive visualization.

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](#)
[![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange.svg)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

## Overview

This project implements an A* route planner that finds the shortest path between two intersections on predefined road-network graphs. The solution is built around a `PathPlanner` class inside the main notebook and uses a Euclidean-distance heuristic to guide search efficiently toward the goal.

The repository is designed as a compact educational implementation rather than a production mapping system. It includes graph-loading helpers, interactive Plotly visualization, and a small validation harness to confirm that the planner returns the expected paths on the provided sample map.

## Key Features

### Core Capabilities
- **A* path planning**: Computes shortest routes between selected start and goal intersections.
- **Euclidean heuristic**: Uses straight-line distance as an admissible and consistent heuristic.
- **Path reconstruction**: Tracks parent nodes and rebuilds the final route after search completes.

### Additional Features
- **Interactive map visualization**: Displays road connectivity and the computed route with Plotly.
- **Built-in validation**: Includes provided route checks through a lightweight test harness.

## Problem Statement

The task is to plan the shortest route across a road graph where each node represents an intersection and each edge represents a valid road connection. The challenge is to search efficiently without exploring unnecessary parts of the graph, while still guaranteeing an optimal path.

## Objectives

- Implement the core A* search data structures and scoring logic.
- Use a geometric heuristic to prioritize promising search directions.
- Reconstruct and visualize the resulting shortest path.
- Validate the implementation on the provided map scenarios.

## Results

| Check | Result |
|--------|--------|
| Preliminary sample route | Passed |
| Provided validation cases | 3 / 3 passed |
| Heuristic used | Euclidean distance |
| Output format | Path list and inline map visualization |

Interpretation:
- Best result: **The planner returns the expected shortest paths for the provided test cases.**
- Main takeaway: **A* with Euclidean distance works well for the supplied spatial road graphs.**
- Limitation: **The implementation operates on embedded sample maps rather than external map data.**

## Demo / Outputs

- Main notebook: `project_notebook.ipynb`
- Graph helpers and visualization utilities: `helpers.py`
- Validation harness: `test.py`

Typical notebook outputs include:
- a rendered road-network graph
- a shortest-path list for the selected start and goal nodes
- inline confirmation messages for the provided tests

## Tech Stack

**Languages & Tools**
- Python
- Jupyter Notebook
- Git and GitHub

**Libraries / Frameworks**
- NetworkX
- Plotly

## Project Structure

```text
AStarRoutePlanner/
├── README.md
├── project_notebook.ipynb
├── helpers.py
└── test.py
```

## File Guide

| File | Purpose |
|------|---------|
| `project_notebook.ipynb` | Main notebook containing the A* implementation, walkthrough, and written explanations |
| `helpers.py` | Predefined maps plus graph visualization helpers |
| `test.py` | Validation cases for checking returned shortest paths |

## Data / Map Setup

This project does not depend on an external dataset download. The sample road networks are embedded directly in `helpers.py` as predefined maps:

- `map_10`: a smaller graph for introductory inspection
- `map_40`: a larger graph used for route planning and validation

## Methodology

1. Load the predefined road graph and intersection coordinates.
2. Initialize A* bookkeeping structures such as `openSet`, `closedSet`, `cameFrom`, `gScore`, and `fScore`.
3. Repeatedly expand the node with the lowest `f = g + h`.
4. Update neighbor scores using edge distance and the Euclidean heuristic to the goal.
5. Reconstruct the shortest path once the goal node is reached.

## Architecture / Pipeline

```text
Road Graph -> A* Search -> Score Updates (g, h, f) -> Goal Reached -> Path Reconstruction -> Visualization
```

## Setup

### Prerequisites
- Python 3
- Jupyter Notebook
- NetworkX
- Plotly

### Installation

This repository does not currently include a pinned `requirements.txt`, so install the notebook dependencies directly:

```bash
python3 -m pip install jupyter networkx plotly
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/gour6380/AStarRoutePlanner.git
cd AStarRoutePlanner
```

### 2. Open the notebook

```bash
jupyter notebook project_notebook.ipynb
```

### 3. Execute the notebook

Run the cells from top to bottom to:
- load the sample maps
- build the `PathPlanner`
- visualize the selected route
- run the provided validation checks

## Expected Outcome

After running the notebook, you should see:

- interactive road-network visualizations rendered inline
- the shortest path returned as a list of node IDs
- a sample confirmation for the preliminary route check
- a final validation message indicating that all provided tests pass

This project does not generate saved model artifacts, prediction files, or external reports. The primary outputs are notebook cell results and visualizations.

## Testing / Validation

The repository includes a lightweight validation harness in `test.py`. The notebook runs it with:

```python
from test import test

test(PathPlanner)
```

The stored notebook output shows:

```text
All tests pass! Congratulations!
```

## Example Use Cases

- Study how A* search balances exact path cost and heuristic guidance.
- Visualize shortest-path planning on small road graphs.
- Use the notebook as a reference implementation for graph-search coursework.

## Limitations

- The planner works only on the predefined in-memory sample maps included in the repository.
- The implementation is notebook-centric and not packaged as a reusable CLI or library.
- Dependency versions are not pinned, which may affect reproducibility across environments.

## Future Improvements

- Extract the planner into a standalone Python module.
- Add a `requirements.txt` file for reproducible setup.
- Replace the set-based frontier with a priority queue for better scalability.
- Support loading arbitrary road graphs from external files.

## License

No license file is currently included in this repository.

## Contact

GitHub: [gour6380](https://github.com/gour6380)
