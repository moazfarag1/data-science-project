# Airbnb Prices in New York City: What Should a Host Charge?

**Student:** Moaz Farag

Data Science final project.

## Problem

A host who lists a place on Airbnb in New York City has to choose a nightly price. Too high and the place stays empty; too low and the host loses money. This project asks:

1. What affects the rental price of an Airbnb listing in New York City?
2. What price range should a host choose?

**Success criterion:** a suggested nightly price range for each borough and room type, backed by the data (number of listings, median and middle 50% of prices).

## Data source

- New York City Airbnb Open Data (2019), Kaggle: https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data
- File: `data/raw/AB_NYC_2019.csv`, 48,895 rows and 16 columns, kept exactly as downloaded.
- Mix of numerical columns (price, minimum nights, reviews, availability, location) and categorical columns (borough, neighbourhood, room type).

## Repository structure

```
data-science-project/
├── data/
│   ├── raw/                 AB_NYC_2019.csv (never modified)
│   └── cleaned/             cleaned data and cleaning log, produced by 03_cleaning
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_analysis.ipynb
│   ├── 03_cleaning.ipynb
│   ├── 04_eda.ipynb
│   └── 05_visualization.ipynb
├── report/                  short report, price range table and charts
├── presentation/            3 minute presentation (.pptx)
├── requirements.txt
└── README.md
```

## Notebooks (run in this order)

| # | Notebook | What it does |
|---|---|---|
| 1 | `01_data_understanding.ipynb` | Problem, success criterion, source, size, column meanings, 5 analytical questions |
| 2 | `02_data_analysis.ipynb` | 10 questions answered with pandas on the raw data |
| 3 | `03_cleaning.ipynb` | Finds every data problem, fixes it, writes the cleaning log and the cleaned data |
| 4 | `04_eda.ipynb` | Descriptive statistics, relationships, 5 insights and the price range table |
| 5 | `05_visualization.ipynb` | 6 charts, each with a question and a conclusion |

Notebooks 06 (feature engineering) and 07 (model) are optional and were not done.

## How to run

```
pip install -r requirements.txt
jupyter notebook
```

Open the `notebooks/` folder and run notebooks 01 to 05 in order (Run All). All paths are relative, and every result comes from `data/raw/AB_NYC_2019.csv`.

## Cleaning summary

Full log: `data/cleaned/cleaning_log.csv` (also shown at the end of `03_cleaning.ipynb`).

| Problem | Rows | Decision |
|---|---|---|
| `reviews_per_month` missing (listing has no reviews) | 10,052 | Fill with 0 |
| `last_review` missing (listing has no reviews) | 10,052 | Keep as missing |
| `name` / `host_name` missing | 16 / 21 | Fill with "No name" / "Unknown" |
| `last_review` stored as text | all | Convert to date |
| `name` has line breaks or extra spaces | 406 | Clean the text |
| Price is 0 | 11 | Drop |
| Price above 1,000 dollars | 239 | Drop |
| Price above the IQR fence of its borough and room type (up to 1,000) | 3,238 | Keep (real expensive listings) |
| Minimum nights above 365 | 14 | Drop |
| Availability is 0 days | 17,463 | Keep (cannot tell booked from inactive) |
| Duplicates and category spelling | 0 | Nothing to fix |

264 rows were dropped in total (0.54%). The median price barely moved (106 to 105), while the mean fell from 152.7 to 141.3.

## Key results

**1. Room type is the biggest price difference.** Median price: entire home 160, private room 70, shared room 45. An entire home costs 1.87 to 2.23 times a private room in every borough.

![Median price by room type](report/figures/3_price_by_room_type.png)

**2. Manhattan is the most expensive borough, even for the same room type.** It ranks first for all three room types (entire home 190, private room 90, shared room 69).

![Median price by borough and room type](report/figures/4_median_heatmap.png)

**3. Reviews, availability and minimum nights have only weak links to price.** Spearman correlation with price: number of reviews -0.049, availability 0.083, minimum nights 0.103. These are weak, and a correlation does not show cause.

**4. Expensive listings gather in Manhattan.** 72.4% of listings priced at 300 dollars or more are in Manhattan, and the 10 most expensive neighbourhoods (Tribeca first, median 282) are all in Manhattan.

![Price map](report/figures/5_price_map.png)

### Suggested price range (answer to the success criterion)

Range = 25th to 75th percentile of similar listings. Start near the median.

| Borough | Room type | Listings | Low | Median | High |
|---|---|---|---|---|---|
| Bronx | Entire home/apt | 379 | 80 | 100 | 140 |
| Bronx | Private room | 650 | 40 | 53.5 | 70 |
| Bronx | Shared room | 60 | 28 | 40 | 55.5 |
| Brooklyn | Entire home/apt | 9,518 | 104 | 145 | 199 |
| Brooklyn | Private room | 10,106 | 50 | 65 | 80 |
| Brooklyn | Shared room | 411 | 30 | 36 | 50 |
| Manhattan | Entire home/apt | 13,048 | 141 | 190 | 250 |
| Manhattan | Private room | 7,955 | 67 | 90 | 120 |
| Manhattan | Shared room | 479 | 49 | 69 | 89 |
| Queens | Entire home/apt | 2,088 | 90 | 120 | 165 |
| Queens | Private room | 3,370 | 47 | 60 | 75 |
| Queens | Shared room | 196 | 30 | 37 | 51 |
| Staten Island | Entire home/apt | 174 | 75 | 100 | 150 |
| Staten Island | Private room | 188 | 40 | 50 | 75 |
| Staten Island | Shared room | 9 | 29 | 30 | 75 |

Values are in US dollars per night. Brooklyn entire home low (104.25) and Queens shared room high (51.25) are rounded here; exact values are in `report/price_ranges.csv`. The Staten Island shared room range comes from only 9 listings and is not reliable.

## Limitations

- The data is one snapshot from 2019. Prices today and prices by season are not covered.
- `price` is the asking price, not what guests actually paid, and the data has no booking or occupancy numbers.
- The data has no size, number of bedrooms, amenities or quality, so a large part of the price difference inside each group cannot be explained.
- 17,463 listings show 0 available days. The data cannot tell if they are fully booked or switched off.
- The 1,000 dollar cut-off for dropping prices is a judgement, based on what those listings look like, not a fixed rule.
- Some groups are small (Staten Island shared room: 9 listings), so their ranges are uncertain.
- All relationships are correlations. They do not prove that one column causes another.

## Recommendations

For hosts:

- Choose the price from your borough and room type first; these two explain more than anything else in the data.
- Start near the median of your group and stay inside the suggested range.
- Renting the whole place roughly doubles the typical price compared with a private room.
- Do not set a price from the number of reviews; reviews have almost no link to price.

For further work:

- Use newer data with bedrooms, amenities and dates (for example from Inside Airbnb) to explain the price inside each group.
- Add occupancy or booking data, to check which prices actually get booked.
- Build ranges by neighbourhood for the groups that have enough listings.

## Use of AI tools

I used Claude Code (an AI coding assistant by Anthropic) to build this project. I chose the dataset, the problem and the success criterion, and set the rules for the code style. Claude Code downloaded the dataset, wrote the code and the written interpretations in all five notebooks, ran them, and produced the README, the report and the presentation. I used it to build the full path from raw data to a price recommendation in less time and with simple, consistent code. I am responsible for understanding, explaining and changing every part of the project.
