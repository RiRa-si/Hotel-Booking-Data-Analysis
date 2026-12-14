# 🏨 Hotel Booking Data Analysis Using Python

## 📌 Project Overview

This project focuses on cleaning, exploring, and analyzing hotel booking data using Python.

The objective is to understand booking patterns, handle missing values and duplicate records, perform descriptive statistical analysis, and explore relationships between numerical variables through data visualization.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Dataset

- **Dataset:** Hotel Booking Dataset
- **Format:** CSV
- **Source:** [Hotel Booking Dataset](https://raw.githubusercontent.com/swapnilsaurav/Dataset/refs/heads/master/hotel_bookings.csv)

## 🔍 Project Workflow

### 1. Data Loading and Inspection
- Imported the dataset using Pandas.
- Examined dataset dimensions and structure.
- Inspected data types and statistical summaries.

### 2. Data Cleaning
- Identified missing values.
- Calculated missing value percentages.
- Visualized missing values using a heatmap.
- Explored different missing value treatment techniques.
- Removed the `company` column due to missing values.
- Identified and removed duplicate records.

### 3. Data Manipulation
- Filtered canceled bookings.
- Sorted records based on ADR.
- Created new calculated columns:
  - `total_nights`: Total weekend and weekday nights.
  - `revenue`: ADR multiplied by total nights.
- Performed grouping and aggregation using `groupby()`.

### 4. Descriptive Statistical Analysis

Calculated statistical measures for ADR (Average Daily Rate):

- Mean
- Median
- Mode
- Minimum and Maximum
- Variance
- Standard Deviation
- Quantiles
- Skewness
- Kurtosis

### 5. Correlation Analysis
- Calculated correlations between numerical variables.
- Examined relationships between numerical features.

### 6. Data Visualization

Used Matplotlib and Seaborn to create:

- ADR Histogram
- ADR Box Plot
- Lead Time vs ADR Scatter Plot
- Hotel Booking Bar Chart
- Hotel Booking Count Plot
- Hotel Distribution Pie Chart
- Monthly Booking Trend
- Pair Plot

## 📊 Key Skills Demonstrated

- Data Cleaning and Preprocessing
- Missing Value Treatment
- Duplicate Handling
- Data Manipulation
- Exploratory Data Analysis (EDA)
- Descriptive Statistics
- Correlation Analysis
- Data Visualization
- Python Programming

## ▶️ How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/RiRa-si/Hotel-Booking-Data-Analysis.git
```

**2. Navigate to the project folder**

```bash
cd Hotel-Booking-Data-Analysis
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

**5. Open and run**

Open `Hotel_Booking_Data_Analysis.ipynb` and execute the notebook cells.

## 👨‍💻 Author

**Ritesh Raj**

- GitHub: [RiRa-si](https://github.com/RiRa-si)
- LinkedIn: [Ritesh Raj](https://www.linkedin.com/in/ritesh-raj-6259b9328/)

---

⭐ If you find this project useful, feel free to explore the repository!
