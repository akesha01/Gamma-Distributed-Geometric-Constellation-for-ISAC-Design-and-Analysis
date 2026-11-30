# Gamma-Distributed Geometric Constellation for ISAC: Design and Analysis

Amirhossein Keshavarzchafjiri, Janith K. Dassanayake, Gayan Aruma Baduge, and Mojtaba Vaezi

This repository contains the Python notebook for reproducing Fig. 4 of the manuscript. It generates the three proposed 16-point constellations, plots them alongside the neural-network (NN) and probabilistic constellation shaping (PCS) baselines, and exports the plotted coordinates.

## Run the notebook

From the repository directory, install the dependencies and start JupyterLab.

```bash
python -m pip install jupyterlab numpy scipy pandas matplotlib
jupyter lab
```

Open the constellation reproduction notebook and run all cells.

## Reproduction settings

The candidate amplitude and phase-shift keying (APSK) grid has 10 rings with radii 1 through 10 and 128 equally spaced phase angles per ring. The notebook evaluates the Gamma amplitude density on the raw grid and uses the greedy selector with a nearest-neighbor Euclidean-distance penalty and $\lambda=0.05$. It then normalizes the 16 selected points to unit average symbol energy.

| Scenario | Sensing weight $\omega_d$ | Gamma shape $\alpha$ | Gamma scale $\beta$ |
| --- | ---: | ---: | ---: |
| Radar-centric | 0.95 | 4.71 | 1.00 |
| Trade-off | 0.60 | 3.36 | 1.00 |
| Communication-centric | 0.05 | 4.50 | 18.13 |

The notebook takes these parameter pairs as inputs and computes the proposed constellation points. The comparison uses fixed NN coordinates from Fig. 4(b) and a square 16-QAM grid for the PCS baselines.

## Generated files

| File | Contents |
| --- | --- |
| `isac_reproduction/fig4_constellations.pdf` | Nine constellation panels covering the three design objectives and three methods. |
| `isac_reproduction/constellation_coordinates.csv` | Normalized I/Q coordinates and symbol probabilities for all nine panels. The proposed designs also include the raw ring radius and zero-based phase index. |
