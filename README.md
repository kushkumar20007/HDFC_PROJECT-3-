<div align="center">
 
# 🏦 HDFC Bank Analytics Dashboard
 
### 📊 Deposits • 💳 Loan Portfolio • 🏢 Branch Performance
 
 
**An interactive Power BI report on bank deposits, loans and branch performance (2023–2025)**
 
[Overview](#-overview) • [Pages](#-dashboard-pages) • [Data Model](#-data-model) • [DAX](#-key-dax-measures) • [How to Use](#-how-to-use)
 
</div>
 
---
 
## 🎯 Overview
 
This project turns banking data into a four-page interactive report that helps answer:
 
- 💰 Are branches meeting their **deposit targets**?
- 📈 How are deposits changing **year on year**?
- 🏠 How is the **loan book** spread across products and cities?
- 🏆 Which **branches and regions** perform best?
 
## 📦 Dataset at a Glance
 
| 🔢 Transactions | 🧾 Loan Repayments | 👥 Accounts | 🏢 Branches | 🌆 Cities | 🛍️ Products |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **500,000** | **150,000** | **100,000** | **500** | **8** | **10** |

 ## 🎥 Video Demonstration

[![Watch Video](https://img.shields.io/badge/🎥-Watch_Video-red?style=for-the-badge)](https://drive.google.com/file/d/1LIMVMBQ99y3YKyqsZ8ZSjtbCtdWrmI6Z/view?usp=sharing)

## 🖥️ Dashboard Pages
 
| # | Page | What you will see |
|:-:|------|-------------------|
| 1 | 🏠 **Home** | Landing page |
| 2 | 💳 **Loan Portfolio** | Loan book, active loans, EMI, product mix, city map |
| 3 | 💰 **Deposits vs Targets** | Achievement %, YoY growth, monthly actual vs target, deposit trend |
| 4 | 🏆 **Branch Performance** | Regional and branch comparison, transaction types, average transaction |
 
🎛️ **Interactive filters:** Year, Quarter, Month, Region, Zone, City, Branch and Product (availability varies by page).
 
<!-- Add screenshots: create an "images" folder, save the files there, then remove these comment marks.
## 📸 Preview
![Loan Portfolio](images/loan-portfolio.png)
![Deposits vs Targets](images/deposits-vs-targets.png)
![Branch Performance](images/branch-performance.png)
-->
 
## 🧩 Data Model
 
```mermaid
erDiagram
    DimDate ||--o{ FactTransactions : DateKey
    DimDate ||--o{ FactLoanRepayments : DateKey
    DimBranch ||--o{ FactTransactions : BranchID
    DimBranch ||--o{ FactLoanRepayments : BranchID
    DimBranch ||--o{ BranchDepositTargets : BranchID
    DimBranch ||--o{ DimAccount : BranchID
    DimProduct ||--o{ FactTransactions : ProductCode
    DimProduct ||--o{ FactLoanRepayments : ProductCode
    DimProduct ||--o{ DimAccount : ProductCode
```
 
## 🧮 Key DAX Measures
 
<details>
<summary><b>👉 Click to expand</b></summary>
 
```dax
Total Deposit (Cr) =
DIVIDE(
    CALCULATE(SUM(FactTransactions[Amount]), FactTransactions[TransactionType] = "Deposit"),
    10000000
)
 
Active Loans =
CALCULATE(
    DISTINCTCOUNT(FactLoanRepayments[AccountID]),
    FactLoanRepayments[OutstandingBalance] > 0
)
 
YoY Deposit Growth % =
DIVIDE([Total Deposits] - [PY Deposits], [PY Deposits])
```
 
</details>
 
## 🛠️ Tools & Skills
 
| Tool | Used for |
|------|----------|
| 📊 **Power BI Desktop** | Report design and visuals |
| 🧮 **DAX** | Measures and KPIs |
| 🗂️ **Data Modeling** | Fact and dimension tables |
| 🗺️ **Map Visuals** | City-level analysis |
 
## 🚀 How to Use
 
1. ⬇️ Clone or download this repository.
2. 💻 Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. 📂 Open the `.pbix` file.
4. 🖱️ Use the slicers to explore the data.
 
## 🔮 Future Improvements
 
- ⚠️ Add a proper NPA measure based on days past due
- 🔍 Add drill-through pages for branch details
- 📱 Create a mobile layout
 
## 👤 Author
 
**Your Name**
Kush kumar
 
---
 
<div align="center">
 
⭐ **If you like this project, give it a star!** ⭐
 
<sub>📌 Learning project. Not affiliated with or endorsed by HDFC Bank.</sub>
 
</div>
 
