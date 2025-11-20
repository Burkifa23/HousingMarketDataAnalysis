## Task 1: Data Analysis

This phase dives deep into understanding the structure and integrity of the dataset. It
begins with an exploratory analysis of the dataset's overall layout and characteristics.
The dataset used in this project is sourced from a CSV file containing the following
variables.

. Crime.Rate: Local crime rate per capita

. Average.Rooms: Average number of rooms in homes

. Public. Transport.Access: Proximity to public transport

. Number.of.Schools: Number of local schools

. Median.Home.Value: Median value of homes

In this initial phase, you must perform exploratory data analysis, compute descriptive
statistics, perform correlation analysis, and finally deal with missing values. You must
have a description of the dataset and determine the mean, mode, and median of all
numerical variables using R. Additionally, you must compute the correlation between each
variable pair and fill in any missing values in the data set using the median value.

1. Data Loading - Start by loading the data from the CSV file into the provided
skeleton of your R script.

2. Initial Data Exploration -You can conduct some initial data exploration to
understand the data. Use the functions summary, head, and tail to get an insight
into the data structure and variables. And feel free to inspect specific cells.

3. Descriptive Statistics Computation - In this step, you'll perform descriptive
statistics of the data. You'll need to compute the mean, mode, and median for all
variables. You can use the mean and mode functions in R, but you must
implement your own mode function.

1. Correlation Analysis - Compute the correlation between each variable pair and
display the results. Additionally, find the pair with the highest correlation. You can
use the functionality of R to compute the correlation.

2. Missing Data Imputation - Check the data set for missing values. If any, you must
replace them with the median value. You can use the mutate_all() function to
replace all missing values in the data set.

Here, vital statistics like mean and standard deviation provide insights into the data's
central tendencies and spread. Moreover, cleaning ensures removing or imputing any
missing or inconsistent data, thereby setting a solid foundation for subsequent analytical
and visualization tasks.

## Task 2: Data Visualization

Using the power of the ggplot2 library, plot a histogram of the median home values to
understand the distribution of house prices. The visualization will help stakeholders get a
quick insight into the range and frequencies of home values.

To create a histogram in R, you can use the geom_histogram() function, where you
must specify bins = 9 to create a histogram with nine bins. Additionally, you can
follow these optional styling steps:

1. Fill = "darkcyan"

2. Color = "white"

3. Alpha = 0.7

For the labs:

1. Title = "Distribution of Median Home Values"

2. X = "Median Home Value"

3. Y = "Frequency"

For the theme

1. Theme_minimal()

## Task 3: Hypothesis Testing

At this point in the analysis, we've seen the descriptive statistics and visualized critical
aspects of the data. We now turn to hypothesis testing and wish to understand the impact
of crime rates on median home values. With that in mind, we formulate a null and
alternative hypothesis in this part and provide a clear objective for the analysis.

Objective: Determine if there's a statistically significant difference in the median home
values of areas with high crime rates compared to areas with low crime rates.
Null Hypothesis (HO): The median home values are the same for areas with high and low
crime rates.
Alternative Hypothesis (H1): The median home values differ for areas with high crime
rates compared to areas with low crime rates.

You must perform a statistical test in R and decide whether you can reject the null
hypothesis.

Procedure:

1. Define high and low crime rates: This could be based on the median or mean value
of the Crime.Rate variable or any other appropriate threshold. For example, areas
with Crime.Rate above the median could be considered high crime areas and
below the median as low crime areas.

2. T-test: Conduct a Two-Sample Independent T-test to compare the mean
Median.Home.Value between the two groups.

3. Interpret Results:

Considerations:

Assumptions: Assume that the two populations have equal variances. You can then
perform a Two-Sample Independent T-Test (Population Variances Are Unknown but
Assumed Equal) and use the following R code to complete the test in R.

t_test_result &lt ;- t.test(variable ~ group, data = your_data, var.equal = TRUE)

Testing for Homogeneity

To assume that the two populations have equal variances, you could perform Levene's
test-an optional step beyond the course's scope. The test itself can be easily performed
in R with the following code:

levene_test &lt ;- leveneTest(Median.Home.Value ~ Crime.Category, data = data)
print(levene_test)
# If the p-value is &lt; 0.05 for the Levene's test, then variances between the groups are not equal.

## Task 4: Linear Regression

In the final part of the project, we'll utilize R's predictive powers and implement a simple
linear regression. We aim to predict the median house price using the most potent
predictor in the dataset, which we've established during our analysis.

Additionally, we can create a regression scatter plot using ggplot2() , which will help
visualize the results. As a last step, we must analyze the results of the regression.

Simple Linear Regression

We must predict the median house price using the average room size. Create a model
where you store the results of the Im function and print the results of the model using the
summary function.

Regression Scatter Plot

Additionally, you can create a regression scatter plot using the Im model to visualize the
relationship between the two variables better.

You must create a scatter plot that visualizes the relationship between Average. Rooms
and Median.Home.Value. The plot also includes a red linear regression line, indicating
the trend in the relationship between these two variables.

Note the following step-by-step guide to create the plot.

1. Setting p the Plot

Initialize the plot using the ggplot() function. The data frame data is specified as the
source of the data, and the aesthetic mappings ( aes() ) indicate that the x-axis will
represent the Average.Rooms and the y-axis will illustrate the Median.Home. Value

1. Scatter Points

geom_point( alpha=0.6)


Use geom_point () to add scatter points to the plot. Use alpha=0.6 to set the
transparency of the points, making them somewhat translucent. This can help in
visualizing overlapping data points.

1. Linear Regression Line

To add a linear regression line to the plot, you can use geom_smooth() . The arguments
accomplish the following:

1. Labels and Titles

We'll use the labs() parameter for the labels and title for the plot. The title is set to
Regression Scatter Plot of Average Rooms vs Median Home Value, and the x and y-axis
labels are set to Average Rooms and Median Home Value, respectively.

1. Theme

To apply a minimalistic theme to the plot-which provides a clean and straightforward
look-we can use theme_minimal()