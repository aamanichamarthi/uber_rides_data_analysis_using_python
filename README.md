# uber_rides_data_analysis_using_python


The project analyzes a dataset of Uber rides to understand various trends and patterns. The analysis is performed using Python libraries such as pandas, numpy, matplotlib, and seaborn.

Dataset
The dataset used in this analysis is named UberDataset.csv. It contains the following columns:

START_DATE: The date and time when the ride started.

END_DATE: The date and time when the ride ended.


CATEGORY: The category of the ride, which can be either 'Business' or 'Personal'.

START: The starting location of the ride.

STOP: The destination of the ride.

MILES: The distance of the ride in miles.


PURPOSE: The purpose of the trip, such as 'Meal/Entertain', 'Errand/Supplies', 'Meeting', or 'Customer Visit'.

Analysis and Visualizations
The analysis includes data cleaning and manipulation, followed by several visualizations to highlight key findings.

Data Cleaning and Preprocessing
The following steps were taken to prepare the data for analysis:

Imported necessary libraries: pandas, numpy, matplotlib.pyplot, and seaborn.

Loaded the UberDataset.csv file into a pandas DataFrame.

The PURPOSE column, which contains missing values, was filled with the placeholder "NOT".

The START_DATE and END_DATE columns were converted to datetime objects to enable time-based analysis.

The DataFrame was cleaned by removing rows with any missing values and duplicate rows.

New columns date and time were created from the START_DATE column.

The time column was used to create a new categorical column day-night with bins for 'Morning', 'Afternoon', 'Evening', and 'Night'.

The CATEGORY and PURPOSE columns were converted to one-hot encoded features for numerical analysis.

A MONTH column was created from the START_DATE and mapped to month labels (e.g., 'Jan', 'Feb').

Visualizations and Findings
Ride Categories and Purposes: Bar plots were generated to show the count of rides by CATEGORY and PURPOSE. The majority of the rides are for 'Business' purposes. 'Meeting' is the most frequent purpose, followed by 'Meal/Entertain' and 'Errand/Supplies'.

Rides by Time of Day: A bar plot visualizes the number of rides in different time periods (day-night). The data shows that most rides occur in the 'Afternoon' and 'Night' periods.

Correlation Heatmap: A heatmap was created to show the correlation between numerical features.

Miles Distribution: Box plots and a distribution plot were used to analyze the MILES data. A box plot of all miles values reveals a long tail of high-mileage trips. A separate box plot was generated for trips under 100 miles to better visualize the distribution of shorter trips. The distribution plot for trips under 40 miles shows that the majority of trips are short, with the highest frequency occurring between 0 and 5 miles.
