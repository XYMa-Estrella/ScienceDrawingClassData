# Python Scientific Visualization
### From Matplotlib Basics to Publication-quality Figures

## Overview

[Open the course notebook](ScienceDrawingClass_v4.ipynb). This Chinese-language workshop is designed for undergraduate and graduate students familiar with Python functions and NumPy arrays. It uses astronomical data to teach figure design.

## Learning Objectives

- Build aligned panels with independent count and data scales.
- Overlay models, measurements, uncertainties and filter responses.
- Choose consistent color limits and export figures at publication size.

## Course Contents

| Chapters | Topics |
|---|---|
| 00–02 | Setup, reproducibility, figure anatomy and style |
| 03–05 | Scatter plots, marginal distributions, Gaussian fits and annotation |
| 06–07 | Five layout methods, ticks, error bars and legends |
| 08–10 | Stellar SEDs, colorbars and light curves |
| 11–13 | Export, exercises, worked solutions and references |

## Example Figures

| Marginal distributions | Gaussian fits |
|---|---|
| ![Scatter and counts](figures/marginal.png) | ![Density fits](figures/gaussian.png) |

![TIC331553315 time series and spectrum](figures/panels.png)

![Stellar models, photometry and filter responses](figures/sed.png)

![Masked values and clipped color limits](figures/colorbars.png)

## Repository Structure

- [ScienceDrawingClass_v4.ipynb](ScienceDrawingClass_v4.ipynb) contains the complete course.
- [ScienceDrawingCalss_v3.ipynb](ScienceDrawingCalss_v3.ipynb) is the original notebook.
- [Data/SED](Data/SED/) and [Data/TIC331553315](Data/TIC331553315/) contain the teaching data.
- [figures](figures/) holds generated examples.
- [requirements.txt](requirements.txt) lists core dependencies.

## Requirements

Tested with Python 3.11.5, NumPy 1.26.4, SciPy 1.12.0 and Matplotlib 3.8.0. Use JupyterLab with a Python kernel.

## Installation

From the repository root, run

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

On Windows PowerShell, activate with `.venv\Scripts\Activate.ps1`.

## Getting Started

Open the v4 notebook and select **Kernel → Restart Kernel and Run All Cells**. Use **Shift+Enter** to rerun an edited cell. Rerunning the notebook replaces the generated examples in figures/.

## Data and External Dependencies

- Chapter 6 reads the SC time series, the first 450,000 rows of the prewhitened periodogram and the frequency list. Missing inputs trigger a labeled synthetic example.
- Chapter 8 reads three model tables, observations.txt and filter response files. Only the observations and their errors require wavelength cubed scaling. Confirm the original flux units before publication. Missing model or photometry files skip the composite plot.
- Chapter 10 runs a standalone synthetic example offline. The original optional snippets require the separate LightCurvePipeline project. Install it with `python -m pip install /path/to/LightCurvePipeline` and copy the snippets into code cells in order only if you intend to download data. The original download call runs unconditionally.

## Exercises

Chapter 12 provides six practice cells followed by worked solutions. Complete the earlier examples first. The final exercise exports a single-column PDF and a 600 dpi PNG.

## References

See the [Matplotlib gallery](https://matplotlib.org/stable/gallery/index.html), [NumPy documentation](https://numpy.org/doc/) and [SciPy documentation](https://docs.scipy.org/doc/scipy/). Chapter 13 links individual examples.

## Author

Xiaoyu Ma
