# Google Search Trends Analysis

Analysis of Google Search interest for **AI** and related tech keywords using the `pytrends` library (unofficial Google Trends API wrapper). The project explores regional interest, interest over time, and a comparison against related keywords like Data Analyst, Data Science, Machine Learning, and Deep Learning.

## 📌 Project Overview

This notebook pulls live search-interest data from Google Trends and visualizes it to answer:
- Which countries search for "AI" the most?
- How has interest in "AI" changed over the past 12 months?
- How does "AI" compare to related keywords like Data Analyst, Data Science, Machine Learning, and Deep Learning?

## 🛠️ Tools & Libraries

- **Python**
- `pytrends` – Google Trends API access
- `pandas`, `numpy` – data handling
- `matplotlib`, `seaborn` – static visualizations
- `plotly.express` – interactive choropleth map

## 📂 Workflow

1. **Setup** – Initialize `pytrends` and define the target keyword (`"AI"`).
2. **Data Request** – Build a payload for the last 12 months of global search data.
3. **Country-wise Interest** – Identify and plot the top 15 countries searching for "AI".
4. **World Map** – Visualize country-level interest as an interactive choropleth map.
5. **Time-wise Interest** – Plot how search interest for "AI" trended over the past year.
6. **Multi-keyword Comparison** – Compare "AI" against Data Analyst, Data Science, Machine Learning, and Deep Learning over the same period.

## 📊 Key Insight

"AI" shows a search-interest value roughly **60–100**, while related keywords (Data Analyst, Data Science, Machine Learning) stay in the **1–7** range. 
AI maintains a consistently dominant position throughout the period, indicating strong and growing public interest in artificial intelligence relative to adjacent fields.
