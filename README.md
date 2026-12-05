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

After cleaning, our data set contained 1,471 observations and 5 columns, which means 63 observations were excluded from the case analysis.

Removing incomplete observations allowed us to compare outage characteristics using consistent information. But, excluding these observations could create bias if any of the missing values are associated with certain climate regions or outage characteristics.

**First Five Rows of the Cleaned Dataset**

|   YEAR | CLIMATE.REGION     | CLIMATE.CATEGORY   |   OUTAGE.DURATION | CAUSE.CATEGORY     |
|-------:|:-------------------|:-------------------|------------------:|:-------------------|
|   2011 | East North Central | normal             |              3060 | severe weather     |
|   2014 | East North Central | normal             |                 1 | intentional attack |
|   2010 | East North Central | cold               |              3000 | severe weather     |
|   2012 | East North Central | normal             |              2550 | severe weather     |
|   2015 | East North Central | warm               |              1740 | severe weather     |

### Univariate Analysis

We first examined the frequency of recorded major power outages across climate regions and the distribution of outage durations.

<iframe src="outage-frequency.html" width = "100%" height="500" frameborder="0"></iframe>

### Number of Major Power Outages by Climate Region:
The Northeast had the highest number of recorded major power outages (344), then South at (218), West at (205). In comparison, the West North Central region had the fewest outages (16). 

These results show that the number of recorded major outages differs considerably across climate regions. However, these counts are not adjusted for population size, reporting differences, or the number of customers. 

### Distribution of Major Power Outage Durations:

The distribution of outage durations is very skewed to the right. Most outages lasted roughly short periods, while a small amount lasted significantly longer. Some outages exceeded 1,000 hours, showing that there we're some extreme outage durations.

### Bivariate Analysis

We next investigated the relationship between climate region and outage duration, as well as the relationship between climate region and outage cause.

<iframe src="outage-duration-region.html" width = "100%" height="500" frameborder="0"></iframe>

### Outage Duration by Climate Region:
Outage durations varied across climate regions. East North Central had the highest median duration 3,120 minutes, with an average duration of approximately 5,352 minutes. Several regions also contained extreme outliers, including one outage in East North Central lasting 108,653 minutes.

These results suggest that both typical outage durations and extreme events vary across regions.

### Causes of Major Power Outages by Climate Region

Severe weather is the most common cause of power outages in several regions, including Northeast, South, and Central regions. Although, intentional attacks were more common in regions such as the Northwest and Southwest. 

These differences show that the distribution of outages causes varies geographically.

## Interesting Aggregates

To further investigate regional differences, we grouped outages by climate region and calculated the number of recorded outages, average outage duration, and median outage duration.

** Outage Frequency and Duration by Climate Region** 

| CLIMATE.REGION     |   Number_of_Outages |   Average_Duration |   Median_Duration |
|:-------------------|--------------------:|-------------------:|------------------:|
| Central            |                 191 |            2701.13 |            1199   |
| East North Central |                 137 |            5352.04 |            3120   |
| Northeast          |                 344 |            2991.66 |             868   |
| Northwest          |                 122 |            1284.5  |             246.5 |
| South              |                 218 |            2846.1  |             962   |
| Southeast          |                 150 |            2217.69 |            1061   |
| Southwest          |                  88 |            1566.14 |              73   |
| West               |                 205 |            1628.33 |             274   |
| West North Central |                  16 |             696.56 |              59.5 |


The Northeast had the highest number of outages (344), while East North Central had the longest average duration 5,352.04 minutes. and median duration (3,120 minutes). West North Central had the fewest recorded outages (16) and the shortest median duration (59.5 minutes). The large differences between some regional averages and medians suggest that unusually long outages influence averages. 

We also compared outage causes across cold, normal, and warm climate categories. Severe weather was the most frequently recorded cause of outages across all three categories, with 237 outages during cold conditions, 351 during normal conditions, and 152 during warm conditions. Intentional attacks were the second most common cause in each category. 

**Outage Causes across Climate Categories**

| CLIMATE.CATEGORY   |   equipment failure |   fuel supply emergency |   intentional attack |   islanding |   public appeal |   severe weather |   system operability disruption |
|:-------------------|--------------------:|------------------------:|---------------------:|------------:|----------------:|-----------------:|--------------------------------:|
| cold               |                  17 |                      18 |                  117 |          15 |              22 |              237 |                              36 |
| normal             |                  28 |                      17 |                  225 |          17 |              34 |              351 |                              56 |
| warm               |                  10 |                       3 |                   61 |          12 |              13 |              152 |                              30 |

These findings emphasize how outage frequency, duration, and causes vary across climate regions and climate categories.

## Assessment of Missingness
### Missingnesss Dependency

We investigated the missingnesss of `OUTAGE.DURATION`, which has 58 missing values. We will compare its missingness against other variables using permutation tests to check whether the missingess appears to depend on observed information.

### Missingness vs. Climate Region
We will first investigate whether missing outage durations are associated with `CLIMATE.REGION`. We will calculate the percentage of missing outage durations for each region and visualize the differences using a bar chart. Then finally conduct a permutation test.

Null Hypothesis: The missingess of `OUTAGE.DURATION` is independent of `CLIMATE.REGION`.

Alternative Hypothesos: The missingness of `OUTAGE.DURATION` depends on `CLIMATE.REGION`.

Test Statistic: Total Variation Distance (TVD)  between the climate-region distributions for outages with missing and nonmissing durations.

