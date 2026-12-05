<h3 align="center">Jared Mendez & Jesus Flores</h3>
<p align="center"><em>Exploring the Frequency, Duration, and Causes of Major U.S. Power Outages</em></p>


<h2>Introduction</h2>  

<p>Major power outages can disrupt communities, businesses, and essential services. Understanding how these outages vary across climate regions may help identify patterns in power grid reliability.</p>

<p>Our dataset, "Major Power Outages in the Continental U.S.," contains 1,534 recorded major outages between January 2000 and July 2016.</p>

<p><strong>Research Question:</strong> How do the frequency, duration, and causes of major power outages vary across climate regions? Are there patterns across different climate categories?</p>

<p>We will focus on variables such as climate region, climate category, outage duration, outage cause, and year.</p>

## Data Cleaning and Exploratory Data Analysis
### Data Cleaning

Before analyzing the dataset, we cleaned the data to focus on information relevant to our research question. The original data set contained 1,534 recorded major power outages across the continental United States.

We first removed a row containing measurement units rather than actual outage information. We then selected five relevant columns: YEAR, CLIMATE.REGION, CLIMATE.CATEGORY, OUTAGE.DURATION, and CAUSE.CATEGORY.

Next, we converted the year and outage duration columns into numerical values, removed observations with missing values in the selected columns, and excluded any negative outage durations. Then reset the DataFrame index.

After cleaning, our data set contained 1,461 observations and 5 columns, which means 63 observations were excluded from the case analysis.

Removing incomplete observations allowed us to compare outage characteristics using consistent information. But, excluding these observations could create bias if any of the missing values are associated with certain climate regions or outage characteristics.

### Univariate Analysis

We first examined the frequency of recorded 

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem
**Prediction Task:** Our goal is to predict the total duration of major power outages (`OUTAGE.DURATION`) in minutes) before power is restored. This is a regression problem because outage duration is a continuous numerical variable. Accurate predictions could help utility operators plan staffing and allocate resources more effectively.

**Available Information:** Our model uses information such as geographic location and month of the outage, which are known when the outage was reported. We also use climate information, assuming it is available at the time of prediction. We exclude the final outage cause and restoration time stamps because the information may not be available beforehand.

**Evaluation Metric:** We use Root Mean Squared Error (RMSE) to evaluate our model's performance. RMSE measures prediction error in minutes and has greater emphasis on bigger errors. This is appropriate because significant overestimations or underestimations of outage duration can affect resources and restoration planning.

## Baseline Model

## Final Model

### Final Model Results:
Using GridSearchCV, the best regularization parameter for Ridge Regression was alpha = 100. Our final model achieved a test RMSE of 6,098.08 minutes, compared to 6,078.77 minutes for the baseline model.

The final model performed slightly worse, since its RMSE increased by 19.30 minutes. This means that adding season and climate-region interactions did not improve predictions on the test set. Even though we picked these features because seasonal weather conditions and regional climate differences could possibly affect outage durations. So the results suggest that climate information alone may not be enough for accurately predicting outage duration.

## Fairness Analysis
### Fairness Analysis: Cold vs. Warm Climate Categories

We will investigate whether our final model predicts outage durations equally well for cold and warm climate categories.

Null Hypothesis: The final model's prediction errors have the same distribution for cold and warm climate categories.

Alternative Hypothesis: The final model's has a higher RMSE for cold climate categories than for warm climate categories.

Evaluation Metric: Root Mean Squared Error (RMSE).

Test Statistic: RMSE for cold-category outages minus RMSE for warm-category outages.

We will use a permutation test with a significance level of 0.05 to investigate whether the model performs worse for cold-category outages.

### Fairness Analysis Results

Our final model had an RMSE of 3.565.66 minutes for cold0category outages and 7,042.99 minutes for warm-category outages. The observed differenced (cold minus warm) was -3477.32 minutes. 

Our permutation test produced a p-value of 0.9915. Since this is greater than our significance level of 0.05, we fail to reject the null hypothesis. There is insufficient evidence that our model performs worse for cold category outages than warm category outages. 

But, the higher RMSE for warm-category outages suggest that prediction accuracy may be different across climate categories. Our one-sided test does not establish whether the model performs significantly worse for warm category outages. 
