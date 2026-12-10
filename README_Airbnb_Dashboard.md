# Airbnb Performance Dashboard (Power BI)

An interactive three-page Power BI report that analyses Airbnb listings and guest reviews across cities. It covers market growth over time, ratings and superhost performance, and review behaviour and trust signals.

> Add your screenshots here, for example `![Overview](screenshots/overview.png)`, one per page.

## Dashboard pages

### 1. Overview
- KPI cards: total listings, number of cities, hosts, property types and total reviews
- Line chart of **new listings by year** (based on `host_since`), split by room type: Entire place, Hotel room, Private room, Shared room
- Narrative annotations marking phases of the Airbnb story: introduction, growth, decline, reinvention, maturity and the COVID-19 period, plus a pre-COVID "take-off" and "peak" point

### 2. Ratings
- **Overall rating:** average review score by city (column chart)
- **Market share by city:** combo chart of superhost vs non-superhost listings per city with a cumulative % line (a Pareto-style view of how concentrated listings are)
- **Average price by room type** (bar chart)
- **Detailed rating:** matrix of city against rating dimensions: accuracy, cleanliness, communication, location and value
- A "Select the Rating level" navigation control, backed by the *Overall* and *Detailed* bookmarks

### 3. Reviews
- **Review frequency:** combo chart of reviewers by number of reviews written, with a cumulative % of reviewers line
- **Seasonality:** ribbon chart of each city's share of monthly reviews
- **Trust:** four KPI cards that cross identity verification with having a profile picture (verified or not verified, profile pic or no profile pic)
- The same city-by-rating-dimension matrix for quick comparison

## Data model

Two tables loaded from CSV files, joined on `listing_id`.

| Table | Columns | Description |
|-------|---------|-------------|
| `Listings` | 33 | Listing, host, location, property, price, rating and booking attributes |
| `Reviews` | 4 | `listing_id`, `review_id`, `date`, `reviewer_id` |

**Relationship:** `Reviews[listing_id]` → `Listings[listing_id]`, with cross-filtering in both directions. Date tables are generated automatically for `host_since` and review `date`.

Key `Listings` columns: `host_is_superhost`, `host_identity_verified`, `host_has_profile_pic`, `city`, `neighbourhood`, `property_type`, `room_type`, `price`, `accommodates`, `bedrooms`, and review scores for rating, accuracy, cleanliness, check-in, communication, location and value.

## DAX measures and calculated columns

| Name | Purpose |
|------|---------|
| `Total listings` | Count of listings |
| `Entire place`, `Hotel room`, `Private room`, `Shared room` | Listing counts per room type |
| `Superhost Listings`, `No Superhost Listings` | Listing counts by superhost status |
| `Avg price`, `Average rating` | Average price and overall review score |
| `City rank` | Ranks cities by listing count using `RANKX` |
| `Cumulative listings`, `Cumulative %` | Running share of listings across ranked cities (Pareto analysis) |
| `Total reviews`, `Reviewers`, `Total Reviewers (All)` | Distinct review and reviewer counts |
| `% of monthly reviews` | A city's share of reviews in each month (seasonality) |
| `Cumulative Reviewers`, `Cumulative % of Reviewers` | Distribution of reviewers by number of reviews written |
| `Review Count per Reviewer` *(calculated column)* | Reviews written by each reviewer, using `CALCULATE` with `ALLEXCEPT` |
| `Review month`, `Month number` *(calculated columns)* | Month labels for seasonality |

## Skills demonstrated

- Importing and transforming CSV data in Power Query (promoted headers, type conversion)
- Data modelling with a two-table relationship
- DAX with `CALCULATE`, `RANKX`, `ALL`, `ALLEXCEPT`, `ALLSELECTED`, `DIVIDE` and variables
- Pareto and cumulative-percentage analysis
- Visual storytelling with KPI cards, combo charts, ribbon charts and matrices
- Report navigation with bookmarks and custom page design

## How to open this project

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `Dashboard_AirBnb.pbit`. It is a template, so it contains the report design and model but not the data.
3. The template points to `Listings.csv` and `Reviews.csv` at a local path. If the files are elsewhere, go to **Home → Transform data → Data source settings → Change Source** and select your copies.
4. Click **Refresh** to load the data.

**Data source:** [add the dataset name and link here, along with the download date]

## Repo structure

```
├── Dashboard_AirBnb.pbit
├── screenshots/
│   ├── overview.png
│   ├── ratings.png
│   └── reviews.png
└── README.md
```

## Tools

Power BI Desktop, Power Query (M), DAX
