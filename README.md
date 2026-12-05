by **Pavel Kozhuharov**

---

## Introduction

When the power goes out, the first question everyone asks is *how long will it last?* This project uses a dataset of **1,534 major power outages** in the continental U.S. from January 2000 to July 2016, collected by Purdue University's LASCI lab. Each row is one outage, with information about when and where it happened, what caused it, how severe it was, and the climate, electricity use, economy and land use of the affected state.

**The question:** *What characteristics of a major power outage, especially its cause, are associated with how long it lasts?*

Duration is what people feel most directly: food spoils, medical equipment needs backup power, businesses close. If we know which kinds of outages tend to run long, utilities can give better restoration estimates and stage repair crews ahead of time. Later, we use these characteristics to **predict how long an outage will last** from what is known when it begins.

The columns most relevant to this question are:

| Column | Description |
|---|---|
| `YEAR`, `MONTH` | Year and month the outage occurred |
| `U.S._STATE` | State where the outage occurred |
| `CLIMATE.REGION` | U.S. climate region (one of 9 defined by NOAA) |
| `ANOMALY.LEVEL` | Oceanic Niño Index: El Niño/La Niña sea-surface temperature anomaly for the season |
| `CLIMATE.CATEGORY` | Climate episode for the season: `warm`, `cold` or `normal` |
| `OUTAGE.START.DATE`, `OUTAGE.START.TIME` | When the outage began |
| `OUTAGE.RESTORATION.DATE`, `OUTAGE.RESTORATION.TIME` | When power was restored to all customers |
| `CAUSE.CATEGORY` | Category of event that caused the outage |
| `CAUSE.CATEGORY.DETAIL` | More detailed description of the cause |
| `OUTAGE.DURATION` | Duration of the outage, in minutes |
| `CUSTOMERS.AFFECTED` | Number of customers affected |
| `DEMAND.LOSS.MW` | Peak demand lost during the outage, in megawatts |
| `TOTAL.CUSTOMERS` | Number of electricity customers in the state that year |
| `POPDEN_URBAN` | Population density of the state's urban areas (people per square mile) |
| `POPPCT_URBAN` | Percent of the state's population living in urban areas |

---

## Data Cleaning and Exploratory Data Analysis

### Data Cleaning

Utilities report major disturbances to the U.S. Department of Energy, and this dataset combines those reports with state-level climate and economic data. That data generating process guided the cleaning:

1. **Loaded the Excel file properly.** The sheet has description rows above the header, a label column on the left and a units row under the header. We dropped all of these.
2. **Combined dates and times.** The start and restoration times are each split across a date column and a time column. We combined each pair into a single timestamp, `OUTAGE.START` and `OUTAGE.RESTORATION`.
3. **Kept the reported duration.** Recomputing duration as restoration minus start matches `OUTAGE.DURATION` except in 31 rows, each off by exactly 60 minutes. That's daylight saving time, so the reported duration is the more accurate one.
4. **Treated zeros in severity columns as missing.** A *major* outage with a duration of 0 minutes, 0 customers affected or 0 MW of demand lost isn't plausible. In every 0-minute outage, the start and restoration timestamps are identical, which points to a value that was never filled in. Most of these rows are vandalism reports. We replaced these zeros with missing values so they don't drag averages toward 0.
5. **Added `DURATION.HOURS`**, since durations in minutes are hard to read (the longest outage lasted over 100,000 minutes).

Here are the first few rows of the cleaned data, for the most relevant columns:

|   OBS | U.S._STATE   | CLIMATE.REGION     | OUTAGE.START        | CAUSE.CATEGORY     |   OUTAGE.DURATION |   CUSTOMERS.AFFECTED |   DEMAND.LOSS.MW |
|------:|:-------------|:-------------------|:--------------------|:-------------------|------------------:|---------------------:|-----------------:|
|     1 | Minnesota    | East North Central | 2011-07-01 17:00:00 | severe weather     |              3060 |                70000 |              nan |
|     2 | Minnesota    | East North Central | 2014-05-11 18:38:00 | intentional attack |                 1 |                  nan |              nan |
|     3 | Minnesota    | East North Central | 2010-10-26 20:00:00 | severe weather     |              3000 |                70000 |              nan |
|     4 | Minnesota    | East North Central | 2012-06-19 04:30:00 | severe weather     |              2550 |                68200 |              nan |
|     5 | Minnesota    | East North Central | 2015-07-18 02:00:00 | severe weather     |              1740 |               250000 |              250 |

### Univariate Analysis

