# Airbnb Seattle Tableau Dashboards

Interactive Tableau dashboards on Seattle Airbnb listings. The workbook looks at how listing price and Superhost status vary across neighborhoods, room types, and group size.

**Tools:** Tableau Public, Excel (data prep)

**Data:** [Airbnb Listings 2016 on Kaggle](https://www.kaggle.com/datasets/alexanderfreberg/airbnb-listings-2016-dataset)

---

## Dashboards

**Price by neighborhood** — average price by ZIP code, room-type mix, accommodates vs price, and minimum-nights distribution. Filters: neighborhood, room type.

**Superhost vs non-Superhost** — ratings, review volume, and pricing compared between Superhosts and other hosts. Filters: room type, neighborhood, group size.

## Insights from the data

- Central neighborhoods such as Capitol Hill and Queen Anne show higher average prices.
- Superhost listings tend to have higher ratings and more reviews than non-Superhost listings.
- Entire-home listings are priced higher on average and receive fewer reviews.
- Minimum-night rules differ by listing type and host status.

## Files

| File | Description |
| --- | --- |
| `Airbnb_Seattle_Dashboard.twbx` | Packaged Tableau workbook |
| `Airbnb-Dataset.xlsx` | Source dataset used in the workbook |
| `images/dashboard_overview.png` | Preview of the price / neighborhood dashboard |
| `images/dashboard_superhost.png` | Preview of the Superhost comparison dashboard |

Open the `.twbx` file in Tableau Public or Tableau Desktop to explore the dashboards.
