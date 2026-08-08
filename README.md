# 🧬 SpendDNA: Your Wallet's Year-End Story

![SpendDNA Colab Notebook and Screenshots]((https://drive.google.com/drive/folders/1RZFrd_7KIfT82ZXJpO2-7gt5uVE0RxAz?usp=drive_link))
*(Above: A screenshot of the tool running on my personal 6-month bank statement)*

## 📌 Project Overview
Every Indian student opens a UPI app multiple times a day, yet tracking where that money actually goes remains a challenge. **SpendDNA** is a custom-built transaction analytics pipeline that parses messy, real-world bank exports and decodes your financial fingerprint. 

This project was built as an industry-graded minor project for **The Unlox Academy**. It takes a raw, noisy CSV of 6-month transactions and produces a clean, "Spotify-Wrapped" style financial dashboard.

## 🚀 Key Features Built
1. **The Transaction Parser:** Handles 4 distinct mixed date formats, cleans varied currency string notations (₹, Rs., commas), and standardizes debit/credit types.
2. **Rule-Based Vendor Extractor:** Normalizes highly obfuscated transaction descriptions (e.g., extracting "Swiggy" from "BUNDL Tech P L") using a custom canonical mapping dictionary.
3. **Category Tagger:** Classifies transactions into 12 macro-spending buckets (Food Delivery, Quick Commerce, Investments, etc.).
4. **Time-of-Day Analysis:** Extracts transaction hours to build a frequency matrix, detecting specific behavioral habits (like late-night food delivery spikes).
5. **Mathematical Anomaly Detection:** Calculates Z-scores strictly using Pandas arithmetic `(x - mean) / std` within individual categories to flag top extreme outlier expenses.
6. **Archetype Profiling:** Uses multi-step logic chains to assign financial personality tags (e.g., "The Impulsive Shopaholic", "The Smart Saver").
7. **Next-Month Forecasting:** Uses pure NumPy to calculate rolling 3-month averages and forecast future spend.

## 🛠️ Tech Stack & Strict Constraints
To simulate real-world data engineering discipline, this project was built under strict constraints:
* **Python, Pandas, & NumPy ONLY.**
* **❌ NO Regex (`re` module):** All data cleaning and vendor extraction relies entirely on core string methods.
* **❌ NO ML/Stats Libraries:** Scikit-learn, SciPy, and Statsmodels were forbidden. All statistical formulas (like Z-score) were coded from scratch.
* **❌ NO Plotting Libraries:** Matplotlib and Seaborn were avoided in favor of ASCII-based console visualizations.

## 💻 How to Run
1. Clone this repository.
2. Ensure you have Jupyter Notebook or Google Colab, along with `pandas` and `numpy` installed.
3. Keep the `DADS MP2 Dataset.csv` in the same directory as the notebook.
4. Run all cells in `SpendDNA_Tanmay_Purushottam_Bokade.ipynb` to view the analysis on the synthetic dataset.
5. *Bonus:* Swap out the dataset with your own cleaned bank statement CSV to generate your personal SpendDNA report!

---
*Developed by Tanmay Bokade | Computer Engineering, VESIT*
