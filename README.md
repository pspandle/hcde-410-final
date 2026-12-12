# hcde-410-final

An exploratory analysis of Inside Airbnb data for Seattle, looking at how nightly listing prices differ across six neighborhoods and how those differences are associated with room type and distance from downtown.

## Contents
- `A7-Final-Report.ipynb`: the full report (code, tables, charts, and written analysis)
- `A4.ipynb`: the earlier project proposal
- `tables/`: neighborhood-level summary tables produced by the notebook
- `requirements.txt`: Python libraries used
- `LICENSE`: MIT license for the code
- `.gitignore`: keeps the raw data out of the repository

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `A7-Final-Report.ipynb`. The first code cell downloads the Seattle summary `listings.csv` from Inside Airbnb and saves it as `data/listings.csv`. The report uses the file scraped on September 20, 2026. If the download fails because Inside Airbnb has replaced the file, copy the current Seattle `listings.csv` link from [Get the Data](https://insideairbnb.com/get-the-data/) (right-click the link and copy the address) and paste it into that cell.
3. Run all cells from top to bottom.

## Data
Data comes from [Inside Airbnb](https://insideairbnb.com/get-the-data/). It is scraped from Airbnb's public site and is not official Airbnb data. Inside Airbnb makes its publicly downloadable datasets available under the Creative Commons Attribution 4.0 International license, and I credit it as the source (see the references in the report for the full citation).

The raw data is not included in this repository. Inside Airbnb's [Data Policies](https://insideairbnb.com/data-policies/) state: "Do not republish the data." This repository includes only code and neighborhood-level summary tables that I calculated, with no host names, host IDs, or individual listings.

## AI use
See the AI statement at the end of the notebook.