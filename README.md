# hcde-410-final

An exploratory analysis of Inside Airbnb data for Seattle, looking at how nightly listing prices differ across six neighborhoods and how those differences are associated with room type and distance from downtown.

## Contents
- `report.ipynb`: the full report (code, tables, charts, and written analysis)
- `tables/`: neighborhood-level summary tables produced by the notebook
- `requirements.txt`: Python libraries used
- `LICENSE`: MIT license for the code

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `report.ipynb`. In the first code cell, replace `PASTE_LINK_HERE` with the link to the Seattle `listings.csv` (summary file) from https://insideairbnb.com/get-the-data/ (right-click the link and copy the address). The cell downloads it to `data/listings.csv`.
3. Run all cells from top to bottom. The notebook was run on the file scraped on 09/20/2026.

## Data
Data comes from [Inside Airbnb](https://insideairbnb.com/get-the-data/), licensed under CC BY 4.0. It is scraped from Airbnb's public site and is not official Airbnb data. The raw data is not included in this repository because Inside Airbnb's data policy asks people not to republish it: "[paste the exact policy sentence here]" ([Data Policies]([paste link here])). This repository includes only code and neighborhood-level summary tables, and no host names, host IDs, or individual listings.

## AI use
See the AI statement at the end of the notebook.