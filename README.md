# Airfare Price Prediction

How well can route, schedule and booking lead time predict a SpiceJet economy fare? **K-nearest neighbors reduced validation RMSE by 30.2%** compared with linear regression across the same 3,604 validation listings.

[Portfolio case study](https://nelsonpham64.github.io/airfare-project.html) · [Excel workbook](data/Airfare.xlsx) · [Validation metrics (CSV)](results/model-comparison.csv)

## My contribution

I’m Nelson Pham. I led data preparation and predictive modeling for this ISDS 474 group project in Excel using XLMiner (Analytic Solver Data Science). I worked with my professor to reduce the original EaseMyTrip dataset of 300,261 listings to a subset our setup could process. The workbook starts with 9,011 SpiceJet economy listings, so the results may not generalize to other airlines or cabin classes.

## Model comparison

| Model | Validation RMSE (INR) ↓ | Validation R² ↑ | Workbook sheet |
| --- | ---: | ---: | --- |
| Multiple linear regression | ₹2,534.45 | 28.89% | LinReg_ValidationScore3 |
| Regression tree (fully grown) | ₹2,202.54 | 46.29% | RT_ValidationScore1 |
| **Nearest neighbors (k = 9)** | **₹1,770.20** | **65.31%** | KNNP_ValidationScore |

The original slides attribute the tree’s validation scores to linear regression. The table uses the saved scoring sheets. RMSE measures error in rupees and gives larger misses more weight.

![XLMiner settings and validation results for k from 1 through 10](images/airfare-knn.png)

## Data and screenshots

The [original listings](data/flights.csv) and [encoded predictors and prices](data/encoded.csv) contain all 9,011 observations used for modeling. The compact Excel workbook includes both datasets and a validation summary. It omits the add-in’s generated reports and stored models.

![Distribution plots for duration, price and days until departure](images/distributions.png)

## Follow the analysis

The steps below document the original Excel workbook. Sheet names are included to trace the reported results. The report names below refer to the original XLMiner run.

1. Compare **Clean_Dataset (Original)** with **Dataset (Cleaned)**. I reviewed missing values and unusual fares, retained plausible extremes and excluded row ID and flight number from modeling. Airline and cabin class were constant.
2. Review **Correlation Table**. The 21 predictors include 19 binary indicators for route, departure and arrival times, and stops, plus duration and days until departure. Night and late-night arrivals share the same encoding.
3. Inspect **STDPartition**. I used a random 60/40 split with seed 12345, training on 5,407 listings and validating on 3,604.
4. Compare the linear regression baseline with forward, backward and stepwise selection. Each returned the same validation scores. For CART, I examined the full, best-pruned and minimum-error trees.
5. Open **KNNP_Output**. I standardized predictors and compared k from 1 to 10. Nine neighbors gave the lowest validation RMSE. Since this split also informed model selection, an independent test set would be needed to assess performance on new fares.

## What the tree revealed

The first split in **RT_BestTree1** separated departures within 14 days (average training fare ₹8,122) from departures at least 15 days away (₹5,313). This association helps explain the predictive value of booking time. It does not establish how much a traveler would save by booking the same flight earlier.

![Regression tree showing the booking window and duration splits](images/regression-tree.png)

Screenshots from our ISDS 474 group presentation, slides 7, 14 and 19.
