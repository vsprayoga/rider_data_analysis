# Rider Data Analysis: Converting Casual Riders to Members

## Overview

This project analyzes bike-share ride data to understand how **casual riders** and **annual members** use the service differently, and to find insights that can help convert casual riders into members.

The analysis covers data review, cleaning and feature engineering, outlier removal, exploratory visualization, and K-Means clustering of ride behavior.

## Business Question

> How do casual riders and members use the bikes differently, and what can the company do to convert casual riders into members?

## Key Findings

| # | Finding | Evidence |
|---|---|---|
| 1 | Casual ridership is far more seasonal than member ridership | From summer peak to December, casual rides fall about 90% (396K to 39K), while member rides fall about 68% (416K to 133K) |
| 2 | Members ride for commuting, casual riders for leisure | Members show weekday peaks at 08:00 and 17:00 (about 1.1K rides/hour at 17:00). Casual riders show a single afternoon peak (15:00-17:00, about 0.6-0.7K rides/hour) |
| 3 | Members' weekend behavior looks like casual behavior | On weekends the member commute peaks disappear and the pattern resembles casual riders' |
| 4 | Casual riders peak on Saturday | Saturday is the busiest day for casual riders (8.8K avg rides), overtaking members that day. Members peak on Thursday (10.5K) |
| 5 | Bike type preferences differ | Members split fairly evenly between classic and electric bikes and never use docked bikes. Casual riders favor electric bikes and are the only group using docked bikes |

**Marketing implication:** Casual riders are weather-sensitive, leisure-oriented and most active on Saturdays. A conversion campaign could show how membership makes everyday transport cheap and easy, not only weekend fun, and could target casual riders on Saturdays and in warm months.

## Data

- **Source folder:** `data/archive_16/` (monthly CSV files, one file per month)
- **Size:** 5,859,061 rows in total across all files (roughly 180K to 820K rows per month)
- **Columns (13):**

| Column | Type | Description |
|---|---|---|
| `ride_id` | object | Unique ride identifier (primary key) |
| `rideable_type` | object | Type of bike used |
| `started_at` | object | Ride start date and time |
| `ended_at` | object | Ride end date and time |
| `start_station_name` / `start_station_id` | object | Start station |
| `end_station_name` / `end_station_id` | object | End station |
| `start_lat` / `start_lng` | float64 | Start coordinates |
| `end_lat` / `end_lng` | float64 | End coordinates |
| `member_casual` | object | Rider membership type |

All monthly files share identical columns, so they were concatenated into a single dataset.

## Methodology

### 1. Data Review
- Loaded all monthly CSVs and checked row counts and column consistency across files.

### 2. Cleaning and Feature Engineering
- Dropped the station name and ID columns (not needed for the analysis).
- Removed rows with missing `end_lat` / `end_lng` and duplicate `ride_id` values.
- Converted `started_at` and `ended_at` to datetime, and `rideable_type` / `member_casual` to categorical.
- Created new features:

| Feature | Description |
|---|---|
| `ride_duration` | Ride length in minutes |
| `day_of_week`, `is_weekend` | Day the ride started, and a weekend flag |
| `hour_of_day`, `time_of_day` | Start hour, grouped into Night / Morning / Afternoon / Evening |
| `distance_m` | Haversine distance between start and end points (meters) |
| `same_return_location` | True if the start and end points are within 10 m (round trip) |
| `distance_per_duration` | Average speed (km/h) |
| `season` | Winter / Spring / Summer / Fall from the start month |

### 3. Outlier Removal

| Rule | Rows before | Rows after | Removed |
|---|---:|---:|---:|
| `ride_duration` between 1 and 1,500 minutes (removes negative, very short and unrealistically long rides) | 5,853,088 | 5,712,565 | 140,523 |
| `distance_m` below 50,000 m | 5,712,565 | 5,712,558 | 7 |
| `distance_per_duration` within mean + 3 standard deviations | 5,712,558 | 5,697,511 | 15,047 |

After cleaning, `ride_duration` and `distance_m` are both heavily right-skewed.

### 4. Exploratory Visualization
- **Monthly rides by rider type**, with season shading (line chart)
- **Hourly ride pattern**, weekday vs. weekend, per rider type (line chart)
- **Average rides per day** by day of week, rider type and bike type (diverging bar chart)

Daily and hourly figures are averaged per calendar day, so they are not distorted by weekdays and weekends occurring different numbers of times.

### 5. K-Means Clustering
- **Features:** `hour_of_day` (encoded as sine/cosine so 23:00 and 00:00 are close), `distance_m` (log-transformed with `log1p`), `same_return_location`, `is_weekend`
- **Preprocessing:** standardized with `StandardScaler`
- **Choosing k:** elbow method and silhouette scores on a 50,000-ride random sample (`random_state=42`)
- **Final model:** k = 4, fit on the full dataset
- **Cluster labels** (interpreted from profile plots):
  - Cluster 0: Morning commute
  - Cluster 1: Evening commute
  - Cluster 2: Round trip / leisure
  - Cluster 3: Weekend ride
- Clusters were profiled by ride count, duration, distance, round-trip share, weekend share, member share and average start hour, and visualized by distance vs. duration, hour vs. distance, hourly density, and member share per cluster.

## Results Summary

The clusters separate commute-style rides (weekday, point-to-point, member-heavy) from leisure-style rides (round trips and weekend rides, more casual-heavy). The clusters with the highest casual share are the best targets for conversion. See the final bar chart (membership mix by ride type) in the notebook for exact figures.

## Limitations

- Station name and ID columns were dropped, so station-level analysis (popular start and end stations) was not performed.
- Rides with missing end coordinates were removed, which may under-represent certain bike types.
- Ride duration is capped at 25 hours and rides under 1 minute are excluded, assuming they are errors or accidental rentals.
- Cluster names are subjective interpretations of the cluster profiles.
- The data covers a single year, so year-over-year trends cannot be assessed.

## Tech Stack

Python, pandas, NumPy, SciPy, seaborn, matplotlib, scikit-learn (`StandardScaler`, `KMeans`, `silhouette_score`), geopandas, folium, geopy

## How to Run

1. Place the monthly CSV files in `data/archive_16/`.
2. Install dependencies:
   ```bash
   pip install pandas numpy scipy seaborn matplotlib scikit-learn geopandas folium geopy
   ```
3. Run the notebook from top to bottom.

## Project Structure

```
.
├── data/
│   └── archive_16/        # monthly ride CSV files
├── notebook.ipynb         # full analysis (rename to match your file)
└── README.md
```