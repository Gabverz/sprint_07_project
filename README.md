# sprint_07_project

Chicago Taxi Data Analysis Project - Transportation Patterns and Weather Impact Study
### Problem Context:
Development of a comprehensive data analysis to understand taxi transportation patterns in Chicago during November 2017, examining company performance, popular destinations, and the impact of weather conditions on trip durations.

### Objective:
Analyze taxi service data to identify market leaders, popular destinations, and test hypotheses about weather impact on trip durations, providing insights for transportation planning and business strategy optimization.

Technical Competencies Used:
Exploratory Data Analysis (EDA):
- Investigation of 3 datasets (company trips, dropoff locations, weather-duration data)
- Analysis of taxi company performance and market share distribution
- Identification of popular neighborhoods and destination patterns
- Statistical analysis of trip duration patterns

Data Preprocessing:
- Data type conversions (datetime formatting for temporal analysis)
- Data filtering and segmentation for hypothesis testing
- Creation of specific datasets for comparative analysis
- Handling of categorical weather conditions data

Advanced Analytics:
- Company performance analysis showing market concentration
- Geographic analysis of popular dropoff locations in Chicago
- Temporal analysis using day-of-week extraction
- Statistical distribution analysis of trip durations and company performance

Statistical Hypothesis Testing:
- T-test comparing trip durations between rainy Saturdays vs normal conditions
- Variance analysis to determine appropriate test methodology
- Statistical significance testing at α = 0.01 level
- Hypothesis formulation and interpretation of results

Data Visualization:
- Bar charts showing company performance rankings
- Neighborhood popularity visualization
- Statistical distribution analysis through descriptive statistics
- Clear visual representation of market disparities

### Main Libraries:
- pandas: Data manipulation, datetime operations, and filtering
- numpy: Mathematical operations and data handling
- scipy.stats: Statistical hypothesis testing (t-tests)
- matplotlib: Data visualization and plotting

### Final Results:
Comprehensive transportation analysis revealing key insights:

Market Analysis:
- Significant market concentration: Flash Cab leads with 19,558 trips vs median of ~178 trips
- Clear market disparities with top companies dominating the industry
- 64 taxi companies analyzed with highly skewed performance distribution

Geographic Insights:
- Loop district identified as top destination (10,727 average trips)
- Tourist and business districts (River North, Streeterville) show high demand
- O'Hare airport represents significant transportation hub
- 94 neighborhoods analyzed showing diverse destination patterns

Weather Impact Analysis:
- Statistically significant difference found in trip durations (p-value = 6.74e-12)
- Rainy Saturdays show different trip duration patterns compared to normal conditions
- Hypothesis testing confirmed at 99% confidence level (α = 0.01)
- Weather conditions significantly impact transportation behavior

Business Insights:
- Market concentration suggests opportunities for smaller companies
- Geographic patterns indicate strategic locations for service optimization
- Weather-based operational adjustments could improve service efficiency

The project demonstrates proficiency in end-to-end data analysis, from exploratory analysis through statistical hypothesis testing to actionable transportation insights for the Chicago taxi industry.