<iframe src="assets/duration-histogram.html" width="800" height="450" frameborder="0"></iframe>

Outage duration is extremely right-skewed. Half of all major outages are over within about 14.5 hours, but a long tail runs past a week, and the longest lasted about 75 days.

<iframe src="assets/cause-counts.html" width="800" height="450" frameborder="0"></iframe>

Severe weather causes about half of all major outages, and intentional attacks (mostly vandalism) are the second most common cause. The other five causes each account for under 10% of outages.

<iframe src="assets/outages-by-state.html" width="800" height="450" frameborder="0"></iframe>

California has by far the most major outages, followed by Texas, Washington and Michigan. Part of this is size: states with more people and more grid infrastructure have more chances for an outage to cross the "major" reporting threshold.

### Bivariate Analysis

<iframe src="assets/duration-by-cause.html" width="800" height="450" frameborder="0"></iframe>

Cause and duration are strongly related. Fuel supply emergencies and severe weather have the longest typical outages (medians of about 66 and 41 hours), while intentional attacks and islanding are usually resolved within a couple of hours. (The y-axis is on a log scale so that both short and very long outages are visible.)

### Interesting Aggregates

| Cause                         |   Outages |   Median hours |   Mean hours |   Median customers affected |   Customer count recorded |
|:------------------------------|----------:|---------------:|-------------:|----------------------------:|--------------------------:|
| fuel supply emergency         |        51 |           66   |        224.7 |                           1 |                         1 |
| severe weather                |       763 |           41.1 |         65   |                      111600 |                       708 |
| public appeal                 |        69 |            7.6 |         24.5 |                       15800 |                        10 |
| equipment failure             |        60 |            3.7 |         30.8 |                       47000 |                        29 |
| system operability disruption |       127 |            3.7 |         12.5 |                       69000 |                        83 |
| intentional attack            |       418 |            1.5 |          8.7 |                        2500 |                        19 |
| islanding                     |        46 |            1.3 |          3.3 |                        4300 |                        29 |

For every cause, the mean duration is well above the median, confirming the right skew. Severe weather combines a long typical duration with by far the most customers affected. (The fuel supply emergency median of 1 customer comes from the only such outage with a recorded customer count.) The last column shows that the number of customers affected is recorded for most severe-weather outages but rarely for other causes, which we investigate in the next section.

---

## Assessment of Missingness

### NMAR Analysis

We believe `DEMAND.LOSS.MW`, the peak demand lost during an outage, is likely **NMAR** (not missing at random). It's missing for 901 of the 1,534 outages, and whether it's recorded probably depends on the value itself.

Measuring the megawatts lost takes load-metering data. Utilities watch this closely for large, transmission-level events, but often don't have it for smaller, local outages. Outages also get reported for reasons other than lost load, such as vandalism or many customers losing power, and in those reports the demand-loss field is easy to leave blank when the loss was small. Both mechanisms make **small demand losses more likely to be missing**.

To make this missingness MAR, we would want data that explains *why* a value wasn't recorded: for example, which reporting threshold each outage crossed (lost load, number of customers, or a physical attack), or whether the utility has automated load metering on the affected part of the grid.

### Missingness Dependency

`CUSTOMERS.AFFECTED` is missing for 655 of the 1,534 outages (43%). We ran permutation tests to see whether its missingness depends on `CAUSE.CATEGORY` and on `CLIMATE.CATEGORY`. Both are categorical, so the test statistic is the **total variation distance (TVD)** between the column's distribution when `CUSTOMERS.AFFECTED` is missing and when it isn't, with 5,000 shuffles of the missingness indicator and a significance level of 0.05.

