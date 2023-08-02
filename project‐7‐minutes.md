# Project-7 minutes

## Location
* [Big Blue Button](https://webconf.fz-juelich.de/b/koh-oot-ceg-iyb)
* ZOOM

## 2023-08-01

* Raw data (CT/MRT)
  - ANN: tract major/all/selected blood vessels
  - Filter to smoothen vessel surfaces
  - CFD appropriate geometries

* End points capturing
  - Gaussian filter + foorprint size control
  - Toolkits `skimage.morphology`, `skimage.filters`

* Boundary condition
  - Outflow BC: constant pressure, fixed volume flow rate
  - Still open questions <- need to study

* TODO
  - Workflow using `meshcut` (cross-section at end points)

## 2023-07-25

* Geometry manipulation
  - paraview macro
  - skeletonize + thredhold

* code interpreter <- chatGPT

* geometry extraction (AI usage)
  cf. outer boundary extraction algorithm

* FEniCSx usage should be automatic
  - from STL to HDF5/xdmf
  - Python venv
  - SLURM script


## 2023-07-18

* Test cases: NRRD files (segmentation data)

* Surface generation: `Pyvis-nrrd-smoothing-1.py`

* End-points detection: Python module __skeletonize_3d__ `Vessel-skeleton-graph-ends.py`