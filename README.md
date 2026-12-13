# 🏠 Airbnb Exploratory Data Analysis (EDA) using Python

## 📖 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the **New York City Airbnb Listings (2024)** dataset using Python. The analysis aims to understand pricing patterns, room type distribution, host activity, and the geographical spread of Airbnb properties across the five boroughs of New York City. The project turns raw data into insights through data cleaning, visualization, and statistical analysis.

---

## 🎯 Objectives

- Perform data cleaning and preprocessing.
- Handle missing values and duplicate records.
- Analyze Airbnb pricing trends across different boroughs.
- Explore the distribution of room types and property listings.
- Study relationships between price, reviews, and availability.
- Visualize the geographical distribution of Airbnb listings.
- Generate insights using exploratory data analysis.

---

## 🛠️ Technologies Used

- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📁 Dataset

- **File:** `air_bnb data set.csv`
- **Raw size:** 20,770 listings and 22 columns
- **After cleaning:** 20,724 listings (rows with missing values and duplicate records removed)
- **Main columns:** `name`, `host_id`, `host_name`, `neighbourhood_group`, `neighbourhood`, `latitude`, `longitude`, `room_type`, `price`, `minimum_nights`, `number_of_reviews`, `reviews_per_month`, `calculated_host_listings_count`, `availability_365`, `rating`, `bedrooms`, `beds`, `baths`

---

## 📊 Exploratory Data Analysis

### Data Cleaning
- Loaded the dataset into Pandas.
- Checked dataset dimensions and data types.
- Handled missing values (20,770 → 20,736 rows).
- Removed duplicate records (20,736 → 20,724 rows).

### Univariate Analysis
- Distribution of listing prices.
- Room type distribution.
- Listings by neighbourhood group.
- Review count and availability analysis.

### Bivariate Analysis
- Price comparison across boroughs.
- Price variation by room type.
- Relationship between reviews, availability, and price.

### Multivariate Analysis
- Correlation analysis.
- Correlation heatmap of numerical features.

### Geographical Analysis
- Distribution of listings using latitude and longitude.
- Listing density across NYC boroughs.

---

## 📈 Key Insights

- **Manhattan** has the highest average price (about $228) and the most listings (about 8,000), followed by **Brooklyn** (about $187 and 7,700 listings).
- The **Bronx** and **Staten Island** have the fewest listings and the lowest average prices (about $118 each).
- **Entire homes/apartments** (about $223 on average) are priced well above **private rooms** (about $140).
- Price shows almost no correlation with the number of reviews or yearly availability.
- Host activity is uneven: more than half of the listings belong to hosts with multiple properties, and one host manages over 700.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/chlohith06/Airbnb-EDA-Project-with-Python.git
cd Airbnb-EDA-Project-with-Python
```

### 2. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Launch the Notebook

```bash
jupyter notebook "air_bnb (2).ipynb"
```

Make sure `air_bnb data set.csv` is in the same folder as the notebook.

---

## 📌 Conclusion

This project shows how EDA can be used to understand the Airbnb market in New York City. By applying data cleaning, statistical analysis, and visualization, it highlights pricing differences across boroughs, the dominance of entire-home listings, and the concentration of listings among a small set of hosts.

---

## 🔮 Future Scope

- Build a machine learning model to predict Airbnb prices.
- Create an interactive dashboard using Streamlit or Power BI.
- Add interactive map visualizations.
- Analyze seasonal trends in pricing.

---

## 👨‍💻 Author

**Chinni Lohith**

- GitHub: https://github.com/chlohith06
- LinkedIn: https://www.linkedin.com/in/chinni-lohith-66b247452
