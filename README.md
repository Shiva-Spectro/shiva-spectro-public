# Shiva Spectro

**Shiva - SpectrograpHy Instrumentation Visual Analysis** is a desktop program for amateur astronomical
spectrography. It takes you from the raw images of a spectrograph to a calibrated, corrected and analysed
spectrum, with methods of professional grade.

This repository is the public area: compiled versions, documentation and change log. The source code is kept
in a private repository.

## What Shiva does

- **Calibrate**: loads target, dark, flat and lamp images, stacks them (hot-pixel interpolation, sigma clipping,
  cosmic-ray rejection), follows the spectrum trace, extracts the 1D spectrum and calibrates its wavelength scale
  on a lamp, on known lines, or - for nebular spectra - directly on emission lines (Nebular Lines Calibration
  mode). A dedicated **eShel** mode handles multi-order echelle spectrographs end to end: order detection, trace
  and optimal (Horne) extraction across all orders, slit-tilt measurement, a shared dispersion model, automatic
  line identification, blaze correction and order splicing.
- **Reduce**: instrumental response from a MILES reference star (or a Pickles template) - computed once and
  reloaded afterwards -, optional telluric correction, dereddening (CCM89) with E(B-V) taken from the CSFD dust
  map or from the Balmer decrement.
- **Calculate**: sums, differences and ratios of two spectra or of a spectrum and a continuum; cutting,
  resampling onto a regular wavelength grid, smoothing (Savitzky-Golay, Gaussian or median filter) and
  normalisation; a manual patch tool for local corrections, shared with Calibrate.
- **Analyse**: display of several spectra, continua and peaks, line identification, wavelength differences and
  FWHM, line series. The Analyse menu has three entries - *Stars & NP*, *Galaxies & SN*, *Solar Bodies* - each
  showing only the tools for that kind of object.
  - *Stars*: spectral classification against the MILES and Pickles reference libraries, combining continuum
    shape, line equivalent widths and molecular band strength (validated by a leave-one-out test on the 887
    MILES reference stars: about 80% exact spectral class, 21% exact subtype).
  - *Redshift*: automatic (Auto Z) or manual (Manual Z) redshift measurement from emission or absorption lines
    (galaxies, quasars, nebulae), published redshifts around the target from NED, SIMBAD and VizieR (Query Z),
    and a Redshift/De-redshift frame to shift a spectrum back to rest wavelength.
  - *Radial velocity*: measurement by cross-correlation against a MILES reference star or a curated
    radial-velocity standard star, with matches grouped by agreement cluster.
  - *Supernovae*: type, age and redshift with three methods - SNID (after Blondin & Tonry 2007), SNID-SAGE
    (Stoppa 2025) against a bank of about 6400 reference spectra, with an automatic scan of the spectrum's
    edges, and NGSF (Goldwasser, Yaron et al.), a supernova + host galaxy + reddening fit.
  - *Exports*: BeSS-format 1D FITS (with the BeSS rules checked) and TNS classification-report packages.
  - *Small solar system bodies*: comet band strengths (C2, CN, C3, NH2) and asteroid reflectance/taxonomic
    diagnostics, using ephemerides fetched from JPL Horizons.
  - *Planetary nebulae*: diagnostics of excitation class, electron temperature and density.
- **Simbad** and **Star Reference** menus: look up the current object in SIMBAD; search the MILES reference
  stars near it or with the closest spectral type (Miles), and find Gaia DR3 solar twins observable at the same
  airmass as an asteroid, for reflectance spectra (Solar Analog, catalogue of Taniguchi et al. 2026).

## Download and installation

Compiled versions are published as **Releases** of this repository (see the *Releases* page, current version
2.4.0):

- `Shiva_V2.4.0_Windows.zip`: unzip, then run `Shiva\Shiva.exe`.
- `Shiva_V2.4.0_Linux.tar.gz`: unpack, then run `Shiva/Shiva`. The Linux build needs a glibc at least as recent as the one it was built with (the file `REQUIRES_GLIBC.txt` in the archive gives the number; check yours with `ldd --version`). On an older system, run Shiva from the Python source (`python Shiva_Spectro_V2.4.0.py`).

Each archive holds the program, the reference libraries and databases (`_Libraries`: MILES,
Pickles, CSFD dust map, solar spectrum) and the settings file `shiva_config.ini`. No installation of Python is
needed. Keep the folder structure as it is.

`shiva_config.ini` is optional and can be edited with a text editor: default working directory, hiding of the
Pickles frame in Reduce, wavelength limits, Calibrate defaults, telluric bands, folder of the reference
libraries, default radius of the MILES search, NGSF template bank, observing site.

## Documentation

- `doc/Shiva_Guide_utilisateur_2_4_0.docx`: user guide (in French); `doc/Shiva_Guide_User_2_4_0_EN.docx`: the same guide in English.
- `doc/Shiva_Documentation_Dereddening_EN.docx`: documentation of the dereddening method (English); French version: `doc/Shiva_Documentation_Dereddening.docx`.
- `doc/Shiva_Documentation_Planetary_Nebulae_EN.docx`: documentation of the planetary nebula analysis (English); French version: `doc/Shiva_Documentation_Nebuleuses_Planetaires.docx`.
- `doc/Shiva_Documentation_Analyse_Star_EN.docx`: documentation of the stellar classification method and its validation (English); French version: `doc/Shiva_Documentation_Analyse_Star.docx`.
- `doc/Shiva_Documentation_Supernovae_EN.docx`: documentation of the supernova typing methods, SNID and SNID-SAGE (English); French version: `doc/Shiva_Documentation_Supernovae.docx`.
- `RELEASES.txt`: change log of all public versions.

## Credits and data

SIMBAD and the CDS services (Strasbourg), the MILES library (Sanchez-Blazquez et al. 2006; Falcon-Barroso et
al. 2011), the Pickles stellar flux library (Pickles 1998), the CSFD dust map (Chiang 2023), the SNID-SAGE templates
(Stoppa 2025, MIT), NGSF (Goldwasser, Yaron et al., MIT), the Gaia DR3 solar twins (Taniguchi et al. 2026)
and JPL Horizons. The complete
references are given in the *About* window of the program.
