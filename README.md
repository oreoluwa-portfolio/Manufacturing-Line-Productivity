# Manufacturing-Line-Productivity
🏭 Manufacturing Line Productivity, Downtime & Operational Efficiency Analysis

## Project Overview

This project focuses on analysing manufacturing line productivity, downtime activities, production duration, product efficiency, and operator performance.

The project was completed as part of the AnalystLab Africa Week 8 Data Analytics Assignment, with the aim of using data analytics to understand manufacturing operations, evaluate production performance, identify possible inefficiencies, and provide meaningful insights that can support better operational decisions.

Manufacturing organisations need to monitor how efficiently their production lines operate, how much time is spent producing different products, and how downtime affects overall productivity.

Through data cleaning, exploratory data analysis, calculations, and interactive dashboard development, this project transforms raw manufacturing records into meaningful information that can help stakeholders understand production activities and operational performance.

## Project Objectives

The major objectives of this project were to:

* Analyse manufacturing line productivity across different production dates.
* Calculate total production time and average production duration.
* Evaluate production performance across different product categories.
* Examine the contribution of individual operators to production activities.
* Analyse downtime and understand its impact on manufacturing operations.
* Evaluate product efficiency against minimum expected batch production time.
* Identify areas where production processes may require improvement.
* Present findings through an interactive Power BI dashboard.

## Dataset Description

The project uses manufacturing production records containing information about production dates, products, batches, operators, and production times.

The dataset includes fields such as:

Column	Description
Date	Date the production batch was processed
Product	Product manufactured
Batch	Unique batch identification number
Operator	Operator responsible for the batch
Start Time	Production commencement time
End Time	Production completion time
Actual Duration	Total time spent processing a batch
Downtime Minutes	Recorded downtime duration
Minimum Batch Time	Expected production time for a batch
Product Efficiency	Measure of production performance

Additional product and operational fields are used where available for the efficiency and downtime analysis.

 ## Data Cleaning and Preparation

Data preparation was an important part of this project because accurate analysis depends on consistent and reliable data.

The following activities were carried out:

* Inspected the dataset to understand its structure and columns.
* Checked data types and ensured that date and time fields were appropriately formatted.
* Removed unnecessary index columns.
* Reviewed production records for inconsistencies.
* Prepared production start and end datetime values.
* Calculated actual production duration in minutes.
* Handled production batches that crossed midnight.
* Checked calculated duration values for validity.
* Prepared the cleaned dataset for further analysis and Power BI visualization.

A special consideration was given to overnight production batches to ensure that production durations were calculated correctly rather than producing negative values.

## Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the manufacturing dataset and identify useful patterns.

The analysis focused on:

1. Production Analysis

* Total number of production batches.
* Total production time.
* Average production duration.
* Production activity across different dates.
* Production distribution across products.

2. Product Performance Analysis

* Production duration by product.
* Number of batches processed for each product.
* Average production time by product.
* Comparison of actual production duration with minimum expected batch time.
* Product efficiency evaluation.

3. Operator Performance Analysis

* Number of batches handled by each operator.
* Total production time by operator.
* Average production duration by operator.
* Comparison of production activities across operators.

4. Downtime Analysis

* Total recorded downtime.
* Average downtime duration.
* Downtime distribution across products.
* Downtime contribution by operational factor.
* Identification of factors associated with production delays.

5. Operational Efficiency

* Comparison of actual production duration with standard production time.
* Evaluation of gross and net production efficiency.
* Assessment of production time lost to recorded downtime.

📊 Power BI Dashboard Development

Microsoft Power BI was used to develop an interactive manufacturing performance dashboard.

The dashboard is designed to provide a clear overview of production activities and allow users to explore the data through different visualizations and interactive filters.

Dashboard Components

1. Production Overview

* Total production batches.
* Total production time.
* Average production duration.
* Daily production trend.
* Production time by product.

2. Product Performance

