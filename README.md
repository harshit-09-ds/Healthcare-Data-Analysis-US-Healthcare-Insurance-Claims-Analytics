# Healthcare Data Analysis

An end-to-end exploratory data analysis project using hospital admission data. The project demonstrates how a data analyst can inspect raw data, assess data quality, clean records, analyse operational and billing patterns, and communicate findings through visualisations and an interactive dashboard.

## Project workflow

1. Define the business questions
2. Load and inspect the dataset with Pandas
3. Assess missing values, duplicates, data types and invalid billing values
4. Clean and prepare the data using Pandas and NumPy
5. Analyse patient, condition, insurance and billing patterns
6. Create visualisations with Matplotlib
7. Answer ad-hoc operational and finance questions
8. Present key findings in an interactive HTML dashboard

## Repository files

| File | Description |
|---|---|
| `healthcare_data_analysis.ipynb` | Main analysis notebook, from data inspection through business questions |
| `healthcare_dataset.csv` | Source dataset used in the analysis |
| `dashboard.html` | Interactive executive dashboard |
| `requirements.txt` | Python dependencies |

## Tools and libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- HTML, CSS and JavaScript (dashboard)

## Key findings

Based on the cleaned dataset used in the notebook:

- **54,966 records** remain after removing duplicate rows.
- **6 medical conditions** have broadly similar admission volumes; Arthritis has the highest count (9,218).
- **Cigna** is the most represented insurance provider (11,139 admissions).
- The average patient age is approximately **51.5 years**.
- The average billing amount is approximately **$25,595** after the notebook's billing-value treatment.
- **6,038 emergency admissions** have abnormal test results.
- The top 10% billing group contains approximately **5,497 records**.

These are descriptive findings from this dataset and should not be interpreted as clinical conclusions or causal relationships.

## Run the project

1. Clone or download this repository.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `healthcare_data_analysis.ipynb` in Jupyter Notebook or JupyterLab.
4. Run the notebook cells from top to bottom. Keep `healthcare_dataset.csv` in the same folder as the notebook.
5. Open `dashboard.html` in a web browser to view the dashboard. An internet connection is required to load the Chart.js library from its CDN.

## Dataset

The dataset is available on Kaggle:

[Healthcare Dataset – Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)

Please review the dataset page and its licence/usage terms before redistributing the CSV or using it beyond this portfolio project. The dataset is used here for learning and demonstration.

## Notes and limitations

- Duplicate rows are removed before analysis.
- Negative billing values are replaced with the mean billing amount calculated before replacement. This is a simplifying assumption for this portfolio analysis; in a real healthcare analytics workflow, such records should be investigated with the data owner before imputation.
- The dataset is observational. The analysis describes patterns and does not establish causation.
- The dashboard is a presentation layer containing summary metrics and charts derived from this analysis.
