# Gamma-Spectrum Analyser

**Live version:** https://sabyresmurat02.github.io/gamma-spectrum-analyser/

A browser tool for building and analysing gamma-ray spectra from raw detector data. Open `index.html` in any modern browser. Nothing to install, and the data never leaves your computer.

We built it at the NPAA Research School 2026 (Nuclear Physics, Astrophysics and Advanced Technologies) at Nazarbayev University. Turning one measurement into a spectrum used to take us about 30 minutes of copying numbers into spreadsheets. With the program it takes 1-2 minutes.

## What it does

**Loading data**
- Drop in several files at once (.dat, .csv, .txt, .spe, .chn, .mca); the format is detected automatically
- Raw CAEN digitizer event lists: takes the integrated charge (pC) of every pulse
- Ready-made channel spectra (ORTEC SPE, CAEN MCA text, plain count lists)
- Any other text file with one or two numeric columns

**Spectrum tab**
- Histogram of pulse charge with 5 to 2,000 bins, linear or log scale
- Optional Gaussian smoothing and absolute-value mode
- Background subtraction, scaled by the live times of the sample and background runs
- Drag to zoom, manual axis range, event statistics (count, min, max, mean)
- Export as PNG or as histogram CSV

**Calibration tab**
- Click near a peak: the program climbs to the true top on a lightly smoothed copy, so one noisy bin cannot fool it
- Fits the peak with a Gaussian (Levenberg-Marquardt, 3 parameters) and reports centroid, FWHM and R²
- Automatic peak search: smooths the spectrum, estimates noise from the residuals, keeps local maxima above k·σ (default 5σ) that are at least a set number of bins apart
- Linear energy calibration E = a·Q + b by least squares from two or more marked peaks, or a manually entered equation
- Net peak area with a linear background under the peak and a Poisson error
- Activity A = N / (t·ε) from live time and detector efficiency
- Nuclide identification: compares calibrated peak energies with a library of 22 common gamma sources within a chosen tolerance (default ±10 keV)

**Compare tab**
- Overlay up to three spectra, normalised by none, area, maximum or live time

## How to use

1. Open `index.html` (or the live page).
2. Spectrum tab: drop your files in.
3. Calibration tab: click two or more known peaks (for example Cs-137 at 661.7 keV and the two Co-60 lines), enter their energies and press "Fit linear calibration".
4. Run "Identify nuclides" to see which sources match the remaining peaks.

Charts use [Chart.js](https://www.chartjs.org/) 4.4.1 from a CDN, so the first load needs an internet connection.

## Tested on

Our own measurements with a LaBr₃(Ce) scintillation detector and a CAEN DT5743 digitizer (Cs-137 and Co-60 sources) at the Nuclear Physics Laboratory of Nazarbayev University, June 2026.

## Known limits

- The Gaussian fit has no background term, so on a high continuum the FWHM comes out wider than it really is.
- Calibration is linear only.
- La-138, the intrinsic line of LaBr₃ crystals, is not in the nuclide library yet.

## Authors

- Yesmurat Sabyr
- Daniyar Tleubergen

## License

MIT
