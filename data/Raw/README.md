# Raw FEC Data

This dataset was obtained fdrom the FEC and contains campaign finance records for U.S. House and Senate candidates during the 2025-26 election cycle.

The dataset includes candidate identification numbers, names, political affiliations, total receipts, campaign spending, contributions, and other financial information.

## File Information

- Format: .txt file
- Delimiter: |
- Column Headers: None
- Source: [FEC - Bulk Data](https://www.fec.gov/data/browse-data/?tab=bulk-data)

## Project Usage

This dataset serves as the primary source of campaign finance information for the project. Senate candidate records were extracted, cleaned, and combined with election results to analyze the relationship between campaign finances and electoral success.

The raw dataset is preserved in its original format for transparency and reproducibility.

# Raw Midterm Election Results

This dataset contains election results for 70 candidates across 35 U.S. Senate races duroing the 2026 midterm elections.

The dataset includes candidate names, political affiliations, state abbreviations, vote shares, election outcomes, and whether a Senate seat changed party control.

## File Information

- Format: .csv file
- Delimiter: ,
- Column Headers: Candidate, Party, Winner, Margin, Flipped, State
- Source: [APNews](https://apnews.com/projects/elections-2026/us-senate-results/)

## Project Usage

This dataset serves as the primary source of electoral outcome information for the project. Candidate names were matched with FEC campaign finance records to examine the relationship between campaign fundraising, spending, electoral success, and seat flipping.

The original dataset is preserved separately from the processed datasets for transparency and reproducibility.
