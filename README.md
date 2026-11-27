VQkit v1.5 — VASP and Quantum ESPRESSO Interface Kit
Unified pre- and post-processing with VQViP v1.0 scientific visualization
VQkit is a unified and extensible software framework for preparing, processing, analyzing and visualizing first-principles calculations performed using VASP and Quantum ESPRESSO. It provides a common workflow for both simulation packages, reducing manual file conversion and simplifying computational materials research.
Version 1.5 retains the automatic calculation setup and electronic-structure plotting capabilities introduced in v1.4, extends scientific analysis through the v1.4.5 implementation, and introduces native binary distribution with optional VQViP v1.0 integration.
Website: https://www.vqkit.com  
Downloads: https://github.com/rajkamal3snu/VQkit/releases  
Research article: https://doi.org/10.48550/arXiv.2611.22664
1. Main features
Pre-processing
VASP and Quantum ESPRESSO input generation and cross-code structure conversion.
Crystal structure editing, supercell construction, vacancy creation and atomic substitution.
K-point generation and high-symmetry paths for band-structure calculations.
Automatic preparation of SCF, band, DOS and PDOS calculation inputs.
Structure recovery from supported simulation output files.
Post-processing
Electronic band structure, DOS and orbital-projected DOS analysis.
Fermi-level alignment and customizable scientific plots.
Adsorption energy, charge-density and orbital occupancy analysis.
Bader analysis workflows and quantum capacitance analysis.
AIMD trajectory processing and analysis.
VQViP v1.0 integration (optional)
Interactive atomic structure visualization and editing.
DOS, PDOS and band structure plots with editable axes, ticks, borders, legends and curves.
Charge-density difference, ELF and imported electronic-field visualization.
Bond-aligned orbital representations and coordination polyhedra.
AIMD trajectories, NEB pathways, phonon analysis and scientific figure preparation.
High-resolution rendering through the integrated VQRender (Kathir) engine.
VQViP is installed separately. VQkit can also operate independently in a headless HPC environment. Schematic orbitals should not be interpreted as calculated wavefunctions or direct evidence of chemical bonding.
2. System requirements
Requirement	Specification
Operating system	Linux x86_64
Python	CPython 3.13 (64-bit)
Package manager	pip
Cython or C/C++ compiler	Not required for installation
VQViP graphical environment	Qt-compatible Linux desktop (optional)
These native wheels are specific to Linux x86_64 and CPython 3.13. They are not audited manylinux wheels. Windows, macOS and other Python-version builds are not included in this release.
3. Installation
Download the appropriate wheels from GitHub Releases.
VQkit only
```bash
python --version
python -m pip install --upgrade ./vqkit-1.5-2-cp313-cp313-linux_x86_64.whl
```
Optional VQViP visualization
```bash
python -m pip install --upgrade ./vqvisual-1.0-cp313-cp313-linux_x86_64.whl
```
Pip installs compatible runtime dependencies, including NumPy, SciPy, spglib and seekpath for VQkit. VQViP requires additional graphical and scientific libraries, including PySide6, Matplotlib and scikit-image. Offline installations require matching dependency wheels or an existing environment.
4. Getting started
```bash
python -m vqkit version
python -m vqkit
```
Check VQViP integration and launch the desktop application (if installed):
```bash
python -m vqkit check-vqvip
vqvip
```
For headless Linux/HPC use:
```bash
export VQKIT_HEADLESS=1
vqkit
```
5. Native binary distribution and validation
VQkit v1.5 and VQViP v1.0 are distributed as compiled native extension modules with minimal Python launch/import files. The original implementation source is not included in these wheels. Native compilation reduces straightforward source copying but does not prevent reverse engineering. Existing license rights and third-party notices remain applicable; VQViP retains its MIT license.
A focused regression run of the two native wheels recorded 255 passing tests and four skipped tests. Native Qt GUI interaction, optional GPU export and additional platforms require further validation. Users should verify simulation inputs, pseudopotentials, convergence settings and job-submission parameters before running calculations. VQkit is not a replacement for VASP or Quantum ESPRESSO.
6. Citation
If you use VQkit in your research, please cite:
Anand, R., Kwon, S., & Yun, G. J. (2026). VQkit: A Unified and Extensible Framework for VASP and Quantum ESPRESSO Pre- and Post-Processing. arXiv:2611.22664. https://doi.org/10.48550/arXiv.2611.22664
```bibtex
@misc{anand2026vqkitunifiedextensibleframework,
  title = {VQkit: A Unified and Extensible Framework for VASP and Quantum ESPRESSO Pre- and Post-Processing},
  author = {Rajkamal Anand and Seunghwan Kwon and Gun Jin Yun},
  year = {2026},
  eprint = {2611.22664},
  archivePrefix = {arXiv},
  primaryClass = {cond-mat.mtrl-sci},
  url = {https://arxiv.org/abs/2611.22664}
}
```
7. Documentation and support
Official website: https://www.vqkit.com
GitHub releases: https://github.com/rajkamal3snu/VQkit/releases
Bug reports and feature requests: https://github.com/rajkamal3snu/VQkit/issues
