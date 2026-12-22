### Yurii Bezborodov

Data Science graduate (BSc, University of Calgary, 2026) based in Calgary, looking for entry-level data science, data engineering and machine learning roles.

My two main projects, one model and one pipeline:

- **[Forest loss risk prediction](https://github.com/bartlos-1/deforestation-prediction)** forecasts tree-cover loss in the southern Rockies from Earth Engine data with XGBoost. My first version looked great and turned out to be leaking, so I rebuilt the testing around regions and years the model never saw. [What I fixed from v1](https://github.com/bartlos-1/deforestation-prediction/blob/main/docs/PIPELINE_REVIEW.md) · [live dashboard](https://bartlos-1.github.io/deforestation-prediction/)
- **[Alberta power lakehouse](https://github.com/bartlos-1/alberta-power-lakehouse)** is a Databricks pipeline for Alberta's electricity market. It pulls data from the AESO API, models it in SQL as a star schema with plant history (SCD Type 2), runs 48 tests and deploys through GitHub Actions. The recalculated pool price matches AESO's to within $0.002/MWh. [Live dashboard](https://bartlos-1.github.io/alberta-power-lakehouse/), updated daily

I also rebuilt an older project, **[startup exit analysis](https://github.com/bartlos-1/startup-analysis)**, as a survival analysis of 30k funded startups. Fixing the sample moved biotech from 2nd to 12th of 22 sectors, and a model using only what was known at year two predicts exits over the next three years with an AUC of 0.68 (0.60 for counting funding rounds).

**Other work:** [lip reading with deep learning](https://github.com/bartlos-1/Lingolens_deployed) · [Salus](https://github.com/bartlos-1/salus) (Hack the Change 2025) · [TaxRAG](https://github.com/bartlos-1/canadian-tax-rag) (in progress)

Python · SQL · Databricks · Spark · scikit-learn · XGBoost · TensorFlow · Google Earth Engine · PostgreSQL · Docker · Azure

[Portfolio](https://bartlos-1.github.io) · [CV](https://bartlos-1.github.io/Yurii_Bezborodov_cv.pdf) · [LinkedIn](https://www.linkedin.com/in/yurii-bezborodov)
