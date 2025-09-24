# Analyzing the Impact of Discounts on Profit Margins

This project analyzes how discounts influence sales and profit margins using the **Sample Superstore** dataset. The goal was to explore profitability patterns and test whether profit could be predicted using regression models.

## 📊 Project Overview

* Cleaned and prepared retail sales data (date formatting, shipping time calculation, duplicate checks).
* Conducted Exploratory Data Analysis (EDA) to identify trends across categories, customer segments, states, and shipping modes.
* Visualized sales and profit distributions to uncover performance patterns.
* Investigated the impact of discounts on profit margins, showing that profitability declines significantly beyond 30%.
* Built regression models to test predictability of profit and sales.

## 🔍 Key Findings

1. **Profitability and Discounts:** Profit margins drop sharply when discounts exceed 30%.
2. **Profit Predictability:** Direct regression on profit yielded poor results (negative score).
3. **Sales Prediction:** Using *Quantity* and *Discount* as predictors, sales were modeled with a perfect fit (100% score).
4. **Profit Ratio Model:** By modeling Profit/Sales instead of absolute profit, regression achieved \~75% accuracy, proving profit can be reasonably predicted through sales.

## 🛠️ Tools & Libraries

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Jupyter Notebook

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone https://github.com/rimehamza/Superstore.git
   ```
2. Navigate to the project folder and open the notebook:

   ```bash
   jupyter notebook Group_GF_Notebook.ipynb
   ```
3. Install dependencies if needed:

   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

## 📈 Results

* Profitability is highly sensitive to discounting strategies.
* Sales are strongly predictable using quantity and discount values.
* Profitability is best analyzed using ratios rather than absolute values.

## 👩‍💻 Authors / Contributors

* Rime Hamza Mohammed
* Tsneem Osman Mohamed
* Danish Zafrin bin Mohd Mohzani 
* Matab Elhaj Hamad Ahmed 
