# Hog Inventory by Minnesota County, 2022

![Map of hog inventory by Minnesota county, 2022](mn_hogs_by_county.png)

A county-level map of hogs and pigs in MN, built with Python from USDA data.
Seven of Minnesota's 87 counties hold about 41% of the state's reported hogs.
Martin county holds roughly 845 thousand.

This is project 4 in a series of farmed-animal data visualizations.
Project 1 maps breeding hogs by state against gestation crate laws:
hogs-by-state-gestation-crates.

## What the map shows

Total hogs and pigs (all ages, all purposes) on farms in each MN county, 2022.
The seven highest counties are labeled with their counts.
Gray counties are ones USDA withheld, and one with no data. (see "Data notes").

## What it does not show

**It does not show crates or confinement.** The data counts hogs, not housing
systems, so it says nothing about how any county's hogs are kept.
**It is not the breeding herd.** The figure includes breeding sows, market hogs,
and piglets. It is not comparable to the breeding-inventory figures in project 1,
which come from a different USDA survey.

## Data

| Source | Use |
|---|---|
| USDA NASS Quick Stats API, 2022 Census of Agriculture, "HOGS - INVENTORY", county level | Hog counts |
| USDA NASS Quick Stats API, same measure, state level | Reconciliation check |
| U.S. Census Bureau cartographic boundary file (cb_2025_us_county_500k) | County shapes |

## Data notes

USDA withholds a value (shown as "(D)") when publishing it could reveal an individual farm's data. 10 of 87 counties were withheld, and one county (Ramsey) has no data reported. I left these 11 as missing rather than zero and drew them in gray. The 76 reporting counties account for 8,844,498 hogs, against a state total of 8,873,776. The 29,278-hog difference (0.33%) is what is missing for the 11 gray counties combined, which is less than the median reported county (35,863 hogs).

## Validation

Confirmed the 11 gray counties include the 10 withheld counties (Kittson, Lake, Grant, Norman, Scott, Kanabec, Red Lake, Sherburne, Pennington, Cook) and the one county with no data (Ramsey), with no counties dropped or duplicated in the join (87 rows in, 87 out). Spot-checked Martin County against the Quick Stats web tool: 845,233 hogs, matching the notebook.

## How it was built

Pulled county and state values from the NASS Quick Stats API with requests.
Cleaned values with pandas (pd.to_numeric(errors="coerce") so "(D)" becomes null).
Loaded county shapes with GeoPandas, filtered to Minnesota (state FIPS 27), and
left-joined hog counts on county FIPS code.
Drew the choropleth with Matplotlib and labeled the top counties.

## Run it yourself

Get a free API key at https://quickstats.nass.usda.gov/api
In Google Colab, add it as a secret named NASS_KEY (never paste a key into a cell).
Open mn_county_hogs.ipynb and choose Run all.

## Files

hogs_by_minnesota_counties.ipynb: the notebook
mn_hogs_by_county.png: the final map

---
Made by Dana Leota · LinkedIn
Data: USDA NASS, 2022 Census of Agriculture · Boundaries: U.S. Census Bureau
