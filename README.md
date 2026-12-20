# Gravitational Lensing in High-Redshift Quasar Candidates

This repository contains five Python notebooks developed during a research internship at the International Gemini Observatory to investigate the nature of two gravitationally lensed high-redshift quasar candidates, P170+20 and J0109–5424.

The project combines optical and near-infrared spectroscopy, integral field spectroscopy, and high-resolution imaging to evaluate the gravitational lensing hypothesis and characterize the physical properties of both sources.

## 📄 Related Publication

**Mata Sánchez et al. (2026)**  
*To Be Lensed or Not to Be Lensed: On the Nature of the Alleged High-z Lensed Quasars J0109–5424 and P170+20*  
The Astrophysical Journal

[Read the paper](https://doi.org/10.3847/1538-4357/ae9d7e)

---

## 🔭 Project Objectives

- Process and combine multi-instrument astronomical observations.
- Perform spectral normalization, flux calibration, and resampling.
- Evaluate competing physical scenarios through template fitting and statistical model comparison.
- Construct empirical point spread functions (PSFs) for image modeling.
- Extract one-dimensional spectra from integral field spectroscopy data.
- Characterize quasar properties through continuum and emission line fitting.
- Investigate the gravitational lensing hypothesis for both sources.

---

## 📂 Repository Structure

### P170+20 — Spectroscopic and Imaging Analysis

The first three notebooks focus on the analysis of P170+20 using spectroscopic observations from the Large Binocular Telescope (LBT), Gemini Multi-Object Spectrograph (GMOS), and FLAMINGOS-2 (F2), together with Hubble Space Telescope (HST) imaging.

| Notebook | Description |
|----------|-------------|
| [Quasar_P1.ipynb](Quasar_P1.ipynb) | Spectral preprocessing, photometric normalization, resampling, template construction, and preliminary model testing. |
| [Quasar_P2.ipynb](Quasar_P2.ipynb) | Automated template fitting, reduced χ² analysis, statistical model comparison, residual analysis, and diagnostic plots. |
| [Quasar_P3.ipynb](Quasar_P3.ipynb) | HST/ACS image processing, estimation of initial source parameters, reference star selection, PSF construction, and preparation for PSF subtraction with GALFIT. |

**Main result:** The observations favor a chance alignment between a high-redshift quasar and a foreground M dwarf.

### J0109–5424 — JWST Spectral Analysis

The last two notebooks focus on the extraction and analysis of JWST/NIRSpec IFU observations of J0109–5424, complemented by Gemini/GMOS spectroscopy.

| Notebook | Description |
|----------|-------------|
| [Quasar_P4.ipynb](Quasar_P4.ipynb) | JWST/NIRSpec IFU data cube preprocessing, aperture photometry, background subtraction, spectral extraction, unit conversion, and preliminary emission line identification. |
| [Quasar_P5.ipynb](Quasar_P5.ipynb) | Spectral normalization, rebinning, data cleaning, continuum fitting, emission line modeling, physical parameter estimation, and preparation of publication-quality figures. |

The spectral analysis includes:

- Continuum fitting using Sculptor.
- Modeling of the Paβ emission line.
- Measurement of the full width at half maximum (FWHM) and integrated line flux.
- Estimation of the redshift, bolometric luminosity, and black hole mass.
- Modeling of the He I + Paγ complex and measurement of the outflow velocity offset.
- Identification of additional emission lines and the iron forest.

**Main result:** The source was reclassified as an iron low-ionization broad absorption line (FeLoBAL) quasar at z = 2.07, with no evidence for gravitational lensing.

---

## 🛠 Methods & Tools

### Programming Language and Libraries

- Python
- NumPy
- SciPy
- Astropy
- Matplotlib
- Photutils
- Specutils
- Sculptor
- Jupyter Notebook

### Additional Software

- GALFIT

### Methods

- Multi-instrument data integration
- Spectral normalization and flux rescaling
- Spectral resampling and binning
- Template-based model fitting
- Reduced χ² model comparison
- Image processing and empirical PSF construction
- Aperture photometry and background subtraction
- Integral field spectroscopy data analysis
- Continuum and emission line fitting
- Physical parameter estimation
- Scientific visualization and residual analysis

---

## 🔒 Data Availability

The original observational datasets and final publication figures are not included in this repository.

The notebooks are shared to document the scientific analysis workflow, data processing techniques, fitting methodologies, and statistical model evaluation procedures.

Running the notebooks requires access to the original observational data.

The final scientific results and figures are available in the associated publication.

---

## 📌 Project Status

Completed research project developed during a science internship at the International Gemini Observatory (NOIRLab/AURA).

The results have been published in The Astrophysical Journal. Link: https://iopscience.iop.org/article/10.3847/1538-4357/ae9d7e.

---

## 👩‍💻 Author

**Aurora Mata Sánchez** 

Science Intern — International Gemini Observatory (2025)
