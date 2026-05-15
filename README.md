# 🎬 JioHotstar Data Analysis


>Exploratory data analysis of 500+ JioHotstar records using Python (Jupyter Notebook) — covers data cleaning, transformation, and insights, with an interactive Power BI dashboard



---

## 📊 Dataset Overview

| Feature           | Details                              |
|------------------|--------------------------------------|
| Total Records     | 500 rows                             |
| Source Format     | CSV                                  |
| Domain            | OTT Platform — JioHotstar            |
| Key Columns       | Genre, Device, Subscription_Type, Watch_Time_Minutes, Age, Rating, Date |

---

## 🔍 Analysis Workflow

### 1. 🧹 Data Cleaning
- Checked for null values using `isnull().sum()`
- Removed duplicate records using `drop_duplicates()`
- Converted `Date` column to proper `datetime` format

### 2. 📊 Exploratory Data Analysis (EDA)

| Analysis | Method |
|----------|--------|
| Genre Popularity | `value_counts()` + `countplot` |
| Device Usage | `value_counts()` + `countplot` |
| Subscription Type Distribution | `countplot` |
| Avg Watch Time by Genre | `groupby` + `barplot` |
| Avg Watch Time by Device | `groupby` + `barplot` |
| Age Distribution | `histplot` |
| Age vs Watch Time | `scatterplot` |
| Content Rating Distribution | `histplot` |
| Correlation Analysis | `heatmap` with `corr()` |
| Watch Time by Subscription | `groupby` + `barplot` |

### 3. 🔧 Feature Engineering
- Created `Age_Group` column using `pd.cut()` with bins:
  - `Teen` (15–25), `Young Adult` (25–35), `Adult` (35–45), `Senior` (45–60)
- Visualized user distribution by age group

### 4. 📊 Power BI Dashboard
- Interactive filters and slicers
- Visual KPIs across genres, devices, and subscription types
- Watch time trends and rating breakdowns

---

## 💡 Key Insights

| # | Insight | Business Decision |
|---|---------|-------------------|
| 1 | 🎬 **Movies & Series** are the most watched genres | Invest more in original movies and web series |
| 2 | 📱 **Mobile devices** dominate streaming | Optimize the mobile app experience |
| 3 | 📺 **TV users** have the highest average watch time | Improve Smart TV streaming features |
| 4 | 👥 **Most users are aged 20–35** | Focus marketing campaigns on young audiences |
| 5 | ⭐ **Most content ratings are 4+** | Maintain high-quality content production |

---

## 🛠️ Tech Stack

| Tool             | Purpose                              |
|-----------------|--------------------------------------|
| Python 3.10+     | Core programming language            |
| Jupyter Notebook | Interactive analysis environment     |
| Pandas           | Data loading, cleaning, manipulation |
| NumPy            | Numerical operations                 |
| Matplotlib       | Base plotting library                |
| Seaborn          | Statistical visualizations           |
| Power BI         | Interactive dashboard                |



---

## 📌 Topics

`python` `jupyter-notebook` `pandas` `seaborn` `matplotlib` `data-analysis` `eda` `data-cleaning` `feature-engineering` `power-bi` `dashboard` `jiohotstar` `ott-platform` `data-visualization`

---

## 👤 Author

**Akshat Shah**
- GitHub: [@shahakshat02006-create](https://github.com/shahakshat02006-create)

