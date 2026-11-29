
# DFOS-Based Thermal Slug Velocity Estimation

## 1. Overview

This repository contains Python Jupyter Notebooks for estimating thermal slug velocities from August 2024 and 2025 Utah FORGE circulation test distributed fiber optic sensing (DFOS) data from the 16B(78)-32 well.

The notebook processes strain change (RFS-DSS) data to calculate temperature change and estimate thermal slug velocity using linear regression.

Data from the August 2024 and 2025 tests are available at [Utah FORGE Data Repository](https://gdr.openei.org/).

The analysis consists of the following steps:

1. Read strain change data from an HDF5 file.
2. Generate a waterfall plot of strain change over time and measured depth.
3. Convert strain change into temperature change.
4. Identify data points exceeding a specified temperature change threshold.
5. Estimate thermal slug velocities by performing linear regression on the identified data points within specified depth intervals.

## 2. Requirements

The following software and Python packages are required:

- Python
- Jupyter Notebook
- NumPy
- h5py
- Matplotlib
- pandas
- SciPy

The notebook was developed and tested in a Windows environment.

## 3. Input Data

The notebook requires an HDF5 file containing strain change data, available at:

[Utah FORGE Data Repository – Submission 1825](https://gdr.openei.org/submissions/1825)

The input file used in the original analysis is:

`Utah Forge 16B(78)-32 - strain change rate - evo 5.h5`

The HDF5 file is expected to contain the following datasets:

| Dataset | Description |
|---|---|
| `/stamps` | Timestamps associated with the measurements |
| `/depth` | Measured depth coordinates |
| `/data` | Strain change data |

The input data file is not included in this repository. Users must provide their own copy of the required HDF5 file and ensure that its structure is compatible with the notebook.

## 4. How to Run

### Step 1. Download the Repository

Clone the repository or download the notebook.

### Step 2. Install the Required Packages

Install the required Python packages using pip:

```bash
pip install numpy h5py matplotlib pandas scipy jupyter
```

### Step 3. Prepare the Input Data

Place the required HDF5 file in an accessible directory.

Update the `data_folder` variable in the notebook to point to the directory containing the input file.

### Step 4. Configure the Analysis

The analysis parameters can be modified in the notebook, including:

- Analysis time interval
- Measured depth interval
- Temperature change threshold
- Depth intervals used for Vth estimation

### Step 5. Run the Notebook

Open the notebook in Jupyter Notebook or JupyterLab and execute the cells in order, starting from the first cell.

The notebook generates plots and saves the analysis results as TIFF images.

## 5. Analysis Procedure

### 5.1 Strain Change Visualization

The notebook extracts strain change data within the specified time and depth intervals and generates a waterfall plot.

### 5.2 Temperature Change Calculation

Strain change is converted into temperature change using the coefficients defined in the notebook.

### 5.3 Vth Estimation

Data points exceeding the specified temperature change threshold are identified.

Linear regression is performed on the selected points within predefined depth intervals to estimate Vth.

The coefficient of determination (R²) is also calculated for each fitted interval.

## 6. Output

The notebook generates the following plots:

- Strain change waterfall plot
- Temperature change plot
- Vth estimation plot

The plots are saved as TIFF images.

The output directory must be configured in the notebook before running the analysis.

## 7. Notes

- The input HDF5 file must be available locally.
- The input file path and output directories must be updated for the user's environment.
- The analysis parameters and regression intervals are defined in the notebook.
- The estimated Vth values depend on the selected temperature change threshold and depth intervals.
