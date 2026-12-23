# SpaceX Falcon 9 Landing Prediction - IBM Applied Data Science Capstone

## Summary
This project predicts whether the SpaceX Falcon 9 first-stage booster will land successfully after launch. Since SpaceX reuses the first stage, predicting landing outcomes helps estimate the overall launch cost-enabling commercial competitors to evaluate launch pricing strategies.

## Methodology & Workflow

1. **Data Collection:**
   - Queried the **SpaceX REST API** to retrieve booster operational data.
   - Scraped Wikipedia tables using **BeautifulSoup** to gather supplementary payload and mission metrics.

2. **Data Wrangling:**
   - Filtered historical records for Falcon 9 flights.
   - Imputed missing values for payload masses and created a binary success label (`Class`: 1 for successful landing, 0 for failure).
   - Applied One-Hot Encoding on categorical attributes (`Orbit`, `LaunchSite`).

3. **Exploratory Data Analysis (EDA):**
   - Executed **SQLite** queries to isolate payload trends, launch pad usage, and mission success counts.
   - Visualized payload mass versus launch site correlations and success trends using **Seaborn** and **Matplotlib**.

4. **Interactive Analytics:**
   - Built interactive geospatial maps with **Folium** to analyze launch site proximities to coastlines, railways, and highways.
   - Developed an interactive web app using **Plotly Dash** to dynamically analyze launch success ratios across payload ranges and launch pads.

5. **Machine Learning Classification:**
   - Trained **Logistic Regression**, **Support Vector Machines (SVM)**, **K-Nearest Neighbors (KNN)**, and **Decision Tree** models.
   - Optimized hyperparameters using **GridSearchCV** with 10-fold cross-validation.
   - Evaluated models using confusion matrices, with all models achieving **83.33% test accuracy**.

## Key Findings
- **Launch Site Proximity:** All pads are positioned directly on coastlines to optimize flight safety trajectories and allow downrange drone ship recoveries.
- **Payload Sweet Spot:** Highest recovery rates occur within the **2,000 – 5,500 kg** payload weight window.
- **Hardware Maturity:** Newer booster iterations (Block 5) show significantly higher landing reliability compared to early flight variants.

## Tools & Technologies Used
- **Languages:** Python, SQL
- **Libraries:** Pandas, NumPy, Scikit-Learn, BeautifulSoup, Requests, Seaborn, Matplotlib, Folium, Plotly Dash
- **Database:** SQLite
