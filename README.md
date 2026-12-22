# 2D Stress & Strain Rosette Analyzer

An interactive, client-side web application for **EMT 5203: Experimental Stress Analysis** supporting two-dimensional stress transformation, interactive Mohr's circle visualization, rotated stress element rendering, and rectangular/delta strain rosette analysis.

- **Live Application:** `[https://lakilau.github.io/emt-5203-stress-strain-analyzer/](https://your-username.github.io/emt-5203-stress-strain-analyzer/)`

## Features

- **2D Stress Analysis:** Computes principal stresses and directions, maximum in-plane shear stress, absolute maximum shear stress, von Mises equivalent stress, and transformed stresses on any arbitrary plane $`\theta`$.
- **Interactive Graphics:** Draggable Mohr's circle (real-time plane rotation), synchronized rotated stress element, strain rosette schematic with principal axes, and Mohr's circle of strain.
- **Strain Rosette Analysis:** Supports **Rectangular ($`0^\circ, 45^\circ, 90^\circ`$)** and **Delta ($`0^\circ, 60^\circ, 120^\circ`$)** strain rosettes with customizable Young's modulus ($`E`$) and Poisson's ratio ($`\nu`$).
- **Built-in Validation Suite:** Verifies computed outputs against independent hand calculations.

---

## Sign Conventions & Engineering Assumptions

