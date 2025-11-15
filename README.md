# Health Insurance Claims Analysis Project

This project performs end-to-end data analysis on a synthetic Health Insurance Claims dataset. It includes data profiling, cleaning, exploratory data analysis (EDA), and analytical querying using DuckDB. The goal is to uncover patterns related to claim amounts, patient demographics, provider behavior, and claim approval trends.

---

##  Project Structure

Health_insurance_claim/
├── data/
│ ├── raw/
│ └── processed/
│ ├── cleaned_claim.csv
│ ├── eda_summary.csv
│ └── duckdb_summary.xlsx
├── notebooks/
│ ├── 01_data_profiling.ipynb
│ ├── 02_data_cleaning.ipynb
│ ├── 03_EDA.ipynb
│ └── 04_duckdb_analysis.ipynb
├── reports/
│ └── enhanced_claims_profile.html
├── requirements.txt
└── README.md

---

##  Project Workflow

### **1. Data Profiling**
- Initial dataset inspection using pandas + ydata-profiling.
- Generated a full profiling report:
  - Missing values
  - Outlier detection
  - Data types
  - Statistical summary  
- Output: `reports/enhanced_claims_profile.html`

### **2. Data Cleaning**
Steps completed:
- Removed duplicates  
- Standardized column names  
- Handled missing values  
- Validated date formats  
- Corrected inconsistent provider/patient fields  
- Exported cleaned dataset to:  
  `data/processed/cleaned_claim.csv`

### **3. Exploratory Data Analysis (EDA)**
Performed analysis on:
- Claim amount distribution  
- Approval vs. rejection trends  
- Patient age groups  
- Provider specialty behavior  
- Monthly/seasonal trends  

Saved summary output:
- `data/processed/eda_summary.csv`

### **4. DuckDB Analysis**
Executed optimized SQL queries on the cleaned dataset using DuckDB.

Key analyses:
- Claim amount + approval rate by provider specialty  
- High-cost claim patterns  
- Patient age-risk segments  
- Fraud-prone claim indicators  
- Monthly claim volume & cost patterns  

 results exported to:
- `data/processed/duckdb_summary.xlsx`

---
## 🔍 Key Insights

- **Pediatrics** and **Cardiology** had the highest average claim amounts.
- Claim approval rates varied between **31% – 36%** depending on provider specialty.
- Most claims were submitted through **online portals**, with slightly higher approval rates.
- Income, age group, and provider specialty showed meaningful relationships with claim outcomes.
- DuckDB accelerated analytical queries, making large joins and aggregations significantly faster.
---

##  Technologies Used
- **Python**
- **Pandas**
- **NumPy**
- **DuckDB**
- **Matplotlib / Seaborn**
- **ydata-profiling**
- **Jupyter Notebook**
- **openpyxl**

---
### How to Run
### 1. Install dependencies
\`\`\`bash
pip install -r requirements.txt
\`\`\`

### 2. Open the project notebooks in order
\`\`\`text
notebooks/01_data_profiling.ipynb
notebooks/02_data_cleaning.ipynb
notebooks/03_EDA.ipynb
notebooks/04_duckdb_analysis.ipynb
\`\`\`

### 3. View processed outputs
\`\`\`text
data/processed/
\`\`\`
---
##  Results & Outputs

- **Data Profile Report:** `reports/enhanced_claims_profile.html`
- **Cleaned Dataset:** `data/processed/cleaned_claims.csv`
- **EDA Summary:** `data/processed/eda_summary.csv`
- **DuckDB Analytical Report:** `data/processed/duckdb_summary.xlsx`


##  Future Improvements

- Build a predictive model to estimate claim approval likelihood.
- Deploy an interactive dashboard using Streamlit.
- Integrate PostgreSQL as the backend and use DBT for transformations.
- Add automated tests and CI/CD for reproducible workflows.
