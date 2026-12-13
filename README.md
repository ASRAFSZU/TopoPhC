 <div align="center">

<img src="TopoPhC_logo.png" width="220">

# TopoPhC

### Topological Photonic Crystal Analyzer

Standalone scientific freeware for computational topological photonics.

![Version](https://img.shields.io/badge/Version-1.0-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-0078D6)
![License](https://img.shields.io/badge/License-Freeware-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25149486.svg)](https://doi.org/10.5281/zenodo.25149486)
![Polarization](https://img.shields.io/badge/Polarization-TE-orange)
![MATLAB](https://img.shields.io/badge/MATLAB-Not_Required-brightgreen)

</div>

## Overview

TopoPhC is a standalone scientific computing application designed to calculate and visualize the topological properties of two-dimensional photonic crystals using electromagnetic eigenfield data exported from COMSOL Multiphysics.

The software provides a graphical user interface that enables researchers and students to perform topological invariant calculations without programming knowledge or a MATLAB license.

## Key Features

- Photonic band structure visualization
- Berry curvature calculation
- Normalized and physical Berry curvature
- Berry flux visualization
- Global Chern number calculation
- Valley Chern number calculation
- Single-band and multiband Wilson loops
- Wilson-loop eigenphase and determinant analysis
- Automatic band degeneracy detection
- Reciprocal-space convergence analysis
- Large COMSOL TXT file processing
- MATLAB MAT-file support
- Publication-quality figure export
- Project saving and loading

## Downloads

| File | Description |
|---|---|
| [Windows installer](https://github.com/ASRAFSZU/TopoPhC/releases) | Standalone application |
| [User manual](TopoPhC_User_Manual.pdf) | Detailed installation and operation guide |
| [Benchmark dataset](https://github.com/ASRAFSZU/TopoPhC/releases) | 49 × 49 reciprocal-space dataset |

## System Requirements

- Compatible 64-bit Windows operating system
- Compatible MATLAB Runtime (free)
- Internet connection for initial Runtime installation
- Sufficient RAM and storage for large eigenfield datasets

MATLAB and COMSOL licenses are not required to operate TopoPhC using previously exported eigenfield data.

## Installation

1. Download TopoPhC_Installer.exe from Releases.
2. Run the installer.
3. Install MATLAB Runtime when prompted.
4. Launch TopoPhC from Windows.
5. Load the supplied benchmark dataset or import COMSOL eigenfield data.

## Computational Workflow

COMSOL eigenfrequency simulation  
↓  
Eigenfield data export  
↓  
TopoPhC data processing  
↓  
Topological invariant calculation  
↓  
Visualization and scientific analysis

## Supported Physical Systems

The current release supports:

- Two-dimensional photonic crystals
- Triangular Bravais lattices
- TE polarization (out-of-plane magnetic field)
- Linear, lossless and nondispersive dielectric materials
- Nonmagnetic media
- Single-band and composite-band topology

## Benchmark Validation

The software has been tested using a triangular-lattice photonic crystal with a 49 × 49 reciprocal-space sampling grid and six photonic bands.

Representative results for Band 2:

| Quantity | Result |
|---|---:|
| Global Chern number | Approximately 0 |
| K valley Chern number | -0.424584 |
| K' valley Chern number | +0.424605 |

The benchmark demonstrates opposite valley contributions and a vanishing global Chern number, consistent with time-reversal symmetry.

## Scientific Reference

M. Blanco de Paz et al., "Tutorial: Computing Topological Invariants in 2D Photonic Crystals," Advanced Quantum Technologies, 3, 1900117 (2020).

https://doi.org/10.1002/qute.201900117

## Citation

If you use TopoPhC in your research, please cite:

Asrafali, B. (2026). *TopoPhC: Topological Photonic Crystal Analyzer* (Version 1.0.0) [Computer software]. Zenodo.

https://doi.org/10.5281/zenodo.25149486

### BibTeX

```bibtex
@software{asrafali2026topophc,
  author    = {Asrafali, Barkathulla},
  title     = {TopoPhC: Topological Photonic Crystal Analyzer},
  year      = {2026},
  version   = {1.0.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25149486},
  url       = {https://doi.org/10.5281/zenodo.25149486}
}
```


## Developer

**Dr. Barkathulla Asrafali**

Shenzhen University, Shenzhen, China.

## License

TopoPhC is distributed as scientific freeware under the terms provided in LICENSE.txt.

The source code is not publicly distributed.

## Disclaimer

TopoPhC is a research software application. Users are responsible for validating numerical convergence, physical assumptions and calculated topological quantities before using the results in scientific publications.
