# 🌦️ AWS Intelligent Anomaly Detection System

An AI/ML-based weather anomaly detection dashboard that identifies unusual Automatic Weather Station (AWS) readings using the Isolation Forest machine learning algorithm.

## 📌 Project Overview

This project analyzes weather readings and identifies abnormal patterns in weather parameters such as temperature, humidity, atmospheric pressure, wind speed, and rainfall.

The application uses machine learning to classify readings as **Normal** or **Anomaly**, calculate anomaly scores, assign alert severity, and visualize weather patterns through an interactive dashboard.

## ✨ Features

- **Weather Data Processing:** Loads and processes weather data from a CSV dataset.
- **Data Cleaning:** Handles missing values using median imputation.
- **Machine Learning:** Uses the Isolation Forest algorithm for anomaly detection.
- **Anomaly Classification:** Identifies normal and abnormal weather readings.
- **Anomaly Scoring:** Calculates anomaly scores for individual readings.
- **Severity Classification:** Categorizes alerts as Medium, High, or Critical.
- **Interactive Dashboard:** Displays weather statistics and anomaly summaries.
- **Data Visualization:** Provides interactive weather monitoring charts.
- **Anomaly Reports:** Displays detected anomalies and their possible reasons.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| Streamlit | Interactive dashboard |
| Pandas | Data processing |
| NumPy | Numerical operations and dataset generation |
| Scikit-learn | Machine learning |
| Isolation Forest | Anomaly detection |
| Plotly | Interactive visualizations |

## 🌡️ Weather Parameters

The machine learning model analyzes five weather parameters:

- Temperature
- Humidity
- Atmospheric Pressure
- Wind Speed
- Rainfall

## 🤖 Machine Learning Algorithm

This project uses **Isolation Forest**, an unsupervised machine learning algorithm designed to identify unusual observations in datasets.

Model configuration:
- Number of estimators: 100
- Contamination: 0.01
- Random state: 42

The model classifies readings as:
- `Normal` – Expected weather patterns.
- `Anomaly` – Unusual weather patterns.

## 🚨 Alert Severity

Detected anomalies are further classified based on the number of unusual weather parameters:

- **Medium:** One unusual parameter.
- **High:** Two unusual parameters.
- **Critical:** Three or more unusual parameters.

## 📂 Project Structure

```text
AWS_Anomaly_Detection/
│
├── app.py
├── generate_data.py
├── aws_weather_data.csv
├── .gitignore
├── .gitattributes
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/NITHARSANA445/AWS_Anomaly_Detection.git
```

### 2. Navigate to the project directory

```bash
cd AWS_Anomaly_Detection
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Install dependencies

```bash
pip install streamlit pandas numpy scikit-learn plotly
```

### 6. Run the application

```bash
streamlit run app.py
```

The dashboard will open in your browser.

## 📊 Dataset Generation

To generate a new sample weather dataset, run:

```bash
python generate_data.py
```

This generates 1,000 hourly weather records with selected abnormal readings for testing.

## 🎯 Project Objective

The objective of this project is to demonstrate how machine learning techniques can be applied to weather monitoring data to identify unusual patterns, generate anomaly alerts, and support better weather data analysis.

## 👩‍💻 Author

**Nitharsana**

GitHub: [@NITHARSANA445](https://github.com/NITHARSANA445)

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
