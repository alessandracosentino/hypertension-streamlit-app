# 🩺 Hypertension Forecasting: Time Series Analysis and Interactive Streamlit Application

## Project Overview

This end-to-end data science project focuses on the statistical analysis and forecasting of cardiovascular monitoring data, combining time series modelling with the development of an interactive application designed for non-technical users.

The project covers the entire analytical workflow, from dataset selection, preprocessing and exploratory analysis to forecasting model development, performance evaluation and application deployment.

🔗 [Live Streamlit Application](https://hypertension-forecasting.streamlit.app/)

---

## Dataset

The project uses the **Synthetic Health Data (Anomaly): 100 Patients, 10-Min** dataset, available on Kaggle.

- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/shrishagrawal/synthetic-health-dataanomaly-100patients10-min)
- **Author:** shrishagrawal
- **Population:** 100 synthetic patients
- **Sampling frequency:** 10 minutes
- **Observation period:** approximately one year

The dataset contains synthetic continuous cardiovascular monitoring data.

The rationale behind dataset selection, variable descriptions and ethical considerations are documented in the accompanying project report.

### Implementation Choices

The statistical analysis and forecasting model comparison were conducted on a selected patient (`Patient_ID = 1`) from the original dataset.

To improve application responsiveness during deployment and facilitate reproducibility, a sample CSV file containing observations for the selected patient is included in the repository (`patient_1_dataset.csv`).

However, the application was designed to support datasets containing multiple patients, allowing users to interactively select the patient and clinical variable of interest.

The sample dataset is a filtered subset of the original synthetic dataset.

---

## Methodology

### Data Preprocessing and Exploratory Analysis

- Data loading and preprocessing
- Missing value handling
- Datetime parsing
- Time series resampling
- Exploratory data analysis
- Descriptive statistics
- Time series visualisation
- Time series decomposition
- Stationarity testing (ADF and KPSS)
- Autocorrelation and partial autocorrelation analysis (ACF and PACF)

### Time Series Modelling

Three forecasting models were implemented and compared:

- **ARIMA** — Autoregressive Integrated Moving Average
- **SARIMA** — Seasonal Autoregressive Integrated Moving Average
- **Prophet** — Forecasting model based on trend and seasonal components

### Model Evaluation and Selection

Model performance was evaluated using a temporally separated test set covering the final 14 days of the analysed time series, corresponding to **336 hourly observations**.

The following evaluation metrics were used:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Percentage Error (MAPE)

Prophet achieved the best predictive performance among the evaluated models within the experimental setting and was therefore selected for integration into the Streamlit application.

The final 14 days were excluded from model training and used exclusively for out-of-sample performance evaluation.

---

## Interactive Streamlit Application

The Streamlit application translates the statistical analysis and forecasting methodology into an interactive tool accessible to non-technical users.

### Main Functionalities

- CSV dataset upload
- Interactive patient selection
- Clinical variable selection
- Custom time range filtering
- Descriptive statistics
- Interactive time series visualisation
- Forecast generation using Prophet
- Forecast visualisation with uncertainty intervals
- Forecast export in CSV format
- Forecast chart export in PNG format

### Forecasting Implementation

Unlike the experimental notebook, where the model was trained exclusively on the training set for performance evaluation, the Streamlit application retrains Prophet on the entire time series uploaded by the user.

This approach reflects the different objectives of model evaluation and operational forecasting: once a model has been selected, all available historical observations can be used to generate future forecasts.

🚀 [Explore the Live Application](https://hypertension-forecasting.streamlit.app/)

---

## Repository Structure

```
hypertension-streamlit-app/
├── PROGETTO_ISBI.ipynb
├── app.py
├── patient_1_dataset.csv
├── requirements.txt
├── Relazione_Fase1_ISBI.docx
├── README.md
└── .gitignore
```

| File | Description |
| --- | --- |
| `PROGETTO_ISBI.ipynb` | Statistical analysis, time series modelling and model evaluation |
| `app.py` | Interactive Streamlit application |
| `patient_1_dataset.csv` | Sample synthetic patient dataset for application testing |
| `requirements.txt` | Required Python dependencies |
| `Relazione_Fase1_ISBI.docx` | Dataset selection, variable descriptions and ethical considerations |
| `README.md` | Project documentation |
| `.gitignore` | Git exclusion rules |

---

## How to Run the Notebook

The notebook was developed using Google Colab.

1. Open the notebook.
2. Download the original dataset from Kaggle.
3. Upload the dataset to the notebook environment.
4. Execute all cells sequentially.

---

## How to Run the Application

### 1. Clone the Repository

```bash
git clone https://github.com/alessandracosentino/hypertension-streamlit-app.git
cd hypertension-streamlit-app
```

Alternatively, download the repository as a ZIP file and navigate to the extracted project directory.

### 2. Create a Virtual Environment (Recommended)

**Windows**

```bash
python -m venv .venv
.venv\Scripts\activate
```

**macOS/Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch the Streamlit Application

```bash
streamlit run app.py
```

The application will be available at:

```
http://localhost:8501
```

---

## Required CSV Format

The uploaded CSV file must contain at least the following columns:

- `Patient_ID`
- `Timestamp`
- `BP_Systolic`

Additional variables from the original dataset are optional and, when available, can be selected for visualisation.

The sample dataset included in the repository can be used to test the application.

---

## Project Links

- 📓 [Jupyter Notebook](https://github.com/alessandracosentino/hypertension-streamlit-app/blob/main/PROGETTO_ISBI.ipynb)
- 💻 [Google Colab Notebook](https://colab.research.google.com/drive/1x0_kINt-TXFxv8q3NEzZqBGuzSg84Icl?usp=sharing)
- 🚀 [Live Streamlit Application](https://hypertension-forecasting.streamlit.app/)
- 📂 [GitHub Repository](https://github.com/alessandracosentino/hypertension-streamlit-app)

---

## Technologies

**Programming Language:** Python

**Data Analysis:** Pandas, NumPy

**Statistical Modelling and Evaluation:** Statsmodels, Prophet, Scikit-learn

**Data Visualisation:** Matplotlib, Plotly

**Application Development:** Streamlit

**Development Environment:** Google Colab

---

## Limitations and Future Work

Although Prophet achieved the best predictive performance among the evaluated models, this result is specific to the analysed time series and experimental setting.

The main limitations include:

- Use of synthetic rather than real-world clinical data.
- Model evaluation conducted on a single patient.
- Reliance on a single temporal train-test split.

Potential extensions include:

- Validation across multiple patients.
- Rolling-window cross-validation for more robust performance assessment.
- Comparison with additional statistical and machine learning forecasting models.
- Integration of relevant exogenous variables to capture more complex cardiovascular dynamics.

---

## Disclaimer

This project was developed exclusively for educational and demonstrative purposes. The forecasts generated by the application have no diagnostic or clinical validity and should not be used to support medical decisions.

---

## 👩‍💻 Author

**Alessandra Cosentino**

Junior Data Scientist | MSc Data Science Candidate

- 🔗 [GitHub](https://github.com/alessandracosentino)
- 💼 [LinkedIn](https://www.linkedin.com/in/alessandra-cosentino/)

