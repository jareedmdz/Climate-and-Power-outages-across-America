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

We first removed a row containing measurement units rather than actual outage information. We then selected five relevant columns: YEAR, CLIMATE.REGION, CLIMATE.CATEGORY, OUTAGE.DURATIOON, and CAUSE.CATEGORY.

Next, we converted the year and outage duration columns into numerical values, removed observations with missing values in the selected columns, and excluded any negative outage durations. Then reset the DataFrame index.

After cleaning, our data set contained 1,461 observations and 5 columns, which means 63 observations were excluded from the case analysis.

Removing incomplete observations allowed us to compare outage characteristics using consistent information. But, excluding these observations could create bias if any of the missing values are associated with certain climate regions or outage characteristics.

### Univariate Analysis

We first examined the frequency of recorded 

## Assessment of Missingness

## Hypothesis Testing

## Framing a Prediction Problem

## Baseline Model

## Final Model

## Fairness Analysis
