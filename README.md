# Zomato Exploratory Data Analysis (EDA)

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4C72B0)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

## Overview

Exploratory Data Analysis (EDA) of a Zomato restaurant dataset using Python to examine restaurant categories, customer ratings, voting patterns, online ordering, table booking availability, and approximate dining costs for two people.

---

## Repository Structure

| File | Description |
|---|---|
| [`zomato_EDA_project.ipynb`](./zomato_EDA_project.ipynb) | Jupyter Notebook containing data cleaning, exploratory queries, and visualizations |
| [`zomato_data.csv`](./zomato_data.csv) | Supplied restaurant dataset (`148` records, `7` columns) |
| [`Zomato_EDA_Project_Report.pdf`](./Zomato_EDA_Project_Report.pdf) | Formatted PDF report documenting objectives, findings, and charts |
| [`PPT.pptx`](./PPT.pptx) | Presentation deck summarizing workflow, business questions, and insights |
| [`README.md`](./README.md) | Project documentation |

---

## Tech Stack

- **Language:** Python
- **Environment:** Jupyter Notebook
- **Data Manipulation:** Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn

---

## Dataset

The supplied CSV ([`zomato_data.csv`](./zomato_data.csv)) contains **148 restaurant records** across **7 columns**:

| Column | Description |
|---|---|
| `Restaurant Name` | Name of the restaurant |
| `Online_Order` | Whether online ordering is available (`Yes` / `No`) |
| `Book_Table` | Whether table booking is available (`Yes` / `No`) |
| `Rate` | Customer rating formatted as `<score>/5` (e.g., `4.1/5`) |
| `Votes` | Total number of customer votes |
| `Approx_Cost(For Two People)` | Approximate cost for two diners |
| `Listed_In(Type)` | Restaurant category (`Dining`, `Cafes`, `other`, `Buffet`) |

---

## Getting Started

1. **Clone the repository**

   ```bash
   git clone https://github.com/Anupthakurr/zomato-data-engineering.git
   cd zomato-data-engineering
   ```

2. **Install dependencies**

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

3. **Run the notebook**

   ```bash
   jupyter notebook zomato_EDA_project.ipynb
   ```

> **Note:** [`zomato_data.csv`](./zomato_data.csv) stores headers in mixed case (e.g., `Rate`, `Listed_In(Type)`), while cells in [`zomato_EDA_project.ipynb`](./zomato_EDA_project.ipynb) reference lowercase column names (e.g., `rate`, `listed_in(type)`). Standardize headers after loading (`df.columns = df.columns.str.lower()`) when executing the notebook end-to-end.

---

## Data Cleaning & Preparation

- Parsed `Rate` values from `X/5` text strings into numeric `float` values.
- Standardized column names to lowercase and simplified the approximate cost column (`approx_cost`) for analysis.
- Checked for missing values and fully duplicated rows (**0 missing values** and **0 exact duplicate rows** found).

---

## Exploratory Questions

1. How many customer votes has each restaurant type received?
2. How many restaurants offer table booking?
3. Which five restaurants have the highest number of votes?
4. Is there a relationship between restaurant ratings and customer votes?
5. What is the average rating for each restaurant type?
6. Which restaurant type is most common in the dataset?
7. What ratings do restaurants most commonly receive?
8. Which restaurant type has the highest average cost for two people?
9. Do restaurants offering online ordering have higher ratings?
10. Which restaurant types have more records without online ordering?

---

## Key Findings

### Category Breakdown

| Category | Restaurants | Share | Total Votes | Avg Rating | Avg Cost (For Two) | Online Order (`Yes` / `No`) |
|---|---:|---:|---:|---:|---:|---:|
| Dining | 110 | 74.3% | 20,363 | 3.57 | 357.27 | 33 / 77 |
| Cafes | 23 | 15.5% | 6,434 | 3.77 | 545.65 | 15 / 8 |
| other | 8 | 5.4% | 9,367 | 3.91 | 668.75 | 6 / 2 |
| Buffet | 7 | 4.7% | 3,028 | 3.84 | 671.43 | 4 / 3 |

### Highlights

- **Dominant category:** `Dining` makes up **74.3%** (`110` of `148`) of the dataset and accounts for the highest total votes (`20,363`).
- **Table booking:** Available at only **8** restaurants (`5.4%`), compared with **140** (`94.6%`) without table booking.
- **Most voted listings:** `Empire Restaurant` (`4,884` votes), `Meghana Foods` (`4,401` votes), `Onesta` (`2,556` votes across two records), and `Kabab Magic` (`1,720` votes).
- **Ratings & votes:** Overall ratings have a **mean of `3.63`**, **median of `3.7`**, and **mode of `3.8`**, showing a moderate positive correlation (`~0.49`) between rating and vote count.
- **Cost & category ratings:** `Buffet` has the highest average cost for two (`671.43`), whereas the `other` category holds the highest average rating (`3.91`).
- **Online ordering impact:** Restaurants offering online ordering (`58` records) average **`3.86`** in rating, compared with **`3.49`** for those without it (`90` records). `Dining` has the largest share without online ordering (`77` records marked `No`).

---

## Scope & Limitations

These findings reflect only the **148 restaurant records** provided in [`zomato_data.csv`](./zomato_data.csv) and should not be generalized to all Zomato listings.

---

## Author

**Anup Kumar Thakur**  
GitHub: [@Anupthakurr](https://github.com/Anupthakurr)
