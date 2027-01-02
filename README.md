<a className="gh-badge" href="https://datahub.io/core/gold-prices"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Historical gold prices in US dollars per troy ounce, yearly since 1833 and monthly since 1960, as CSV files to download. Gold cost about $20 an ounce for a century and $43 when the dollar left gold in August 1971; in November 2026 it was $3,800, after peaking above $5,000 in February. Prices from 1833 to 1959 come from records compiled by Timothy Green; from 1960 they are the World Bank's (the "Pink Sheet").

## What stands out

- **Gold passed $5,000 an ounce in February 2026**, the highest month in this record and 73% dearer than a year before. By November it had lost almost a quarter, to $3,800.
- **It first went above $1,000 in October 2009, $2,000 in December 2023, $3,000 in April 2025 and $4,000 in October 2025.** These are monthly averages, so single days got there sooner.
- **Gold can fall for a long time.** It averaged $675 in January 1980 and $256 in July 1999.
- **After US inflation, no month beat January 1980 until February 2025.** That $675 is worth about $2,900 in November 2026 money.

These prices are not adjusted for inflation unless we say so. Figures quoted are as of November 2026.

## Stories from this data

- [Why is Poland buying so much gold?](https://datahub.io/blog/poland-gold): Poland's central bank had about 100 tonnes of gold in 2017. It now has 700, more than the European Central Bank, and since 2023 no country has reported buying more.

## Data

* [World Bank Commodity Markets](https://www.worldbank.org/en/research/commodity-markets)

## Preparation

You will need Python 3.11 or greater to run the script.

To update the data run the process script locally:

```
# Install requirements
pip install -r scripts/requirements.txt
python scripts/process.py
```

### Notes from the Sources

* Currently data has been sourced using multiple datasets:
  - **Historical data (1833–1959):** Timothy Green's Historical Gold Price Table, originally hosted at the National Mining Association. Note: as of 2026 this PDF requires a login to download; the update script handles this gracefully by skipping the PDF merge if the file is unavailable. Because only annual figures exist for this period, the monthly and monthly-processed files repeat the annual average price for every month of the year (i.e. all 12 months in 1890 carry the same value).
  - **Modern data (1960–present):** [World Bank Commodity Markets](https://www.worldbank.org/en/research/commodity-markets), which is regularly updated and provides comprehensive, up-to-date data on a wide range of commodity prices. Each month is the average of daily prices: the London afternoon fixing up to May 2025, and the spot price from June 2025.


## Automation

This dataset is automatically updated daily via GitHub Actions. View the dataset on DataHub: https://datahub.io/core/gold-prices

## License

The maintainers have licensed this dataset under the Public Domain Dedication and License. The World Bank publishes its prices (1960 onward) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), which asks you to credit it. We know of no stated restrictions on the Timothy Green historical records.