- **Normal Stress ($`\sigma`$) & Normal Strain ($`\varepsilon`$):** Positive in tension, negative in compression.
- **Shear Stress ($`\tau_{xy}`$) & Engineering Shear Strain ($`\gamma_{xy} = 2\varepsilon_{xy}`$):** Positive when $`\tau_{xy}`$ acts in the $`+y`$ direction on the $`+x`$ face (tending to rotate the element counterclockwise on the $`+x`$ face).
- **Plane Rotation Angle ($`\theta`$):** Measured positive counterclockwise (CCW) from the $`+x`$-axis to the $`+x'`$-axis on the physical stress element. On Mohr's circle, $`+\tau`$ (and $`+\gamma/2`$) is plotted **downward** so that rotating by $`2\theta`$ CCW on the circle corresponds directly to rotating by $`\theta`$ CCW on the physical element.
- **Material & Mechanics Assumptions:**
  - Homogeneous, isotropic, and linearly elastic material (obeys Generalized Hooke's Law).
  - **Plane stress condition:** $`\sigma_z = \tau_{xz} = \tau_{yz} = 0`$ (out-of-plane strain $`\varepsilon_z \neq 0`$ due to Poisson's effect).
  - Small deformations and small strains (linearized strain-displacement relations).

---

## Governing Equations

### 1. Two-Dimensional Stress Transformation

For an arbitrary plane rotated by angle $`\theta`$ (CCW from the $`+x`$-axis):

```math
\sigma_{x'} = \frac{\sigma_x + \sigma_y}{2} + \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) + \tau_{xy}\sin(2\theta)
```

```math
\sigma_{y'} = \frac{\sigma_x + \sigma_y}{2} - \frac{\sigma_x - \sigma_y}{2}\cos(2\theta) - \tau_{xy}\sin(2\theta)
```

```math
\tau_{x'y'} = -\frac{\sigma_x - \sigma_y}{2}\sin(2\theta) + \tau_{xy}\cos(2\theta)
```

### 2. Mohr's Circle, Principal Stresses & Maximum Shear

```math
\sigma_{\text{avg}} = \frac{\sigma_x + \sigma_y}{2}
```

```math
R = \tau_{\max} = \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}
```

```math
\sigma_{1,2} = \sigma_{\text{avg}} \pm R = \frac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}
```

```math
\tan(2\theta_p) = \frac{2\tau_{xy}}{\sigma_x - \sigma_y} \implies \theta_{p1} = \frac{1}{2}\operatorname{atan2}(2\tau_{xy},\, \sigma_x - \sigma_y), \quad \theta_{p2} = \theta_{p1} + 90^\circ
```

```math
\theta_{s1} = \theta_{p1} - 45^\circ, \quad \theta_{s2} = \theta_{p1} + 45^\circ
```

Under plane stress ($`\sigma_3 = 0`$), the absolute maximum shear stress and von Mises equivalent stress are:

```math
\tau_{\text{abs,max}} = \max\left(\frac{|\sigma_1 - \sigma_2|}{2},\, \frac{|\sigma_1|}{2},\, \frac{|\sigma_2|}{2}\right)
```

```math
\sigma_v = \sqrt{\sigma_1^2 - \sigma_1\sigma_2 + \sigma_2^2}
```

### 3. Strain Rosette Analysis

General normal strain along a gauge oriented at angle $`\theta_i`$ from the $`+x`$-axis:

```math
\varepsilon(\theta_i) = \varepsilon_x \cos^2\theta_i + \varepsilon_y \sin^2\theta_i + \gamma_{xy}\sin\theta_i\cos\theta_i
```

#### Rectangular Rosette ($`0^\circ, 45^\circ, 90^\circ`$)

```math
\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \varepsilon_c, \qquad \gamma_{xy} = 2\varepsilon_b - (\varepsilon_a + \varepsilon_c)
```

#### Delta Rosette ($`0^\circ, 60^\circ, 120^\circ`$)

```math
\varepsilon_x = \varepsilon_a, \qquad \varepsilon_y = \frac{2(\varepsilon_b + \varepsilon_c) - \varepsilon_a}{3}, \qquad \gamma_{xy} = \frac{2}{\sqrt{3}}(\varepsilon_b - \varepsilon_c)
```

#### Principal Strains & Directions

```math
\varepsilon_{\text{avg}} = \frac{\varepsilon_x + \varepsilon_y}{2}, \qquad \frac{\gamma_{\max}}{2} = \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}
```

```math
\varepsilon_{1,2} = \frac{\varepsilon_x + \varepsilon_y}{2} \pm \sqrt{\left(\frac{\varepsilon_x - \varepsilon_y}{2}\right)^2 + \left(\frac{\gamma_{xy}}{2}\right)^2}
```

```math
\theta_{p1} = \frac{1}{2}\operatorname{atan2}(\gamma_{xy},\, \varepsilon_x - \varepsilon_y), \qquad \theta_{p2} = \theta_{p1} + 90^\circ
```

#### Plane-Stress Generalized Hooke's Law

With Young's modulus $`E`$, Poisson's ratio $`\nu`$, and shear modulus $`G = \frac{E}{2(1+\nu)}`$:

```math
\sigma_1 = \frac{E}{1 - \nu^2}(\varepsilon_1 + \nu\varepsilon_2), \qquad \sigma_2 = \frac{E}{1 - \nu^2}(\varepsilon_2 + \nu\varepsilon_1)
```

```math
\sigma_x = \frac{E}{1 - \nu^2}(\varepsilon_x + \nu\varepsilon_y), \qquad \sigma_y = \frac{E}{1 - \nu^2}(\varepsilon_y + \nu\varepsilon_x), \qquad \tau_{xy} = \frac{E}{2(1 + \nu)}\gamma_{xy}
```

```math
\varepsilon_z = -\frac{\nu}{1 - \nu}(\varepsilon_x + \varepsilon_y)
```

---

## Validation Against Independent Hand Calculations

Four benchmark scenarios (two 2D stress cases, one rectangular rosette, and one delta rosette) were solved analytically and compared against the web application's computed outputs.

### Case 1: 2D Stress — Biaxial Tension with Positive Shear
- **Inputs:** $`\sigma_x = 80\text{ MPa}`$, $`\sigma_y = 20\text{ MPa}`$, $`\tau_{xy} = 40\text{ MPa}`$, $`\theta = 30^\circ`$

| Parameter | Hand Calculation | Computed (App) | Status |
| :--- | :---: | :---: | :---: |
| $`\sigma_{\text{avg}}`$ (MPa) | 50.00 | 50.00 | PASS |
| $`\tau_{\max}`$ (MPa) | 50.00 | 50.00 | PASS |
| $`\sigma_1`$ (MPa) | 100.00 | 100.00 | PASS |
| $`\sigma_2`$ (MPa) | 0.00 | 0.00 | PASS |
| $`\theta_{p1}`$ (deg) | 26.57° | 26.57° | PASS |
| $`\sigma_{x'}`$ at 30° (MPa) | 99.64 | 99.64 | PASS |
| $`\sigma_{y'}`$ at 30° (MPa) | 0.36 | 0.36 | PASS |
| $`\tau_{x'y'}`$ at 30° (MPa) | -5.98 | -5.98 | PASS |

### Case 2: 2D Stress — Mixed Tension/Compression with Negative Shear
- **Inputs:** $`\sigma_x = -40\text{ MPa}`$, $`\sigma_y = 60\text{ MPa}`$, $`\tau_{xy} = -50\text{ MPa}`$, $`\theta = 45^\circ`$

| Parameter | Hand Calculation | Computed (App) | Status |
| :--- | :---: | :---: | :---: |
| $`\sigma_{\text{avg}}`$ (MPa) | 10.00 | 10.00 | PASS |
| $`\tau_{\max}`$ (MPa) | 70.71 | 70.71 | PASS |
| $`\sigma_1`$ (MPa) | 80.71 | 80.71 | PASS |
| $`\sigma_2`$ (MPa) | -60.71 | -60.71 | PASS |
| $`\theta_{p1}`$ (deg) | -67.50° | -67.50° | PASS |
| $`\sigma_{x'}`$ at 45° (MPa) | -40.00 | -40.00 | PASS |
| $`\sigma_{y'}`$ at 45° (MPa) | 60.00 | 60.00 | PASS |
| $`\tau_{x'y'}`$ at 45° (MPa) | 50.00 | 50.00 | PASS |

### Case 3: Rectangular Strain Rosette ($`0^\circ, 45^\circ, 90^\circ`$) — Structural Steel
- **Inputs:** $`\varepsilon_a = 400\,\mu\varepsilon`$, $`\varepsilon_b = 500\,\mu\varepsilon`$, $`\varepsilon_c = -200\,\mu\varepsilon`$, $`E = 200\text{ GPa}`$, $`\nu = 0.30`$

| Parameter | Hand Calculation | Computed (App) | Status |
| :--- | :---: | :---: | :---: |
| $`\varepsilon_x`$ ($`\mu\varepsilon`$) | 400.00 | 400.00 | PASS |
| $`\varepsilon_y`$ ($`\mu\varepsilon`$) | -200.00 | -200.00 | PASS |
| $`\gamma_{xy}`$ ($`\mu\varepsilon`$) | 800.00 | 800.00 | PASS |
| $`\varepsilon_1`$ ($`\mu\varepsilon`$) | 600.00 | 600.00 | PASS |
| $`\varepsilon_2`$ ($`\mu\varepsilon`$) | -400.00 | -400.00 | PASS |
| $`\theta_{p1}`$ (deg) | 26.57° | 26.57° | PASS |
| $`\sigma_1`$ (MPa) | 105.49 | 105.49 | PASS |
| $`\sigma_2`$ (MPa) | -48.35 | -48.35 | PASS |

### Case 4: Delta Strain Rosette ($`0^\circ, 60^\circ, 120^\circ`$) — Aluminum 6061-T6
- **Inputs:** $`\varepsilon_a = 300\,\mu\varepsilon`$, $`\varepsilon_b = 450\,\mu\varepsilon`$, $`\varepsilon_c = 150\,\mu\varepsilon`$, $`E = 70\text{ GPa}`$, $`\nu = 0.33`$

| Parameter | Hand Calculation | Computed (App) | Status |
| :--- | :---: | :---: | :---: |
| $`\varepsilon_x`$ ($`\mu\varepsilon`$) | 300.00 | 300.00 | PASS |
| $`\varepsilon_y`$ ($`\mu\varepsilon`$) | 300.00 | 300.00 | PASS |
| $`\gamma_{xy}`$ ($`\mu\varepsilon`$) | 346.41 | 346.41 | PASS |
| $`\varepsilon_1`$ ($`\mu\varepsilon`$) | 473.21 | 473.21 | PASS |
| $`\varepsilon_2`$ ($`\mu\varepsilon`$) | 126.79 | 126.79 | PASS |
| $`\theta_{p1}`$ (deg) | 45.00° | 45.00° | PASS |
| $`\sigma_1`$ (MPa) | 40.46 | 40.46 | PASS |
| $`\sigma_2`$ (MPa) | 22.23 | 22.23 | PASS |

---

## Running Locally

This application is a single, self-contained HTML file with no external dependencies or build steps:

1. Clone or download this repository.
2. Double-click `index.html` to launch the application directly in any modern web browser.
