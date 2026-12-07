# 🚗 Automobile Dataset — Data Cleaning, Feature Engineering, Group Analysis & Visualization


## 📌 Project Overview
This project performs data cleaning, categorical feature engineering, group-wise analysis, and visualization on the **Automobile dataset** (`Automobile_data.csv`). The goal is to handle missing values, create risk and vehicle-type categories, summarize insurance risk (`symboling`) and `normalized-losses` across body styles and engine locations, visualize the patterns, and export a cleaned dataset.

---

## 📂 Dataset Summary
* **Source:** `Automobile_data.csv`
* **Missing Value Marker:** Missing entries are stored as `?` in the raw file
* **Notebook:** `Task12.ipynb`
* **Output:** `Cleaned_Automobile_Data.csv` (cleaned dataset with the new engineered features)

### 🔑 Key Columns
| Feature | Description |
| :--- | :--- |
| `symboling` | Insurance risk rating (higher means riskier) |
| `normalized-losses` | Relative average loss payment per insured vehicle year |
| `make` | Car manufacturer |
| `body-style` | Body type of the car (sedan, hatchback, wagon, etc.) |
| `engine-location` | Location of the engine (front / rear) |

---

## 🛠️ Data Cleaning & Feature Engineering
The following steps were applied in `Task12.ipynb`:

1. **🔍 Data Inspection:**
   * Viewed the first and last rows with `head()` / `tail()`.
   * Checked the shape and data types using `shape` and `info()`.
2. **🧹 Missing Value Handling:**
   * Replaced `?` placeholders with `NaN`.
   * Calculated the count and percentage of missing values per column.
   * Converted `normalized-losses` to a numeric type.
   * Filled missing `normalized-losses` with the **median of each `body-style` group**, and used the overall median for any values still missing.
3. **⚠️ Risk Category (`risk_category`):**
   * Derived from `symboling`:

| Symboling | Category |
| :--- | :--- |
| `>= 2` | High Risk |
| `0` to `1` | Medium Risk |
| `< 0` | Low Risk |

4. **🚙 Vehicle Type (`vehicle_type`):**
   * Derived from `body-style`:
   * `sedan`, `hatchback`, `wagon` → **Passenger Vehicle**
   * All other body styles → **Other Vehicle**
5. **💾 Export:**
   * The final cleaned dataset is saved as `Cleaned_Automobile_Data.csv`.

---

## 📊 Group-wise Analysis

### Summary by Body Style
Grouped by `body-style`, showing vehicle count, average normalized losses, and average symboling.

### Summary by Engine Location
Grouped by `engine-location`, showing vehicle count, average normalized losses, and average symboling.

---

## 📈 Visualizations & Key Insights

### 1. Number of Vehicles by Body Style
A count plot showing how many vehicles belong to each body style.

<img width="1102" height="636" alt="Screenshot 2026-12-07 202503" src="https://github.com/user-attachments/assets/4a117c33-940b-45ee-a403-ba2d9ecb8f3e" />


---

### 2. Average Normalized Losses by Body Style
A bar plot comparing the average normalized losses across body styles.

<img width="1037" height="682" alt="Screenshot 2026-12-07 202558" src="https://github.com/user-attachments/assets/bfd69a12-5910-47f7-a987-6fdec234ba91" />


---

### 3. Vehicle Distribution by Engine Location
A count plot comparing front-engine and rear-engine vehicles.

<img width="837" height="617" alt="Screenshot 2026-12-07 202626" src="https://github.com/user-attachments/assets/40bcd3ec-e5f4-441e-91f9-57bbc98dcafa" />


---

### 4. Risk Rating Distribution by Body Style
A box plot showing the spread of `symboling` for each body style.

<img width="1047" height="658" alt="Screenshot 2026-12-07 202703" src="https://github.com/user-attachments/assets/57f9b970-6a33-45fa-a152-8961d0a937cb" />


---

## 🚀 How to Run the Notebook
1. Clone this repository or open `Task12.ipynb` in **Google Colab** / **Jupyter Notebook**.
2. Ensure the dataset `/content/Automobile_data.csv` is uploaded to your working directory.
3. Install the required dependencies if running locally:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```
4. Run all cells in order. The cleaned file `Cleaned_Automobile_Data.csv` will be generated at the end.
