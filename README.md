# Beam Deflection & Stress Calculator — MATLAB

![Deflection shape for central point load and uniform load](images/deflection-shape.png)

**One-line summary:** Computes deflection, bending stress, safety factor, and the minimum section height for a simply supported rectangular beam under a central point load and a uniformly distributed load. In the example case the beam is strong enough (SF 6.67) but deflects 1.56 mm against a 0.5 mm limit — **stiffness, not strength, sizes the beam**, and the section height must rise from 20 mm to 29.24 mm (32 mm if either load can occur).

**Tools:** MATLAB (base MATLAB only, no toolboxes) · Live Script report
**Report:** [report.pdf](report.pdf)
**Author:** [His Name], Mechanical Engineering, The Pennsylvania State University

## Problem

Can a 20 mm deep rectangular steel beam carry a central force or a uniform load while staying within 0.5 mm of its unloaded position? Under the central force the safety factor is 6.67, yet the beam bends 1.56 mm. A component with only 0.5 mm clearance could make contact well before yielding. This project evaluates each load separately, checks both strength and deflection, and sizes the section height needed to pass.

## Method

The beam rests on simple supports. Each static load acts separately. The model assumes small deflections, a constant rectangular section, and linear elastic bending (Euler–Bernoulli beam theory). Downward displacement is positive. For a section of width $b$ and height $h$, the second moment of area is $I = bh^3/12$.

| Case | Peak moment $M$ | Midspan deflection |
|:-----|:----------------|:-------------------|
| Central force | $PL/4$ | $PL^3/(48EI)$ |
| Uniform load | $wL^2/8$ | $5wL^4/(384EI)$ |

The extreme-fiber stress is $Mh/(2I)$. The safety factor (SF) is yield strength divided by this stress. A passing design needs SF of at least 2 and deflection at or below the limit. For the central force, the required second moment of area is $I_{req} = PL^3/(48E\delta_{allow})$ and the required height is $h_{req} = (12I_{req}/b)^{1/3}$.

## Inputs & Outputs

| Quantity | MATLAB input | Example value |
|:---------|:-------------|--------------:|
| Span (m) | `L` | 1.0 |
| Central force (N) | `P` | 500 |
| Line load (N/m) | `w` | 1000 |
| Elastic modulus (Pa) | `E` | 200e9 |
| Width (m) | `b` | 0.050 |
| Height (m) | `h` | 0.020 |
| Yield strength (Pa) | `sigma_y` | 250e6 |
| Deflection limit (m) | `delta_allow` | 0.0005 |

Outputs: deflection shape and peak deflection, peak bending stress, safety factor, pass/fail for strength and deflection, minimum height for the deflection limit, and a height-sensitivity sweep — printed as tables and exported as figures.

## Results

| Load | Peak deflection (mm) | Stress (MPa) | SF | Strength | Deflection |
|:-----|---------------------:|-------------:|---:|:---------|:-----------|
| Central | 1.5625 | 37.50 | 6.67 | Pass | Fail |
| Uniform | 1.9531 | 37.50 | 6.67 | Pass | Fail |

Both cases reach 125 N·m at midspan. The uniform load keeps the moment higher over the rest of the span, so the beam bends 25% farther.

For the central force, strength alone requires 10.95 mm. Stiffness sets the minimum at 29.24 mm, where stress is 17.54 MPa and SF is 14.25. The first passing height in the sweep is 30 mm. If either load can occur separately, 30 mm still fails under the uniform load (0.579 mm); that case requires about 31.50 mm, so a 32 mm section (0.477 mm under the uniform load) is the smallest whole-millimetre choice that passes both.

![Deflection and stress versus section height](images/sensitivity-height.png)

| Height (mm) | Central deflection (mm) | Stress (MPa) |
|------------:|------------------------:|-------------:|
| 10 | 12.5000 | 150.00 |
| 15 | 3.7037 | 66.67 |
| 20 | 1.5625 | 37.50 |
| 25 | 0.8000 | 24.00 |
| 30 | 0.4630 | 16.67 |
| 40 | 0.1953 | 9.38 |

Doubling the height divides deflection by eight and stress by four, because deflection scales with $1/h^3$ and stress with $1/h^2$.

## Validation

`test_beam_analysis.m` runs six automated checks against reference values and asserts on failure: three load cases, the design-height sizing, the height sweep, and span scaling. The first three checks also verify zero displacement at the supports and agreement between the deflection-curve peak and the closed-form solution. All six cases pass.

| Case | Deflection (mm) | Stress (MPa) | SF | Max error |
|:-----|----------------:|-------------:|---:|----------:|
| Steel point | 1.5625 / 1.56 | 37.5 / 37.5 | 6.667 / 6.67 | 0.16% |
| Aluminum point | 11.3225 / 11.32 | 62.5 / 62.5 | 3.84 / 3.84 | 0.022% |
| Steel uniform | 1.9531 / 1.95 | 37.5 / 37.5 | 6.667 / 6.67 | 0.16% |

Each pair lists calculation / rounded reference. The aluminum case uses a 1.5 m span, 1000 N central force, 69 GPa modulus, 40 × 30 mm section, and 240 MPa yield strength. The reference formulas and the script use the same beam theory, so the independent check is the hand calculation below.

### Hand check (steel, central force)

With dimensions in mm, $I = 50(20)^3/12 = 33{,}333.33$ mm⁴. The reaction at each end is 250 N. At midspan the moment is $250 \times 500 = 125{,}000$ N·mm, so the stress is $125{,}000 \times 10 / 33{,}333.33 = 37.5$ MPa and the yield margin is $250/37.5 = 6.67$. Using $E = 200{,}000$ N/mm², the displacement is

$$\delta = \frac{500(1000)^3}{48(200000)(33333.33)} = 1.5625\ \text{mm}.$$

## How to Run

1. Open the project folder in MATLAB (base MATLAB R2020a or later; no toolboxes required).
2. Run `test_beam_analysis.m` first — all six cases should print `PASS`. Test inputs are read from `data/example-inputs.csv`; each row contains both loads, evaluated separately.
3. Edit the inputs in Section 1 of `main_beam_calculator.m` and press **Run (F5)** to print the results tables and regenerate both figures in `images/`.
4. Open `beam_report.mlx` for the full Live Script report (text, equations, code, and figures), or read the exported [report.pdf](report.pdf).

## Project Structure

```
beam-deflection-calculator/
  README.md
  main_beam_calculator.m    inputs, results tables, figure export
  beam_analysis.m           calculation function (no plotting)
  test_beam_analysis.m      six validation checks
  beam_report.mlx           Live Script report
  report.pdf                exported report
  images/
    deflection-shape.png
    sensitivity-height.png
  data/
    example-inputs.csv
```

## Limitations & Next Steps

The model omits shear deformation, stress concentrations, fatigue, and buckling, and evaluates the two loads separately rather than combined. A useful follow-up is to compare the midspan deflection with a mesh-converged finite element model using the same supports and loads, and to add cantilever/fixed supports and other cross-sections.
