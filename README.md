# ecommerce-sales-analysis
SQL and Python analysis of Brazilian e-commerce data (Olist): orders, customers, reviews and delivery
# 🛒 E-commerce Sales Analysis (SQL + Python)

Analysis of about 100,000 orders from Olist, a Brazilian online marketplace (2016–2018).
I used **SQL** to answer business questions and **Python** to visualize the results.

## ❓ Business Questions
1. How many orders were canceled?
2. How many customers buy more than once?
3. Which cities have the most orders?
4. How satisfied are customers (review scores)?
5. Does late delivery affect review scores?

## 🛠️ Tools
- Python (Pandas, Matplotlib)
- SQL (SQLite): SELECT, WHERE, GROUP BY, ORDER BY, JOIN, CASE WHEN, AVG, COUNT(DISTINCT)
- Jupyter Notebook

## 📊 Key Findings
- **625 orders** were canceled.
- **96,096 unique customers**, and about **97% bought only once**. Customer retention is a big opportunity.
- **São Paulo** has the most orders (15,540, about 16%), about twice as many as Rio de Janeiro.
- **58%** of reviews are 5 stars, but 1-star reviews (12%) are more common than 2 or 3 stars (J-shaped distribution).
- **Late deliveries** (about 8% of orders) have an average score of **2.6**, compared to **4.3** for on-time deliveries.

## ⚠️ Limitations
- **Correlation, not causation:** late delivery and low scores are related, but other factors (seller quality, distance) may also play a role.
- **No population data:** big cities naturally have more orders, so I could not compare orders per person.
- **Self-selection bias:** customers with very good or very bad experiences write more reviews.
- **No return data**, and review texts are in Portuguese, so product quality could not be analyzed directly.

## 📁 Data
Brazilian E-Commerce Public Dataset by Olist (Kaggle):
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

The data files are not in this repository because of their size. Download them from Kaggle and put them in the same folder as the notebook.

## ▶️ How to Run
1. Download the CSV files from Kaggle.
2. Open `01_ecommerce_sql_analysis.ipynb` in Jupyter Notebook.
3. Run all cells (Kernel → Restart Kernel and Run All Cells).

## 👩‍💻 Author
Sanaz Afsharnik, M.Sc. student in Applied Computer Science, University of Bamberg
