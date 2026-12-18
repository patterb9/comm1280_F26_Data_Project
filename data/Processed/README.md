# Processed Data

This folder contains the cleaned, filtered, and aggregated datasets used in the analysis of campaign finances and electoral outcomes in the 2026 U.S. Senate elections.

## Dataset Overview
| File | Description | Records|
| --- | --- | ---: |
| 'fec_df.csv' | Cleaned FEC campaign finance data containing selected variables for congressional candidates | 3031 |
| 'senate_df.csv' | FEC campaign finance data filtered to include only Senate candidates with duplicate candidate names removed | 341 |
| 'results_df.csv' | Combined election results and candidate-level campaign finance data | 70 |
| 'race_df.csv' | State-level data containing combined receipts, combined spending, victory margins, and spending advantages | 35 |
| 'map_df.csv' | State-level data formatted for geographic visualizations, with campaign spending expressed in millions of dollars | 35 |

## Data Processing

The datasets were processed using Python and Pandas. Data cleaning, filtering, aggreation, and calculations are documented in the Jupyter Notebook located in the Data Analysis folder.

All datasets in this folder are stored in CSV format for accessibility and reproducibility.
