# Diabetes Data Analysis 

A modular, three-stage data science and visualization pipeline designed to analyze patient health metrics. This project includes data cleaning, descriptive charts, and advanced 3D visualizations.

## 📁 Project Structure & Data Flow

The project is structured as a pipeline where each notebook handles a distinct phase of the data lifecycle. Data flows sequentially through the following components:

### Raw Data Input

### 01_Data Cleaning_.ipynb (Data Engineering)
* *Purpose:* Handles the initial csv dataset, structural formatting, and filtering of the raw dataset.
* *Key Tasks:* Imputation of missing values, filtering outlier ranges, and data type casting.
* *Output:* Exports the finalized dataset as test_cleaned_data.csv.

### 02_Explorative_Data_Analysis_.ipynb
* *Purpose:* Performs statistical profiling and 2D distribution analysis.
* *Key Tasks:*
  * Generates a numeric feature *Correlation Heatmap* to identify linear relationships among health metrics.
  * Constructs isolated subplots of *Boxplots* with custom legends to visualize data spread and detect distribution outliers.

### 03_3D_Visualization_.ipynb 
* *Purpose:* Renders interactive, multi-dimensional data spaces.
* *Key Tasks:* Uses Plotly to build 3D scatter spaces (e.g., Glucose vs. BMI vs. Age) mapped to automated continuous color legends for high-dimensional pattern recognition.

---

## 🚀 How to Run the Project

1. Download all repository files.
2. Open the notebooks in *Google Colab*.
3. Run 01_Data_Cleaning_.ipynb to see how the raw data is structured and processed.
4. For 02_Explorative_Data_Analysis_.ipynb and 03_3D_Visualization_.ipynb, ensure test_cleaned_data.csv is uploaded to your active workspace/directory before executing the cells.