The observed TVD was 0.2535, with a permutation test p-value of 0.0056. Since the p-value is less than 0.05, we reject the null hypothesis. This shows evidence that missing outage durations are associated with climate region, suggesting that the missingess is not MCAR with respect to this variable.

### Missingness vs. Year
We will also investigate whether the missingness of `OUTAGE.DURATION`depends on Year using a permutation test.

Null Hypothesis: The missingness of `OUTAGE.DURATION` is independent of YEAR.

Alternative Hypothesis: The missingness of `OUTAGE.DURATION` depends on YEAR.

Test Statistic: The absolute difference in mean year between outages with missing and nonmissing durations.

The observed difference in mean year was 0.2494, with a permutation test p-value of 0.6286. Since the p-value is greater than 0.05, we fail to reject the null hypothesis. There is insufficent evidence that outage-duration missingess depends on the year of the outage, based on this test.

### NMAR Analysis

Some missing values in `OUTAGE.DURATION` could potentially be Not Missing At Random (NMAR). For example, unusually long outcomes can be more difficult to document accurately, making their durations more likely to not be reported. In this situation, the probability of missingness would depend on the actual unobserved outage duration.

However, we can't confirm NMAR from the observed data alone. Information like utility restoration records or outage reporting procedures, could help determine whether missing durations are related to their true values. This type of information might explain the missingness through observed variables, making a MAR assumption more reasonable.

<iframe src= "missingness-by-region.html" width ="100%" height="500" frameborder="0"></iframe>
 
## Hypothesis Testing

**Null hypothesis:** Cold and warm-category outages have the same duration distribution, so their labels are exchangeable with respect to duration.

**Alternative hypothesis:** Cold and warm-category outages differ in mean duration.

**Test statistic:** The absolute difference in sample mean durations, in minutes. We take the absolute value to test for a difference in either direction. We use the mean because very long outages contribute to average restoration time. We compare cold and warm only and use a significance level of \(\alpha = 0.05\).

We conducted a two-sided permutation test to compare the mean outage durations between cold and warm climate categories, using a significance level of 0.05.

Outages in the cold climate category had a mean duration of 2,659.75 minutes, compared to 2,828.65 minutes for warm-category outages. The observed absolute difference in means was 168.91 minutes.

After 10,000 permutations, the test produced a p-value of 0.7445.

Since the p-value is greater than 0.05, we fail to reject the null hypothesis. There is insufficient statistical evidence that the mean duration of major power outages differs between cold and warm climate categories.

We chose this test because it directly compares outage durations across two climate categories without assuming a particular distribution of outage durations.

## Framing a Prediction Problem
**Prediction Task:** Our goal is to predict the total duration of major power outages (`OUTAGE.DURATION`) in minutes before power is restored. This is a regression problem because outage duration is a continuous numerical variable. Accurate predictions could help utility operators plan staffing and allocate resources more effectively.

**Available Information:** Our model uses information such as geographic location and month of the outage, which are known when the outage was reported. We also use climate information, assuming it is available at the time of prediction. We exclude the final outage cause and restoration time stamps because the information may not be available beforehand.

**Evaluation Metric:** We use Root Mean Squared Error (RMSE) to evaluate our model's performance. RMSE measures prediction error in minutes and has greater emphasis on bigger errors. This is appropriate because significant overestimations or underestimations of outage duration can affect resources and restoration planning.

## Baseline Model

We developed a baseline model using Ordinary Least Squares Linear Regression to predict outage duration. The model uses two categorical features: `CLIMATE.REGION` and `CLIMATE.CATEGORY`. Both variables are nominal, meaning they represent categories without a numerical ordering. 

We applied OneHotEncoder to convert these categorical features into numerical representations and combined preprocessing and regression into a single sklearn Pipeline.

To evaluate the model's ability to generalize to unseen data, we used an 80% training and 20% testing split, stratified by climate category. We evaluated its performance using RMSE.

**Baseline Model Results:** The baseline got a test RMSE of 6,078.77 minutes (101.31 hours), compared with 6,165.10 minutes for a model that always predicts the training mean predicting the training mean. 

The baseline reduced RMSE by only about 1.4% compared with the mean-only model. Although it performed slightly better, the prediction errors are still large, suggesting that climate region and climate category alone are insufficient for accurately predicting outage durations.

## Final Model

Our final model used Ridge Regression with two engineered features. First, we created a season variable from the outage month to capture potential seasonal differences in outage duration. Secondly, we created an interaction between climate region and climate category to account for regional differences in climate-related outage patterns.

We used OneHotEncoder to encode categorical features and combined feature engineering, preprocessing, and regression into a single sklearn Pipeline. We then used GridSearchCV with three-fold cross-validation to select the best regularization parameter, alpha, from 0.1, 1, 10, 100, and 1000.

The final model was evaluated on the same held-out test set as the baseline, allowing us to compare their predictive performance using RMSE.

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

Our final model had an RMSE of 3.565.66 minutes for cold-category outages and 7,042.99 minutes for warm-category outages. The observed differenced (cold minus warm) was -3477.32 minutes. 

Our permutation test produced a p-value of 0.9915. Since this is greater than our significance level of 0.05, we fail to reject the null hypothesis. There is insufficient evidence that our model performs worse for cold category outages than warm category outages. 

But, the higher RMSE for warm-category outages suggest that prediction accuracy may be different across climate categories. Our one-sided test does not establish whether the model performs significantly worse for warm category outages. 
