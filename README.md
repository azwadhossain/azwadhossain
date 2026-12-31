# Beam Deflection & Stress Calculator

MATLAB | 31 December 2026 | Prepared by OpenAI ChatGPT

## Design question

Can a 20 mm deep rectangular steel beam carry a central force or a uniform load while staying within 0.5 mm of its unloaded position? Under the central force the safety factor is 6.67, yet the beam bends 1.56 mm. A component with only 0.5 mm clearance could make contact well before yielding.

## Method

The beam rests on simple supports. Each static load acts separately. The model assumes small deflections, constant rectangular section and linear elastic bending. Downward displacement is positive. For a section of width b and height h, the second moment of area is $I=bh^3/12$.

| Case | Peak moment M | Midspan deflection |
|:-----|:--------------|:-------------------|
| Central force | $PL/4$ | $PL^3/(48EI)$ |
| Uniform load | $wL^2/8$ | $5wL^4/(384EI)$ |

The extreme-fiber stress is $Mh/(2I)$. Divide yield strength by this stress to get the safety factor (SF). A passing design needs SF of at least 2 and deflection at or below the limit. For the central force, $I_{req}=PL^3/(48E\delta_{allow})$ and $h_{req}=(12I_{req}/b)^{1/3}$.

## Example inputs

| Quantity | MATLAB input | SI value |
|:---------|:-------------|---------:|
| Span (m) | L | 1.0 |
| Central force (N) | P | 500 |
| Line load (N/m) | w | 1000 |
| Elastic modulus (Pa) | E | 200e9 |
| Width (m) | b | 0.050 |
| Height (m) | h | 0.020 |
| Yield strength (Pa) | sigma_y | 250e6 |
| Deflection limit (m) | delta_allow | 0.0005 |

## Results at 20 mm

| Load | Peak (mm) | Stress (MPa) | SF | Strength | Deflection |
|:-----|----------:|-------------:|---:|:---------|:-----------|
| Central | 1.5625 | 37.50 | 6.67 | Pass | Fail |
| Uniform | 1.9531 | 37.50 | 6.67 | Pass | Fail |

Both cases reach 125 N m at midspan. The uniform load keeps the moment higher over the rest of the span, so the beam bends 25% farther.


## How section height affects the design

![Both loads produce maximum displacement at midspan.](images/deflection-shape.png)

For the central force, strength alone requires 10.95 mm. Stiffness sets the minimum at 29.24018 mm, where stress is 17.54 MPa and SF is 14.25. Rounding down to 29.2 mm would slightly exceed the limit. The first passing height in the sweep is 30 mm.

![Doubling the height divides deflection by eight and stress by four.](images/sensitivity-height.png)

| Height (mm) | Central deflection (mm) | Stress (MPa) |
|------------:|------------------------:|-------------:|
| 10 | 12.5000 | 150.00 |
| 15 | 3.7037 | 66.67 |
| 20 | 1.5625 | 37.50 |
| 25 | 0.8000 | 24.00 |
| 30 | 0.4630 | 16.67 |
| 40 | 0.1953 | 9.38 |

If either load can occur separately, 30 mm still fails under the uniform load (0.579 mm). That case requires about 31.50 mm. A 32 mm section gives 0.477 mm under the uniform load.


## Validation

The table compares calculated peaks with the rounded project references. Each pair lists calculation / reference. The last column gives the largest absolute percentage difference across the three quantities.

| Case | Deflection (mm) | Stress (MPa) | SF | Max error |
|:-----|----------------:|-------------:|---:|----------:|
| Steel point | 1.5625 / 1.56 | 37.5 / 37.5 | 6.667 / 6.67 | 0.16% |
| Aluminum point | 11.3225 / 11.32 | 62.5 / 62.5 | 3.84 / 3.84 | 0.022% |
| Steel uniform | 1.9531 / 1.95 | 37.5 / 37.5 | 6.667 / 6.67 | 0.16% |

The aluminum case uses a 1.5 m span, 1000 N central force, 69 GPa modulus, 40 by 30 mm section and 240 MPa yield strength. Both steel cases use the example inputs.

### Hand check for steel

With dimensions in mm, $I=50(20)^3/12=33333.33$ mm$^4$. The reaction at each end is 250 N. At midspan the moment is $250(500)=125000$ N mm, so the stress is $125000(10)/33333.33=37.5$ MPa. The yield margin is $250/37.5=6.67$.

Using $E=200000$ N/mm$^2$, the displacement is

$$\delta=\frac{500(1000)^3}{48(200000)(33333.33)}=1.5625\text{ mm}.$$

For an extra check, halving the span to 0.5 m divides this result by eight, giving 0.1953125 mm. Spans of 1.25 and 2 m give 3.05176 and 12.50 mm.

### What was checked

The reference formulas and script use the same theory. Independent numerical integration of curvature M/(EI) at 10,001 stations in Python reproduced all three peak deflections within 0.001%. The included figures and PDF were generated outside MATLAB. The MATLAB tests have not been run. The 40 mm test uses 0.1953125 mm because rounding to 0.20 mm introduces more than 1% error.

## Limitations and next steps

The model omits shear displacement, stress concentrations, fatigue and buckling. A useful follow-up would compare the midspan displacement with a mesh-converged finite element model using the same supports.

## How to run

Open the extracted folder in base MATLAB R2020a or later. Run `test_beam_analysis.m` first. Edit Section 1 of `main_beam_calculator.m` and press F5 to print tables and regenerate both figures. The CSV supplies test inputs. Each row contains both loads, evaluated separately.

[Read the example report](report.pdf). To create a native Live Script, open beam_report.m in MATLAB and choose Save As, MATLAB Live Code (*.mlx). Run it before exporting to PDF. The example discussion applies to the supplied inputs.
