# Vendor Profitability and Performance Analysis

## Project Overview
This project focuses on analyzing vendor performance to understand the relationship between sales volume, pricing, costs, and profit margins. The objective is to build a structured and reproducible analytics workflow that supports data-driven decision-making in vendor management and inventory planning.

The project is implemented using industry-style practices, separating data ingestion, database handling, and analytical workflows to ensure clarity, scalability, and reproducibility.

---

## Objectives
The primary objectives of this project are to:

- Analyze vendor-level sales and purchasing behavior
- Understand key drivers of profitability and cost structure
- Compare performance between high-performing and low-performing vendors
- Support informed decision-making related to pricing, purchasing, and vendor evaluation

---

## Business Context
Organizations working with multiple vendors often face challenges such as high sales volumes with unclear profitability, inconsistent pricing, and hidden cost drivers. Without structured analysis, it becomes difficult to identify which vendors contribute positively to overall business performance.

This project aims to address these challenges by providing a systematic framework to evaluate vendor performance using quantitative analysis and statistical methods.

---

## Data Ingestion and Storage
Raw data files are ingested into a SQLite database using a reusable ingestion script. The database acts as a single source of truth across all notebooks and scripts. Logging is implemented to track ingestion status and execution time, ensuring transparency and reproducibility.

---

## Analysis Approach
The analysis follows a structured workflow:

1. Data ingestion and validation
2. Data cleaning and preprocessing
3. Feature engineering, including profit and margin calculations
4. Vendor segmentation based on sales performance
5. Statistical analysis and visualization to support insights

This approach ensures that analytical conclusions are supported by clean data and consistent methodology.

---

## Tools and Technologies
The project makes use of the following tools and technologies:

- Python
- Pandas and NumPy for data manipulation
- SQLite and SQLAlchemy for database management
- Matplotlib and Seaborn for visualization
- SciPy for statistical analysis
- Jupyter Notebook for exploratory analysis and documentation

---

## Results and Reporting
Analytical findings, visualizations, and conclusions are documented separately and shared as a report. This separation ensures that the repository focuses on methodology and reproducibility, while results are presented in a dedicated format.

---

## How to Run the Project
1. Clone the repository
2. Install the required dependencies using `requirements.txt`
3. Run the data ingestion script to populate the database
4. Open the notebooks to explore the analysis

---

## Conclusion
This project demonstrates a structured approach to vendor performance analysis using clean engineering practices and statistical reasoning. It is designed to be extensible and adaptable for deeper analysis and real-world business use cases.
