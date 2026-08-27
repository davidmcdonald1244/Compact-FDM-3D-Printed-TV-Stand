# Compact 3D-Printed TV Stand

A compact TV stand designed in **Autodesk Fusion 360** for a space-constrained tabletop and optimized through **FDM slicer analysis**.

## Project overview

I needed a smaller-form-factor TV stand for a limited tabletop area and could not find a commercially available option that fit the space. I designed my own stand in Fusion 360 and used the project to practice CAD, prototyping, and design for additive manufacturing.

The first iteration used hexagonal cutouts intended to reduce weight and material while maintaining stability. After slicing the model, I found that the extra perimeter geometry actually increased filament consumption and print time compared with a simpler body using normal slicer infill.

I redesigned the stand without the hexagonal cutouts and compared the slicer results.

## Results

| Metric | Iteration 1: Hexagonal | Iteration 2: Solid + Infill | Improvement |
|---|---:|---:|---:|
| Filament | 508.71 g | 331.57 g | **−177.14 g (34.8%)** |
| Filament length | 170.56 m | 111.17 m | **−59.39 m (34.8%)** |
| Extruded volume | 410,252.26 mm³ | 267,395.32 mm³ | **−142,856.94 mm³ (34.8%)** |
| Estimated cost | $10.17 | $6.63 | **−$3.54 (34.8%)** |
| Estimated print time | 2d 17h 47m | 1d 9h 42m | **−1d 8h 05m (48.8%)** |

**Overall model envelope:** 182.92 × 190.30 × 134.40 mm

## Iteration 1

![First iteration with hexagonal cutouts](assets/iteration-1-hex-front.png)

The original design used repeating hexagonal openings as a lightweighting feature. Although the geometry removed visible material from the CAD model, the slicer generated many additional walls/perimeters around the openings.

## Iteration 2

![Final solid-wall iteration](assets/iteration-2-solid-front.png)

The second iteration removed the hexagonal openings and relied on the slicer's internal infill strategy. This simplified the toolpath and produced a much more manufacturing-efficient design.

## What I learned

- CAD volume alone does not determine FDM manufacturing efficiency.
- Repeated openings can increase wall/perimeter count and toolpath complexity.
- Slicer estimates are useful engineering feedback, not just a final pre-print step.
- Iterating from measured manufacturing data can produce large improvements with simpler geometry.
- The redesign reduced estimated print time by **48.8%** and filament usage by **34.8%**.

## Tools

- Autodesk Fusion 360
- FDM 3D printing
- Slicer-based print-time and material analysis

## Project files

- `index.html` — GitHub Pages project page
- `assets/` — design and slicer screenshots
- `data/print_metrics.csv` — collected comparison data
- `data/project_metrics.json` — structured project metrics

## GitHub Pages

This repository is ready to publish as a static GitHub Pages site from the repository root.
