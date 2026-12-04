# Quality, campaign 2026-12-placement

Measured with `scripts/quality.py` on each routed board; `human` is the upstream design. A dash: not measured (no board, or nothing of that kind on it).

## High-speed track over a ground plane (% of length)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | — | — | — | — | — | — | — | — |
| rp2040-minimal | 98.7% | 91.3% | 90.3% | 0.0% | 0.6% | 0.4% | — | 81.8% |
| pico-vga | 87.5% | 0.0% | 0.0% | 0.7% | 0.7% | 0.7% | 0.7% | 97.7% |
| cm5io | 97.2% | 66.4% | 68.6% | 0.4% | no board | — | 1.6% | 97.2% |
| rk3328-som-evb | 77.6% | 60.3% | 53.3% | 1.0% | 1.2% | 0.7% | 0.7% | 94.4% |
| scalenode-cm4 | 74.2% | 55.3% | 47.6% | 1.5% | no board | 1.5% | 1.4% | 95.2% |
| stmp157-som-evb | 47.6% | 47.4% | 52.2% | 1.6% | no board | — | 0.0% | 90.0% |
| imx8mp-som-evb | 56.0% | 38.2% | 37.6% | 0.6% | no board | 1.3% | 0.0% | 93.2% |

## High-speed track over any plane (% of length)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | — | — | — | — | — | — | — | — |
| rp2040-minimal | 98.7% | 91.3% | 90.3% | 0.0% | 0.6% | 0.4% | — | 84.3% |
| pico-vga | 87.5% | 94.9% | 94.9% | 0.7% | 0.7% | 0.7% | 0.7% | 97.7% |
| cm5io | 97.2% | 66.4% | 68.6% | 0.4% | no board | — | 1.6% | 97.2% |
| rk3328-som-evb | 90.1% | 90.1% | 92.3% | 1.0% | 1.2% | 0.7% | 0.7% | 94.4% |
| scalenode-cm4 | 90.2% | 88.4% | 88.0% | 1.5% | no board | 1.5% | 1.4% | 95.2% |
| stmp157-som-evb | 92.5% | 87.1% | 84.5% | 1.6% | no board | — | 0.0% | 90.0% |
| imx8mp-som-evb | 92.8% | 81.7% | 86.8% | 0.6% | no board | 1.3% | 0.0% | 93.2% |

## High-speed vias with a ground via within 1.5 mm (%)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | — | — | — | — | — | — | — | — |
| rp2040-minimal | — | — | — | — | 0.0% | 0.0% | — | 83.3% |
| pico-vga | — | — | — | 0.0% | — | 0.0% | — | — |
| cm5io | 100.0% | 43.1% | 53.9% | 16.4% | no board | — | 0.0% | 92.9% |
| rk3328-som-evb | 16.7% | 60.4% | 63.0% | 4.1% | 0.0% | 15.0% | 0.0% | 70.6% |
| scalenode-cm4 | 43.1% | 54.8% | 62.5% | 6.1% | no board | 12.2% | 0.0% | 83.7% |
| stmp157-som-evb | 6.7% | 47.7% | 55.6% | 6.9% | no board | — | 0.0% | 61.4% |
| imx8mp-som-evb | 9.8% | 39.6% | 43.6% | 6.2% | no board | 7.1% | 0.0% | 78.2% |

## Differential pairs: median length mismatch (mm)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | — | — | — | — | — | — | — | — |
| rp2040-minimal | 0.104 | 0.003 | 0.003 | 0.14 | 0.151 | 0.104 | — | 0.095 |
| pico-vga | — | — | — | — | — | — | — | — |
| cm5io | 0.04 | 0.0 | 0.013 | 1.824 | no board | — | — | 0.494 |
| rk3328-som-evb | 0.0 | 0.268 | 0.058 | 0.617 | 3.302 | 1.21 | 3.372 | 0.166 |
| scalenode-cm4 | 0.018 | 0.0 | 0.084 | 1.477 | no board | 3.106 | 3.917 | 0.134 |
| stmp157-som-evb | 0.0 | 0.025 | 0.29 | 1.36 | no board | — | 4.203 | 0.788 |
| imx8mp-som-evb | 0.0 | 0.026 | 0.036 | 1.678 | no board | 2.014 | 0.896 | 0.228 |

## Differential pairs: median share routed side by side (%)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | — | — | — | — | — | — | — | — |
| rp2040-minimal | 100.0% | 100.0% | 100.0% | 4.3% | 0.0% | 0.0% | — | 98.9% |
| pico-vga | — | — | — | — | — | — | — | — |
| cm5io | 92.8% | 60.55% | 72.4% | 0.3% | no board | — | — | 22.3% |
| rk3328-som-evb | 87.1% | 35.7% | 47.7% | 5.7% | 14.5% | 9.9% | 0.0% | 77.9% |
| scalenode-cm4 | 94.5% | 26.0% | 29.7% | 4.1% | no board | 4.1% | 0.7% | 67.3% |
| stmp157-som-evb | 82.1% | 5.15% | 7.4% | 2.1% | no board | — | 35.5% | 39.75% |
| imx8mp-som-evb | 84.4% | 19.6% | 27.3% | 9.0% | no board | 6.6% | 7.0% | 60.4% |

## Decoupling: median track path, capacitor to pin (mm)

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | 35.12 | 21.36 | 21.36 | 17.25 | 35.0 | 17.25 | 17.25 | — |
| rp2040-minimal | 2.595 | 3.455 | 5.02 | 3.06 | 3.9 | 3.15 | 8.61 | 2.46 |
| pico-vga | 4.07 | 5.56 | 6.11 | 5.89 | 5.23 | 5.89 | 14.2 | 5.52 |
| cm5io | 4.18 | 4.305 | 54.06 | 5.63 | no board | — | — | 1.92 |
| rk3328-som-evb | 4.38 | 12.55 | 3.75 | 4.43 | 4.17 | 5.89 | — | 1.45 |
| scalenode-cm4 | 1.86 | 6.75 | 5.41 | 5.3 | no board | 7.015 | — | 1.34 |
| stmp157-som-evb | 4.58 | 7.88 | 9.89 | 5.39 | no board | — | 84.39 | 3.53 |
| imx8mp-som-evb | 2.7 | 2.62 | 2.62 | 1.795 | no board | 3.19 | 35.7 | 1.45 |

## Decoupling: median vias on that path

| Board | human | koppar | koppar_filled | tracemaker | freerouting | tscircuit | krt | zap |
|---|---|---|---|---|---|---|---|---|
| pic-programmer | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — |
| rp2040-minimal | 0.0 | 0.0 | 0.0 | 0 | 0 | 0 | 0 | 0.0 |
| pico-vga | 0.0 | 0 | 0.0 | 0 | 0.0 | 0 | 0.0 | 0 |
| cm5io | 0 | 0.0 | 2 | 1 | no board | — | — | 0.0 |
| rk3328-som-evb | 0 | 1.0 | 0 | 0 | 0 | 0.0 | — | 0 |
| scalenode-cm4 | 0.0 | 0 | 0 | 0.0 | no board | 0.5 | — | 0.0 |
| stmp157-som-evb | 0.0 | 0.0 | 2 | 0.0 | no board | — | 4 | 0.0 |
| imx8mp-som-evb | 0 | 0.0 | 0.0 | 0.0 | no board | 0.0 | 0 | 0 |
