# ECE350 Lab 4 — TCAD Diode Simulation

Open-source TCAD simulation of an N⁺P silicon diode using [devsim](https://devsim.org/), replacing Synopsys Sentaurus for the ECE350 Lab 4 report.

---

## Repository Contents

| File | Description |
|------|-------------|
| `notebook.ipynb` | Main simulation notebook — all 4 lab parts |

---

## Device Under Simulation

1D N⁺P abrupt junction on a silicon substrate:

| Parameter | Value |
|-----------|-------|
| N⁺ doping $N_d$ | $2 \times 10^{18}\ \text{cm}^{-3}$ |
| P substrate doping $N_a$ | $8 \times 10^{15}\ \text{cm}^{-3}$ |
| Junction depth $x_j$ | $1\ \mu\text{m}$ |
| Total device depth | $10\ \mu\text{m}$ |

---

## Notebook Structure

The notebook is divided into 4 parts, each addressing a lab question:

- **Part 1 — Impurity Profile & Equilibrium Potential**
  Plots the 1D doping profile and equilibrium electrostatic potential. Compares simulated built-in voltage $V_{bi}$ and depletion width $W$ to one-sided abrupt junction theory.

- **Part 2 — Reverse Bias IV & Breakdown Voltage**
  Sweeps 0 → −80 V. Tracks the peak electric field to estimate breakdown voltage using the Sze critical-field criterion ($E_c \approx 4\times10^5\ \text{V/cm}$).

- **Part 3 — Forward Bias IV (0–1 V)**
  Sweeps 0 → +1 V. Fits the ideality factor $n$ in the exponential regime and identifies the onset of high-injection (ohmic) behaviour above ~0.7 V.

- **Part 4 — High-Temperature Operation (600 °C = 873 K)**
  Builds a second device at 873 K. At this temperature $n_i \approx 2.3\times10^{17}\ \text{cm}^{-3} \gg N_a$, so the P region becomes intrinsic, the built-in potential collapses to ~0.16 V, and the device loses rectification. Compares IV characteristics to the 300 K case.

---

## How to Run

### Prerequisites

- Python 3.9+ (tested with Python 3.12 via Miniconda)
- Jupyter (VS Code notebook support, or `jupyter lab`)

All Python dependencies are installed inside the notebook itself via the first cell:

```
%pip install mkl devsim numpy matplotlib
```

### Steps

1. **Clone with submodules:**
   ```bash
   git clone --recurse-submodules <repo-url>
   # or, if already cloned:
   git submodule update --init
   ```

2. **Open the notebook:**
   ```bash
   jupyter lab notebook.ipynb
   # or open in VS Code
   ```

3. **Run all cells in order from the top.**
   Each part depends on the state left by the previous part (device objects persist in the devsim session). Do not skip cells or re-run individual parts out of order without re-running from Cell 1.

> **Note:** Cells 3 (helper functions) and 5 (300 K device setup) must always be run before any other part. Part 4 (Cell 12) also ramps the 300 K device back to 0 V before setting up the 873 K device — this is required because devsim solves all active devices simultaneously and the 300 K device must be at equilibrium for the 873 K Poisson step to converge.

---

## Key Implementation Notes

- **devsim solves all devices globally.** When a second device is created, every `ds.solve()` call iterates over all registered devices together. Convergence criteria (`absolute_error`, `relative_error`) must be satisfied across all equations in all devices simultaneously. Both solve steps use `absolute_error=1e10` so that convergence is governed purely by `relative_error=1e-10`.
- **Temperature-dependent $n_i$** is computed via the Varshni bandgap model. The 300 K device uses `ni = 1e10 cm⁻³` (devsim default) for consistency with standard room-temperature theory.
- **Mobility scaling:** $\mu \propto T^{-2.3}$, giving $\mu_n \approx 60\ \text{cm}^2/\text{Vs}$ and $\mu_p \approx 30\ \text{cm}^2/\text{Vs}$ at 873 K.
- **Breakdown** is not directly simulated (no impact ionisation model). $V_{BD}$ is estimated by extrapolating the simulated peak electric field to the Sze critical field.

