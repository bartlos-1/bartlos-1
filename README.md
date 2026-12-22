# Hi, I'm Yurii

I finished a BSc in Data Science at the University of Calgary in 2026, and I'm looking for an entry-level job in data science, data engineering or machine learning. I'm based in Calgary.

[Portfolio](https://bartlos-1.github.io) · [CV](https://bartlos-1.github.io/Yurii_Bezborodov_cv.pdf) · [LinkedIn](https://www.linkedin.com/in/yurii-bezborodov)

## Main projects

### [Forest loss risk prediction](https://github.com/bartlos-1/deforestation-prediction)

Predicts where the southern Rockies will lose tree cover over the next 1 to 3 years, using satellite data and XGBoost. My first version scored really well, and then I found out it was leaking. I rebuilt it and now test it only on places and years it has never seen. The 1% of locations it rates riskiest lose forest 10.7 times more often than average.

[Live dashboard](https://bartlos-1.github.io/deforestation-prediction/) · [What I fixed from v1](https://github.com/bartlos-1/deforestation-prediction/blob/main/docs/PIPELINE_REVIEW.md)

### [Alberta power lakehouse](https://github.com/bartlos-1/alberta-power-lakehouse)

A Databricks pipeline for Alberta's electricity market. It pulls prices, demand and generation from the grid operator's (AESO) API and turns them into a star schema in SQL, with 48 tests along the way. To check it, I recalculated the pool price myself, and it comes within $0.002/MWh of the official one.

[Live dashboard](https://bartlos-1.github.io/alberta-power-lakehouse/) (updated daily)

### [Startup exit analysis](https://github.com/bartlos-1/startup-analysis)

Follows 30,000 funded startups to see which ones get acquired or go public, and how early you can tell. This is another one I had to redo: fixing how I picked the companies moved biotech from 2nd to 12th of 22 sectors.

[Method and results](https://github.com/bartlos-1/startup-analysis/blob/main/docs/ANALYSIS.md) · [What I got wrong in v1](https://github.com/bartlos-1/startup-analysis#what-i-got-wrong-in-v1)

## Other projects

- [LingoLens](https://github.com/bartlos-1/Lingolens_deployed) reads lips from silent video (university project, [live demo](https://lingoread.streamlit.app/))
- [Salus](https://github.com/bartlos-1/salus) scans food barcodes and flags ingredients you're avoiding (Hack the Change 2025)
- [TaxRAG](https://github.com/bartlos-1/canadian-tax-rag) will answer Canadian income tax questions with sources (in progress)

## What I work with

| | |
|---|---|
| **Languages** | Python, SQL |
| **Machine learning** | scikit-learn, XGBoost, TensorFlow, Google Earth Engine |
| **Data engineering** | Databricks, Spark, PostgreSQL, Docker, Azure |
