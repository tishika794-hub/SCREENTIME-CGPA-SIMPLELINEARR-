# Student Performance vs. Screen Time Analysis 📊

This repository contains a simple data analysis and machine learning project focused on exploring the relationship between a student's daily screen time and their academic performance (CGPA).

## Dataset Information
The dataset used in this project is the **Student Screen Time vs CGPA Analysis 2026** dataset, sourced from Kaggle.
* **Source:** [Kaggle Dataset Link](https://www.kaggle.com/datasets/rishisukumar/student-screen-time-vs-cgpa-analysis-2026)
* **File:** `Student_Performance_2026.csv`
* **Features Include:** Age, Gender, Daily Screen Time (Hours), Social Media Hours, Online/Offline Study Hours, Gaming Hours, Sleep Hours, Attendance, and previous/current Semester CGPA.

##  Project Structure

The project is structured into two main Jupyter Notebooks:

### 1. Data Cleaning (`data_cleaning.ipynb`)
This notebook handles the initial Exploratory Data Analysis (EDA) and data preprocessing.
* **Loads the raw data** using `pandas`.
* **Checks for missing values** and dimensions.
* **Removes duplicate rows** to ensure data integrity.
* **Optimizes datatypes** (e.g., converting Gender to categorical representations).
* **Exports a cleaned dataset** (`cleaned_student_performance.csv`) for further use.

### 2. Linear Regression Model (`linear_regression_model.ipynb`)
This notebook builds a predictive machine learning model to estimate CGPA based solely on screen time.
* **Visualizes the relationship** using `matplotlib` scatter plots.
* **Splits the data** into Training (80%) and Testing (20%) sets.
* **Trains a Simple Linear Regression model** using `scikit-learn`.
* **Evaluates accuracy** calculating Mean Squared Error (MSE) and the R-squared Score.
* **Plots the Line of Best Fit** visually overlapping the test data.
* **Interactive Prediction Cell** allowing users to input hypothetical screen time hours to instantly predict the estimated CGPA outcome.

## Prerequisites & Installation

To run these notebooks locally, you will need Python 3 installed along with the following libraries:

```bash
pip install pandas numpy matplotlib scikit-learn
```

If you are using VS Code, ensure you have the `Jupyter` extension installed to run the `.ipynb` notebooks interactively.

##  How to Run
1. Clone this repository to your local machine.
2. Ensure the `Student_Performance_2026.csv` file is located in the root directory.
3. Open `data_cleaning.ipynb` and run the cells sequentially to visualize the data cleaning process.
4. Open `linear_regression_model.ipynb` to view the linear correlation graph, train the ML model, and test out custom predictions at the end of the file.

---
*Created automatically using AI pair-programming assistant.*
