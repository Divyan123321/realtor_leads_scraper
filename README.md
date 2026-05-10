# realtor_leads_scraper

A data snapshot repo containing scraped real estate lead records.

## Contents

- `real_estate_leads.csv` - Lead data with name, brokerage, city, website, and email columns.

## CSV Columns

- `name`
- `brokerage`
- `city`
- `website`
- `email`

## Usage

Open the CSV in a spreadsheet tool or load it with Python:

```python
import pandas as pd

leads = pd.read_csv("real_estate_leads.csv")
print(leads.head())
```

## Notes

Review and verify lead data before using it for outreach.