**Cause of the outage.**
- **Null hypothesis:** The distribution of `CAUSE.CATEGORY` is the same whether or not `CUSTOMERS.AFFECTED` is missing.
- **Alternative hypothesis:** The distribution of `CAUSE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.

<iframe src="assets/missingness-by-cause.html" width="800" height="450" frameborder="0"></iframe>

The observed TVD is **0.756**, while the largest TVD in 5,000 shuffles was only 0.120, so the p-value is essentially 0. We **reject the null hypothesis**: the missingness of `CUSTOMERS.AFFECTED` depends on `CAUSE.CATEGORY`. About 61% of outages with a missing customer count are intentional attacks, compared to about 2% of those where it's recorded. Storms knock out power to many customers, and utilities count them carefully, while vandalism reports often involve little customer impact and leave the field blank.

<iframe src="assets/missingness-cause-null.html" width="800" height="450" frameborder="0"></iframe>

**Climate episode.**
- **Null hypothesis:** The distribution of `CLIMATE.CATEGORY` is the same whether or not `CUSTOMERS.AFFECTED` is missing.
- **Alternative hypothesis:** The distribution of `CLIMATE.CATEGORY` is different when `CUSTOMERS.AFFECTED` is missing.

<iframe src="assets/missingness-by-climate.html" width="800" height="450" frameborder="0"></iframe>

The observed TVD is only **0.026**, with a p-value of about **0.49**. We **fail to reject the null hypothesis**: there's no evidence that the missingness of `CUSTOMERS.AFFECTED` depends on whether the season was a warm, cold or normal climate episode, which makes sense, since El Niño and La Niña have nothing to do with how a utility fills out its report.

---

## Hypothesis Testing

The box plot above suggests severe-weather outages last much longer than other outages. We tested whether that difference could be due to chance.

- **Null hypothesis:** Outages caused by severe weather and outages from all other causes come from the same distribution of duration. The observed difference in mean duration is due to random chance.
- **Alternative hypothesis:** Outages caused by severe weather last longer, on average, than outages from other causes.
- **Test statistic:** mean duration of severe-weather outages minus mean duration of all other outages. The alternative has a direction, so we use the signed difference.
- **Significance level:** 0.05.

We ran a permutation test with 10,000 shuffles of the "severe weather" label, using the 1,398 outages with a recorded duration.

<iframe src="assets/hypothesis-test-null.html" width="800" height="450" frameborder="0"></iframe>

Severe-weather outages lasted about **2,400 minutes (40 hours) longer** on average. None of the 10,000 shuffled differences came close (the largest was about 1,200 minutes), so the **p-value is below 0.0001**. We **reject the null hypothesis**: the data are consistent with severe-weather outages lasting longer on average than outages from other causes. This doesn't show that severe weather *causes* the longer outages. The data are observational, and severe-weather outages also differ in other ways, such as affecting more customers and clustering in certain regions and seasons.

---

## Framing a Prediction Problem

**Prediction problem:** predict how long a major power outage will last. This is a **regression** problem. The response variable is the **base-10 log of `OUTAGE.DURATION`** (in minutes).

**Why duration?** It's what people care most about during an outage, and the analysis above shows it varies a lot with cause and location. An estimate made when an outage starts would help utilities plan crews and give customers realistic restoration times.

**Why the log?** Durations range from 1 minute to about 75 days, and errors are naturally *relative*: being off by 3 hours is a huge miss for a 1-hour outage but trivial for a 2-week one. On the raw scale, the longest 1% of outages account for 64% of the squared deviation in duration, so any squared-error metric would judge a model almost entirely on a few extreme events. On the log scale, the distribution is much more symmetric:

<iframe src="assets/log-duration-histogram.html" width="800" height="450" frameborder="0"></iframe>

**Time of prediction.** We make the prediction **when the outage begins**. At that point we know what caused it, where and when it started, the season's climate conditions, and the state's characteristics. We do *not* know the restoration time, the final number of customers affected, or the demand lost, so these aren't used as features.

**Evaluation metric: RMSE** on the log10 scale. It's in the same units as the response, and `10 ** RMSE` is easy to interpret as the factor by which predictions are typically off. We chose it over **MAE** because squaring the errors penalizes large misses more: predicting 2 hours for a 2-day outage is far more harmful than being off by a factor of 1.5. We also report **R²**.

---

## Baseline Model

The baseline is a **linear regression** with two features, both **nominal**:

- `CAUSE.CATEGORY` (7 categories), one-hot encoded
- `CLIMATE.REGION` (9 regions), one-hot encoded, with the few missing values filled in as `'Missing'`

That's **0 quantitative, 0 ordinal and 2 nominal features**. One category of each feature is dropped to avoid redundant columns. Imputation, encoding and the regression are all in a single `sklearn` `Pipeline`. We trained on 75% of the outages and held out the other 25% (350 outages) as a test set.

| Data | RMSE (log10) | Typical error factor | R² |
|---|---|---|---|
| Training set | 0.840 | 6.9 | 0.40 |
| Test set | 0.827 | 6.7 | 0.42 |

**Is it good?** It's a reasonable start, but not a good model. Its predictions are typically off by a factor of about 6.7. That beats always predicting the average duration (test RMSE 1.089, a factor of about 12), and training and test performance are similar, so it isn't overfitting. But it knows only the cause and region, nothing about timing or the specific type of event, and a linear model can't capture how the effect of a cause changes from region to region.

---

## Final Model

**Features.** We kept the baseline's two features and added more that are known when an outage starts:

- `MONTH`: outages in hurricane season or winter tend to come from bigger, longer-lasting storms.
- `YEAR`: reporting practices and grid investment change over time.
- `ANOMALY.LEVEL`: El Niño and La Niña change how severe storms are in many regions.
- `POPDEN_URBAN` and `TOTAL.CUSTOMERS`: the size and density of a state's grid affect how much damage storms do and how many repair crews are available.

We also **engineered two new features**, both inside the pipeline:

1. **`START.HOUR`**, the hour of the day the outage began. Damage is harder to find and repair in the dark, so outages that start at night may wait hours before crews can make real progress. The data agree:

| Start time        |   Outages |   Median hours |
|:------------------|----------:|---------------:|
| night (0-5)       |       218 |           28.6 |
| morning (6-11)    |       363 |            8   |
| afternoon (12-17) |       532 |            7   |
| evening (18-23)   |       285 |           22.3 |

2. **`DETAIL.GROUP`**, a broad type of event built from the free-text `CAUSE.CATEGORY.DETAIL` (hurricane, winter storm, thunderstorm/wind, vandalism, fuel shortage and so on), then one-hot encoded. `CAUSE.CATEGORY` lumps very different events together: within severe weather, hurricanes and winter storms cause much longer outages than thunderstorms. The type of event is known as soon as the outage begins.

| Type of event   |   Outages |   Median hours |
|:----------------|----------:|---------------:|
| flood           |         4 |          156.8 |
| fuel            |        25 |           60   |
| hurricane       |        73 |           60   |
| winter          |       137 |           59   |
| storm/wind      |       312 |           34.7 |
| unknown         |       442 |           12.7 |
| heat            |        10 |            7   |
| wildfire        |        23 |            6.1 |
| other           |        83 |            3.7 |
| attack          |       289 |            1.6 |

**Algorithm.** We used a **random forest regressor**, which can capture interactions (such as a cause whose effect depends on the region) and other nonlinear patterns. Because it's tree-based, the quantitative features don't need scaling.

**Hyperparameters.** We tuned `max_depth` (how complex each tree can get), `min_samples_leaf` (how many outages each prediction averages over) and `max_features` (how many features each split considers, which makes trees more varied) with `GridSearchCV`, using 5-fold cross-validation on the training set only. The best combination was **`max_depth=16`, `min_samples_leaf=2`, `max_features=0.33`**, with 300 trees.

**Performance on the same test set:**

| Model | RMSE (log10) | Typical error factor | R² |
|---|---|---|---|
| Baseline | 0.827 | 6.7 | 0.42 |
| **Final** | **0.729** | **5.4** | **0.55** |

The final model improves on the baseline: its predictions are typically off by a factor of about 5.4 instead of 6.7, and it explains 55% of the variance in log duration instead of 42%. It does fit the training data better than the test data (training RMSE 0.482), but cross-validation picked these settings because they did best on held-out data, and the test set confirms the improvement holds on unseen outages.

<iframe src="assets/predicted-vs-actual.html" width="800" height="450" frameborder="0"></iframe>

Points on the dashed line are perfect predictions. The biggest misses are outages that lasted only about a minute, almost all of them intentional attacks, where the model predicts anywhere from a couple of minutes to several hours.

---

## Fairness Analysis

Does the final model work equally well for outages in less-urban and more-urban states? Restoring power in rural areas can mean long drives to damaged lines, which could make durations there harder to predict.

- **Group X:** outages in **less-urban** states, where `POPPCT_URBAN` is below its median across all outages (84.05%). 153 test outages.
- **Group Y:** outages in **more-urban** states, at or above that median. 197 test outages.
- **Evaluation metric:** RMSE on the log10 scale.
- **Null hypothesis:** The model is fair. Its RMSE for less-urban and more-urban states is roughly the same, and any difference is due to random chance.
- **Alternative hypothesis:** The model is unfair. Its RMSE is higher for less-urban states.
- **Test statistic:** RMSE for less-urban states minus RMSE for more-urban states.
- **Significance level:** 0.05.

We ran a permutation test with 10,000 shuffles of the group labels on the test set.

<iframe src="assets/fairness-null.html" width="800" height="450" frameborder="0"></iframe>

The model's RMSE was **0.711** for less-urban states and **0.743** for more-urban states, a difference of **−0.032**. The **p-value is about 0.64**, so we **fail to reject the null hypothesis**: we don't have evidence that the model performs worse for outages in less-urban states. This doesn't prove the model is perfectly fair. With only 350 test outages, the test can only detect fairly large differences.
