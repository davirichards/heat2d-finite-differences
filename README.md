## 2D Heat Equation Solver — Finite Differences

Numerical solution of the **2D steady-state heat equation** with variable
conductivity, implemented from scratch using the finite difference method in Python.

## Problem

Solves the elliptic PDE on the unit square [0,1]²:
-∇·(κ(x,y) ∇T) = 0

with boundary conditions:
- **Left (x=0):** Dirichlet — T = 500.15 K (hot wall)
- **Right (x=1):** Dirichlet — T = 293.15 K (cold wall)
- **Top/Bottom:** Neumann — ∂T/∂y = 0 (insulated walls)

## Method

A **second-order central finite difference** scheme discretises the domain
on a uniform N×N grid. The resulting sparse linear system **AT = f** is
assembled and solved directly with `numpy.linalg.solve`.

**Neumann boundary conditions** are handled via the **ghost-point technique**:
extra rows are added above and below the grid so that the zero-flux condition
can be imposed symmetrically without reducing accuracy.

## Conductivity profiles tested

| Profile | Description |
|:---|:---|
| κ1 | Uniform — homogeneous material (κ = 410 W/m·K) |
| κ2 | Discontinuous jump at x = 0.5 — two-material slab |
| κ3 | Circular high-conductivity inclusion (κ = 410) in low-conductivity medium (κ = 0.1) |

## Tech stack

`Python` `numpy` `matplotlib`

## Output

Side-by-side heatmaps of the temperature field for all three conductivity
profiles, showing how material heterogeneity distorts the thermal gradient.
