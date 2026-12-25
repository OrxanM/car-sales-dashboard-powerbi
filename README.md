# Car Sales Dashboard (Power BI)
1. Download the CSV from [Kaggle](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data), create a `data` folder next to `photos` and put the file there.
How do US used-car auction prices compare with market value (MMR, the Manheim Market Report)?

**Findings** (552,794 sales, Jan 2014 to Jul 2015)

- Cars sold 1.1% below MMR overall. None of the seven best-selling brands beat it: Honda came closest (−0.5%), Hyundai was furthest (−2.0%).
- The gap varies more by state than among the top seven brands: from +2.2% in Washington to −8.8% in Massachusetts (states with 1,000+ sales). This does not control for the mix of cars sold in each state.
- Average price falls 57% with mileage: from $21.7K under 20K miles to $9.3K at 80–100K.

![Overview](screenshots/1_overview.jpg)

![Price drivers](screenshots/2_price_drivers.jpg)

## Pages

1. **Overview**: key figures, seven best-selling brands and five best-selling body types against MMR. Filters: state, model year.
2. **Price drivers**: price by mileage, ten best-selling models, and a card for the model you click. The 50 best-selling models (55% of sales) have an example photo, the rest show a silhouette of their body type. Filters: brand, body.

Headlines are DAX measures, so they change with the filters.

## Model

Star schema: `Sales` (fact), `Vehicle`, `State`, `Body Type`, `Mileage Band`, and `_Measures`.

"Sale price vs MMR" is total sale price divided by total MMR, minus 1.

## Data cleaning (Power Query, `SalesClean`)

| Rule | Rows |
|---|---|
| Raw file | 558,837 |
| No valid sale date (26 of them have shifted columns) | −38 |
| Canadian auctions (ON, QC, AB, NS) | −5,676 |
| Price more than 10x above or below MMR | −329 |
| **Loaded** | **552,794** |

Brand spellings and 87 body names are merged into one name per brand and 9 body types. Odometer readings of 1 and 999,999 are placeholders, so those sales are left out of the mileage chart only.

## Open it

1. Download the CSV from [Kaggle](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data) and put it in the `data` folder, next to `photos`.
2. Open `Car_Sales_Dashboard.pbip` in Power BI Desktop.
3. Set the `DataFilePath` parameter to the full path of the CSV (Transform data > Edit parameters). The report also finds the photos from this path.
4. Select **Refresh**.

## Data source

"Vehicle Sales Data" by Syed Anwar, [Kaggle](https://www.kaggle.com/datasets/syedanwarafridi/vehicle-sales-data), listed under the MIT License. The publisher does not state the original source, so the raw data is not included here. Personal portfolio project, not affiliated with Manheim or Cox Automotive.

## Photo credits

Photos come from Wikimedia Commons under open licences and were cropped and resized. Authors, licences and links are in [photos/CREDITS.md](photos/CREDITS.md).

## License

The report, DAX and Power Query code are my own work, shared for viewing as a portfolio project. Photos keep their original licences, listed in [photos/CREDITS.md](photos/CREDITS.md). The dataset is not included.