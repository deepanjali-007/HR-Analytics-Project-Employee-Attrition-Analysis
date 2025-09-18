# 📊 HR Analytics Project – Employee Attrition Analysis  

## 🔹 Project Overview  
Employee attrition is one of the most critical challenges organizations face today. High turnover impacts productivity, increases hiring costs, and affects team morale.  

This project analyzes the **IBM HR Analytics Attrition Dataset** (from Kaggle) to uncover factors influencing employee attrition and provide actionable insights for HR decision-making.  

It demonstrates **end-to-end data analysis**, including data cleaning, feature engineering, exploratory data analysis (EDA), visualization, insights extraction, and business recommendations.  

---

## 🔹 Objectives  
- Analyze employee attrition patterns.  
- Identify key factors driving attrition.  
- Provide data-driven HR retention strategies.  
- Build a dashboard to visualize attrition trends across demographics and job-related variables.  

---

## 🔹 Dataset Description  
- **Source**: [Kaggle – IBM HR Analytics Employee Attrition Dataset](https://www.kaggle.com/pavansubhasht/ibm-hr-analytics-attrition-dataset)  
- **Size**: 1,470 employees × 35 columns  
- **Key Features**:  
  - Demographics: `Age`, `Gender`, `MaritalStatus`  
  - Job-related: `Department`, `JobRole`, `JobSatisfaction`, `YearsAtCompany`, `OverTime`  
  - Compensation: `MonthlyIncome`, `SalaryHike`, `StockOptionLevel`  
  - Target Variable: `Attrition` (Yes/No)  

---

## 🔹 Methodology  

1. **Data Cleaning & Preparation**  
   - Removed irrelevant columns (`EmployeeCount`, `StandardHours`, `Over18`).  
   - Converted categorical variables (`Attrition`, `OverTime`, `Gender`, etc.) into categories.  
   - Created derived features:  
     - `TenureGroup` (0–2 yrs, 3–5 yrs, 6–10 yrs, 10+ yrs).  
     - `SalaryBand` (Low, Medium, High, Very High).  

2. **Exploratory Data Analysis (EDA)**  
   - Univariate analysis (distribution of age, gender, income).  
   - Bivariate analysis (attrition by department, overtime, salary, tenure).  
   - Correlation analysis for numeric features.  

3. **Dashboard Development**  
   - Built a dashboard with key visuals:  
     - Attrition by Department  
     - Attrition by Gender  
     - Attrition by Salary Band  
     - Attrition by Overtime Status  
     - Attrition by Tenure Group  
     - Income Distribution vs Attrition  

4. **Insights Extraction**  
   - Translated numbers into HR strategies.  

---

## 🔹 Key Findings  

### 📌 1. Overall Attrition Rate  
- **Attrition: 16.1%** (237 out of 1,470 employees).  

### 📌 2. Attrition by Department  
- **Sales Department**: Highest attrition at **20%**.  
- **Research & Development (R&D)**: 14%.  
- **Human Resources (HR)**: 19%.  

### 📌 3. Attrition by Gender  
- **Male Attrition Rate**: 17%.  
- **Female Attrition Rate**: 14%.  

### 📌 4. Attrition by Salary Band  
- **Low Salary Band**: 28% attrition.  
- **Medium Salary Band**: 17% attrition.  
- **High Salary Band**: 11% attrition.  
- **Very High Salary Band**: 7%.  

### 📌 5. Attrition by Overtime Status  
- **Overtime = Yes**: 30% attrition.  
- **Overtime = No**: 10%.  

### 📌 6. Attrition by Tenure Group  
- **0–2 years at company**: 38% attrition.  
- **3–5 years**: 12%.  
- **6–10 years**: 7%.  
- **10+ years**: 5%.  

### 📌 7. Compensation Insights  
- Employees who left had a **median monthly income of ~$4,200**, while retained employees had **~$6,200**.  

---

## 🔹 Business Recommendations  

✅ **Improve Onboarding & Mentorship** – Since 38% of exits occur within the first 2 years, focus on structured onboarding and mentorship programs.  

✅ **Review Compensation Structure** – Employees in the lowest salary band have a **4× higher attrition rate**. Competitive pay reviews are needed.  

✅ **Work-Life Balance Initiatives** – Attrition among overtime workers is **3× higher**. HR should monitor workload and reduce overtime dependency.  

✅ **Department-Specific Retention Plans** – Sales and HR departments face the highest attrition. Conduct exit interviews, redesign incentives, and improve engagement.  

✅ **Focus on Employee Engagement** – Enhance career growth, training opportunities, and recognition programs to improve job satisfaction.  

---

## 🔹 Tools & Technologies  
- **Python**: Pandas, NumPy, Matplotlib, Seaborn  
- **Google Colab** for analysis  
- **Power BI/Tableau (optional)** for interactive dashboards  
- **GitHub** for documentation & sharing  

---

## 🔹 Conclusion  
This HR Analytics project demonstrates how **data-driven insights** can help organizations reduce employee attrition. By addressing key issues such as compensation, overtime, and department-specific challenges, HR teams can significantly **lower turnover rates and improve employee satisfaction**.  

---

## 🔹 Project Files  
📂 `HR_Analytics_Notebook.ipynb` – Complete Python analysis  
📂 `HR_Attrition.csv` – Dataset (via Kaggle link)  
📂 `HR_Analytics_Report.pdf` – Detailed report with charts  
📂 `Visuals/` – Dashboard plots and graphs  

---

✨ Developed with passion for **Data Analytics & HR Strategy** ✨  
