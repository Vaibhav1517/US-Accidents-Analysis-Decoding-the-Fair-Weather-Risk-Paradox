# US-Accidents-Analysis-Decoding-the-Fair-Weather-Risk-Paradox
🚦 US Accidents Exploratory Data Analysis (2016 - 2023)
📌 Project Overview
This project executes a comprehensive Exploratory Data Analysis (EDA) on the US Accidents dataset (2016 - 2023), covering approximately 7.7 million traffic incidents. The primary objective is to move beyond simple frequency counts to understand the causal and environmental factors contributing to accident severity.

By leveraging statistical hypothesis testing and geospatial analysis, this project identifies high-risk urban zones and challenges common assumptions about weather-related driving risks.

🔍 Key Findings & Insights
1. 🗺️ Geospatial Analysis
The "Top 5" High-Risk Cities:

Miami, FL

Houston, TX

Los Angeles, CA

Charlotte, NC

Dallas, TX

Insight: Urban density correlates strongly with accident frequency, but not necessarily severity. The top 20 cities account for a disproportionate amount of total national accidents.

2. 📉 Data Quality & Bias
Infrastructure Bias: We analyzed boolean infrastructure flags (e.g., Bump, Roundabout, Traffic_Calming). Over 99% of these values were 'False', indicating that accidents near these specific road features are statistically rare in this dataset. Including them in predictive models would introduce sparsity and bias.

Redundant Features: Columns like Country (100% 'US') and Turning_Loop (0% variance) were identified as noise and removed.

3. ⛈️ Environmental Impact (Hypothesis Testing)
The "Invisible Hazard" Phenomenon: Statistical testing (p-value < 0.05) revealed a counter-intuitive insight:

Low Visibility (Fog/Rain): Drivers often compensate by slowing down, leading to fewer severe accidents.

Temperature & Wind: High winds and freezing temperatures are "invisible" hazards. Drivers do not adjust speed as drastically, leading to higher impact forces and severity.

Conclusion: Temperature and Wind Speed are stronger predictors of severity than Visibility.

⚙️ Methodology & Workflow
The analysis pipeline follows industry-standard data science practices:

1. Data Cleaning & Preprocessing
Missing Value Handling: Calculated the percentage of null values per feature.

Action: Dropped End_Lat and End_Lng due to high missing rates (>40%) which compromised geospatial integrity.

Feature Engineering:

Removed Civil_Twilight, Nautical_Twilight, and Astronomical_Twilight in favor of Sunrise_Sunset to reduce multicollinearity.

2. Exploratory Data Analysis (EDA)
Univariate Analysis: Distribution of accidents by City, State, and Timezone.

Bivariate Analysis: Correlation between Weather Conditions and Severity.

Visualizations:

Horizontal bar charts for Missing Value percentages.

Frequency plots for the Top 20 Cities.

3. Statistical Validation
Used Hypothesis Testing to validate the relationship between environmental metrics and accident severity, ensuring findings were statistically significant and not due to random chance.
