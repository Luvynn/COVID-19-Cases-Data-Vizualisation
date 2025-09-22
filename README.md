

# COVID-19 Data Analysis & Visualization

This project provides an **exploratory data analysis (EDA)**, **visualizations**, and **basic predictive modeling** of COVID-19 cases using the global dataset curated by the [Johns Hopkins University CSSE](https://github.com/CSSEGISandData/COVID-19).

The goal is to transform raw time-series case data into **insightful charts** and **interpretations** of the pandemic’s progression across different regions.

---

## 📌 Objectives

* Clean and preprocess the JHU-CSSE COVID-19 dataset.
* Visualize confirmed, active, recovered, and death cases worldwide.
* Compare the impact of COVID-19 across continents and countries.
* Track trends in **recovery rates** and **fatality rates**.
* Apply simple regression techniques for short-term case predictions.

---

## 📊 Features

* **Global Trends**

  * Time-series plots of confirmed, recovered, active, and death cases.
  * Hierarchical breakdown of cases by continent and country.

* **Regional Insights**

  * Visualization of infection curves across **Europe, Asia, North America, South America, Africa, and Oceania**.
  * Country-specific case progression (US, India, UK, France, etc.).

* **Analytical Views**

  * Recovery rate vs. fatality rate comparisons over time.
  * Maximum infection rates by country.
  * Predictive regression curves for future case growth.

---

## 🛠️ Tech Stack

* **Python Libraries**:

  * `pandas` → data cleaning & manipulation
  * `numpy` → numerical calculations
  * `matplotlib` & `seaborn` → data visualization
  * `scikit-learn` → regression models

* **Development Environment**:

  * Jupyter Notebook / VS Code

---

## 🚀 How to Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/yourusername/COVID19-Data-Analysis.git
   cd COVID19-Data-Analysis
   ```

2. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the notebooks**
   Open Jupyter or VS Code and run:

   * `COVID-19-Data-Visualization.ipynb` → for charts
   * `COVID-19-Prediction.ipynb` → for regression models

---

## 📈 Example Outputs

* Total confirmed, active, recovered, and death cases over time
* Regional curves of confirmed and death cases
* Infection rate comparison by country
* Regression-based case growth predictions

---

## 🔮 Future Work

* Implement machine learning models (ARIMA, Prophet, LSTM) for better forecasting.
* Build an interactive **Streamlit dashboard** for real-time analysis.
* Extend to vaccination and variant datasets.

---

## 📂 Data Source

* Johns Hopkins University CSSE: [COVID-19 Dataset](https://github.com/CSSEGISandData/COVID-19)

---

Do you want me to also make you a **ready `requirements.txt` file** (so it looks complete when you push it to GitHub)?
