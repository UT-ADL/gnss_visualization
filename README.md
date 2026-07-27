# GNSS position fix — interactive visualization

An interactive 2-D illustration of how a GNSS receiver computes its position by least squares.

**Live: https://adl.cs.ut.ee/gnss_visualization/**

Satellites broadcast their position and the time they sent their signal. The receiver has no
synchronized clock, so the reception time `t` is a fourth unknown alongside `x` and `y` (three
unknowns in this 2-D version). With three or more satellites the system can be solved by
minimizing the sum of squared residuals.

## What you can do

- **Drag** satellites and the receiver around the sky to change the geometry.
- **Satellites in view** (2–6) — below three, the problem is underdetermined and no fix is possible.
- **Range error** per satellite (±130 ns ≈ ±39 m) — inject a clock/ranging error and watch the fix move.

## The point of the demo

Position error and the least-squares residual Σv² are shown side by side, because they are not the
same thing:

- With **exactly 3** satellites the residuals are driven to zero no matter how wrong the ranges are.
  A perfect fit is not an accurate fit.
- With **4+** satellites the geometry is overdetermined, Σv² becomes nonzero, and the residual
  finally carries information about measurement error.
- Poor geometry (satellites clustered together) inflates position error even when the residual is small.

## Implementation

A single self-contained `index.html` — no build step, no dependencies. Open the file directly or
serve the directory.

The solver is Levenberg–Marquardt over `(x, y, T)`, where `T = c·t` is carried in meters so all
three unknowns share the same units. It runs from six starting points and keeps the lowest-cost
solution that is physically plausible — below the constellation, with all pseudoranges positive —
which rejects the mirror solution reflected above the satellites. Pixels are meters and
`c = 299.792458` m/µs, so the scene is roughly 680 m across and ranges are around 250 m.
