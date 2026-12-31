## Overview

This folder contains the R code used to clean, analyse and visualise responses to the Association of Economic Crime Professionals (AECP) user research survey.

The code has been developed to make the analysis reproducible, allowing it to be rerun as additional survey responses are collected. Each script contains annotations explaining the individual steps in more detail.

## Files and their purpose

The analysis is split into three R scripts, which should be run in the following order:

# 1. Data Upload and Cleaning

File: Data_upload_and_cleaning.R

This script imports the raw survey data and prepares it for analysis. It removes identifiable information, cleans and standardises column names, and separates quantitative and qualitative responses into different datasets.

The cleaned data is then exported for use in the subsequent analysis.

# 2. Quantitative Survey Analysis

File: Quant_analysis.R

This script uses the cleaned quantitative survey data to analyse responses to questions Q1–Q19.

It calculates response counts, percentages and other summary statistics, including comparisons between respondents with different levels of economic crime experience.

The resulting tables and datasets are used to create visualisations.

# 3. Charts and Visualisations

File: Data_visualisations.R

This script uses the outputs from the quantitative analysis to produce charts and visualisations of the survey findings.

The charts use the AECP colour palette and are exported as image files for use in reports, presentations and other materials.

Downloading and setting up the files

The entire folder must be downloaded before running the analysis, rather than downloading individual R scripts.

This ensures that the scripts and associated files are available together.

Once downloaded:

- Save the folder to a suitable location on your computer.
- Open the R scripts in RStudio.
- Update the file paths within the scripts to reflect where the folder has been saved on your computer.
- Check that the required R packages are installed.
- Ensure the most recent survey data has been added to the folder and that the input filename in the data cleaning script matches the downloaded data.
- Run the three scripts in the order outlined above.

Important: File paths are specific to the computer on which the code was originally developed. The scripts will not necessarily run correctly until these paths have been updated.

This includes paths used to import data and those specifying where outputs, such as CSV files and PNG charts, should be saved.

## Updating the analysis

The scripts are designed to allow the analysis to be updated when new survey responses become available.

To update the findings:

- Download the latest survey responses.
- Update the raw data file used by the data cleaning script.
- Run the data cleaning script to produce updated datasets.
- Run the quantitative analysis script to recalculate the results.
- Run the charts script to regenerate the visualisations.

Running the scripts in this order ensures that the charts and tables are based on the most up-to-date survey data.

## Additional notes
- Each R script contains annotations explaining what the different sections of code do.
- The README provides a general overview rather than duplicating those explanations.
- The analysis assumes that the structure and question wording of the survey remain consistent. Changes to the survey may require amendments to the code.
- Outputs should be checked after each update to ensure the analysis has run correctly.
- The cleaned datasets should be used for analysis rather than the original survey export, which may contain identifiable information.
