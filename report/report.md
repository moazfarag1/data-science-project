# What Should an Airbnb Host in New York City Charge?

Moaz Farag - Data Science final project

## 1. Problem and success criterion

A new Airbnb host in New York City has to choose a nightly price without much to go on. This project asks what affects the price of a listing and what price range a host should choose. It succeeds if it gives a price range for each borough and room type that is backed by the data.

## 2. Data

New York City Airbnb Open Data from Kaggle (https://www.kaggle.com/dgomonov/new-york-city-airbnb-open-data): 48,895 listings from 2019 with 16 columns, including borough, neighbourhood, room type, price, minimum nights, reviews and availability.

## 3. Cleaning

The data had no duplicate rows and clean category names, but it had other problems:

- 10,052 listings with no reviews had no `reviews_per_month` and no `last_review`. The rate was filled with 0 (the true value) and the date was left empty.
- 11 listings had a price of 0 and 239 had a price above 1,000 dollars, many of them placeholders such as 9999 and 10000. These were dropped.
- 14 listings asked for more than 365 nights (up to 1,250). These were dropped.
- 3,238 other prices were high for their borough and room type but looked real, so they were kept.

In total 264 rows (0.54%) were dropped. The median price barely moved (106 to 105), so the dropped rows were extreme values, not typical listings.

## 4. Findings

1. **Room type matters most.** Median price is 160 for an entire home, 70 for a private room and 45 for a shared room. The gap appears in every borough.
2. **Location matters on its own.** Manhattan ranks first for all three room types, for example 190 for an entire home against 145 in Brooklyn.
3. **Reviews, availability and minimum nights are only weakly linked to price** (Spearman -0.049, 0.083 and 0.103). These are correlations, not causes.
4. **Expensive listings gather in Manhattan.** 72.4% of listings at 300 dollars or more are there, and the ten most expensive neighbourhoods are all in Manhattan.

![Median price by borough and room type](figures/4_median_heatmap.png)

## 5. Decision: suggested price ranges

The range is the middle 50% of prices for similar listings (25th to 75th percentile). Examples:

| Borough | Room type | Listings | Suggested range (USD) | Median |
|---|---|---|---|---|
| Manhattan | Entire home/apt | 13,048 | 141 - 250 | 190 |
| Manhattan | Private room | 7,955 | 67 - 120 | 90 |
| Brooklyn | Entire home/apt | 9,518 | 104 - 199 | 145 |
| Brooklyn | Private room | 10,106 | 50 - 80 | 65 |
| Queens | Private room | 3,370 | 47 - 75 | 60 |
| Bronx | Private room | 650 | 40 - 70 | 53.5 |

The full table for all 15 groups is in `price_ranges.csv` and in the README.

## 6. Limitations

- One snapshot from 2019; no seasons and no recent prices.
- Asking prices only; no data on what was booked.
- No size, bedrooms or amenities, so much of the price spread inside each group is unexplained.
- 17,463 listings show 0 available days, and the data cannot say whether they are booked or inactive.
- The Staten Island shared room range comes from only 9 listings.

## 7. Recommendations

- Hosts should pick their borough and room type group, start near its median and stay inside the range.
- Renting the whole place roughly doubles the typical price compared with a private room.
- Reviews should not be used to set a price.
- Future work should add bedrooms, amenities, dates and booking data to explain prices inside each group.
