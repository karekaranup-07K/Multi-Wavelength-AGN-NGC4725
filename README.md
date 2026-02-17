# AGN Detection in NGC 4725 Galaxy using Multi-Wavelength Analysis

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Overview
This repository contains the code and documentation for the MSc thesis project titled **"AGN Detection in NGC 4725 Galaxy using Multi-Wavelength Analysis"** by Anup Shailesh Karekar. The work investigates the presence of Active Galactic Nuclei (AGN) in the barred spiral galaxy NGC 4725 (classified as a Seyfert/LINER galaxy, ~40 million light-years away) using a multi-wavelength approach.

Active Galactic Nuclei (AGN) are powered by accreting supermassive black holes (SMBHs) and emit across the electromagnetic spectrum. This study analyzes X-ray data from XMM-Newton, optical and near-infrared data from the Hubble Space Telescope (HST) to identify AGN candidates through photometric source detection, astrometric cross-matching, X-ray hardness ratios, and optical/infrared color analysis.

Key findings: 27 common sources identified across bands, with evidence of a central compact X-ray source suggesting possible AGN activity. However, spectroscopic confirmation is recommended.

**Keywords**: Active Galactic Nuclei, NGC 4725, X-ray Astronomy, Multi-Wavelength Analysis, Cross-Matching, Astrophysics.

### Author and Affiliations
- **Author**: Mr. Anup Shailesh Karekar (MSc.)
- **Department**: Department of Physics, Institute of Science, Mumbai, India
- **Supervisors**: Dr. S. Kulkarni (Assistant Professor, Institute of Science, Mumbai) and Gayati Vijaywardhiya (Research Guide, Indian Institute of Space Science and Technology, Thiruvananthapuram)
- **Year**: 2020-2022

This work was certified as original and not submitted elsewhere.

## Installation
This project uses Python for data analysis. Clone the repository and set up a virtual environment:

```bash
git clone https://github.com/yourusername/agn-detection-ngc4725.git
cd agn-detection-ngc4725
python -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
pip install -r requirements.txt
```

## Requirements
The analysis relies on the following Python libraries (listed in requirements.txt):

- astropy (for FITS file handling, WCS transformations, and astronomy utilities)
- photutils (for DAOStarFinder source detection)
- numpy (for numerical computations)
- scipy (for statistical analysis)
- matplotlib (for plotting hardness ratios, color-color diagrams, and SEDs)
- pandas (for data manipulation and cross-matching)

## Methodology
### Data Acquisition
- X-ray: XMM-Newton soft X-ray bands (0.3-2 keV and 2-10 keV).
- Optical: HST imaging.
- Infrared: HST near-infrared imaging.

## Source Detection
Used DAOStarFinder for extracting sources in each band.

## Astrometric Cross-Matching
- Transformed coordinates using WCS.
- Matched sources within 15 arcsec radius, filtering by flux, nuclear proximity, and counterparts.

## Analysis
- Hardness Ratio (HR): HR = (H - S)/(H + S), where H = hard band (2-10 keV), S = soft band (0.3-2 keV). Positive HR indicates AGN-like absorption.
- Optical/IR Colors: Color-color diagrams (e.g., B-V vs. J-K) and Spectral Energy Distributions (SEDs) to identify power-law spectra and IR excess.
- AGN Criteria: High luminosity (>10³⁹ erg/s), positive HR, matching AGN templates.

## Results
- Detected ~40 X-ray, ~80 optical, ~50 infrared sources.
- 27 cross-matched sources, clustered near the nucleus.
- Hardness ratios show AGN signatures (positive values for absorption).
- Optical/IR analysis reveals IR excess and power-law SEDs consistent with AGN.
- Final AGN candidates: Subset of 27, including a central source, compared to catalogs like Chandra/XMM AGN surveys.

## Interpretation: Suggests weak AGN activity in NGC 4725's center, aligning with its LINER classification.

## Limitations
- Relies on photometry; lacks spectroscopic data for emission line diagnostics (e.g., [OIII]/Hβ).
- Spatial resolution limits (e.g., XMM-Newton vs. Chandra).
- Potential contamination from X-ray binaries or star-forming regions.
- Biases toward luminous sources; may miss low-luminosity AGN.

## Future Work
- Spectroscopic verification (e.g., using JWST or ground-based telescopes).
- X-ray variability analysis for confirmation.
- Radio observations (e.g., VLA) to detect jets.
- Expand to broader LINER galaxy surveys.

## References
- Thesis references (partial list from Chapter 6):
  - Antonucci, R. (1993). Unified models for active galactic nuclei and quasars.
  - Ho, L. C. (2008). Nuclear activity in nearby galaxies.
  - Stern, D., et al. (2005). Mid-infrared selection of active galaxies.
  - Assef, R. J., et al. (2010). The mid-IR properties of type 1 AGNs.
  -  full list in the thesis PDF (available in repo as MSc_Thesis.pdf).


For a complete list, refer to the thesis document.
## License
This project is licensed under the MIT License - see the LICENSE file for details.
Contact: For questions, reach out via GitHub issues or email (anup.karekar@example.com).
