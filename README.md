Tableau COVID-19 Dashboard

1. Source: Our World in Data COVID-19 dataset (https://ourworldindata.org/coronavirus-source-data)
2. Data fields used:
3. Steps:


- Connected Tableau to the full_data.csv data source (https://github.com/owid/covid-19-data/blob/master/public/data/cases_deaths/full_data.csv)
- Reviewed (meta)data quality
  - Noted the mix of countries, continents and areas grouped by income within location column
  - Ensured that all column types are accurate
- Created a new worksheet named 'Overview & Trend Analysis'
- Created 'is country' filter to resolve issue around location column


NOTE: how high-income etc. defined

🧭 1. Overview & Trend Analysis

📈 How did COVID-19 cases and deaths evolve globally and by country over time?
→ line graph showing all measures over time. added filter for global comparison

🗓️ When did each country experience its highest number of daily new cases or deaths?
→ Highlight key dates; annotate major global events (e.g., lockdowns, vaccine rollouts).

🌍 Which regions or countries had the fastest/slowest growth rates in cases?
→ Calculate growth rates and visualize with bar charts or heatmaps.

💉 2. Vaccination Analysis

This shows how you can connect multiple datasets and explore correlations.

💉 How do vaccination rates correlate with changes in infection or death rates?
→ Scatter plots, correlation coefficients, or regression analysis.

🌡️ Which countries reached herd immunity thresholds fastest?
→ Calculate percentage of population vaccinated over time.

🧾 Did vaccine rollout timing differ between high-income and low-income countries?
→ Combine vaccination data with World Bank income classifications.

🧪 3. Testing & Reporting Insights

These demonstrate critical thinking about data reliability and bias.

🧠 Is there a relationship between the number of tests performed and reported case counts?
→ Explore positive test rates (cases/tests) over time.

⚖️ How consistent is data reporting across regions (e.g., weekend drops, missing data)?
→ Detect anomalies and visualize reporting gaps.

👥 4. Impact on Populations

Helps you highlight demographic or socioeconomic storytelling.

🧓 How did age structure or population density affect COVID-19 mortality rates?
→ Join datasets with demographic info.

🏙️ Did urban vs. rural areas experience different case or death trends?
→ Use geographical visualizations (maps, choropleths).

💰 5. Economic or Mobility Impacts

This shows real-world business or policy relevance.

💵 What was the relationship between lockdowns and economic indicators (e.g., unemployment, GDP)?
→ Combine with open datasets on economic performance.

🚶 How did mobility patterns (Google Mobility Data) change during major COVID-19 waves?
→ Time-series analysis and before/after comparisons.

🔬 6. Variant and Wave Analysis

Shows analytical depth and understanding of epidemiological data.

🧬 When did new variants appear, and how did they affect case trends?
→ Overlay variant data on case trend charts.

🌊 How distinct were the “waves” of the pandemic by region?
→ Segment your time series by wave periods.

🗣️ 7. Communication & Storytelling Questions

Use these for your README and presentation — to tie it all together.

What global patterns or inequalities did you discover in the data?

Which countries responded most effectively according to the data?

What are the data limitations or caveats that affect interpretation?

What insights would you present to a policy maker or health organization?