* Production time by product.
* Batch distribution by product.
* Average production duration.
* Minimum batch time comparison.
* Product efficiency.

3. Operator Performance

* Total batches handled by operators.
* Average production duration by operator.
* Production time distribution across operators.
* Comparison of operator production activities.

4. Downtime Analysis

* Total downtime minutes.
* Average downtime duration.
* Downtime distribution by product.
* Downtime trends.
* Downtime factors and their contribution to production delays.

Interactive Features

The dashboard incorporates:

* KPI cards.
* Clustered bar charts.
* Column charts.
* Line charts.
* Donut charts.
* Data tables.
* Date slicers.
* Product slicers.
* Operator slicers.

These features allow users to filter and explore manufacturing performance from different perspectives.

## Key DAX Calculations

DAX (Data Analysis Expressions) was used in Power BI to create measures for important performance indicators.

Examples include:

Total Production Time

Total Production Time =
SUM('Cleaned_Dataset'[Actual Duration (Minutes)])

Average Production Duration

Average Duration =
AVERAGE('Cleaned_Dataset'[Actual Duration (Minutes)])

Total Batches

Total Batches =
DISTINCTCOUNT('Cleaned_Dataset'[Batch])

Total Downtime

Total Downtime =
SUM('Cleaned_Dataset'[Downtime Minutes])

Average Downtime

Average Downtime =
AVERAGE('Cleaned_Dataset'[Downtime Minutes])

These calculations support the dashboard’s production and operational performance indicators.

## Key Observations

The production dataset contains 38 batch records covering the period from August 29 to September 3, 2024.

Some of the calculated production metrics include:

Metric	Result
Total Production Batches	38
Total Actual Production Time	3,858 minutes
Total Production Time in Hours	64.3 hours
Average Batch Duration	101.53 minutes
Number of Operators	4

The analysis also accounts for an overnight production batch, demonstrating the importance of correctly handling time-based data during data preparation.

Further product efficiency and downtime findings are explored through the additional operational fields available in the Power BI dataset.

## Business Value and Recommendations

The analysis provides a foundation for manufacturing performance monitoring and operational decision-making.

Potential recommendations include:

1. Monitor Production Duration: Regularly monitor production time across products to identify unusual variations and investigate possible causes.
2. Improve Production Planning: Use production trends to support better scheduling and allocation of manufacturing resources.
3. Monitor Downtime: Track recorded downtime and investigate recurring operational factors that contribute to production delays.
4. Evaluate Product Efficiency: Compare actual production duration with minimum expected batch time to identify products that may require process improvements.
5. Support Operator Performance Monitoring: Use production records to understand workload distribution and identify opportunities for additional training or operational support.
6. Encourage Data-Driven Decisions: Maintain consistent production records to support continuous monitoring and improvement.

## Tools and Technologies

Tool	Application
Microsoft Excel	Dataset inspection and preparation
Python	Data cleaning and exploratory analysis
Pandas	Data manipulation and analysis
Google Colab	Python development environment
Microsoft Power BI	Dashboard development and visualization
DAX	Measures and performance calculations
GitHub	Project documentation and portfolio management

## Skills Demonstrated

Through this project, I applied and strengthened my skills in:

* Data cleaning and transformation.
* Exploratory Data Analysis (EDA).
* Data validation and quality checks.
* Python and Pandas.
* Manufacturing data analysis.
* Time-based calculations.
* KPI development.
* DAX measures.
* Power BI dashboard design.
* Data visualization.
* Business intelligence.
* Analytical thinking and problem-solving.
* Translating data into operational insights.

## Project Information

Programme: AnalystLab Africa

Assignment: Week 8 – Manufacturing Line Productivity, Downtime and Operational Efficiency Analysis

Track: Data Analytics

Tools: Python, Excel, Google Colab and Power BI

Project Type: Data Analytics and Business Intelligence

👩‍💻 Author

Olusanjo Oreoluwa Grace

This project represents my continued learning and practical application of data analytics techniques to real-world operational problems.
