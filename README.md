# Data-analytics-Python Data Analytics Project

Project Overview

This project demonstrates three important concepts of Python and Data Analytics:

1. Web Scraping – Extracting product information from an e-commerce website using Python and BeautifulSoup.
2. Exploratory Data Analysis (EDA) – Understanding datasets through statistical analysis, missing-value detection, and data visualization.
3. Sentiment Analysis – Analyzing text data and classifying customer reviews into Positive, Negative, and Neutral categories.

Tasks Implementation

Task 1: Web Scraping Using Python & BeautifulSoup

Objective: Extract product details such as title, price, and availability from a website.

Libraries Used:

- Pandas
- Requests
- BeautifulSoup

Output:

- Extracted product details.
- Saved dataset as "scraped_products.csv".

Task 2: Exploratory Data Analysis (EDA)

Objective: Analyze the dataset to understand its structure, statistical information, missing values, and numerical correlations.

Libraries Used:

- Pandas
- NumPy
- Matplotlib
- Seaborn

Output:

- Dataset information.
- Summary statistics.
- Missing-value report.
- Correlation heatmap saved as "eda_correlation_heatmap.png" (when numerical columns are available).

Task 4: Sentiment Analysis Using NLTK / VADER

Objective: Analyze text data and classify reviews based on their sentiment.

Libraries Used:

- NLTK
- Pandas

Output:

- Positive sentiment
- Negative sentiment
- Neutral sentiment
- Compound sentiment scores

Technologies Used

- Python
- Pandas
- NumPy
- Requests
- BeautifulSoup
- Matplotlib
- Seaborn
- NLTK (VADER)

Installation

Install the required Python libraries using:

pip install pandas numpy requests beautifulsoup4 matplotlib seaborn nltk

Project Structure

Python-Data-Analytics/
│
├── task1_web_scraping.py
├── task2_eda.py
├── task4_sentiment_analysis.py
│
├── scraped_products.csv
├── eda_correlation_heatmap.png
│
├── README.md
└── requirements.txt

How to Run the Project

1. Clone or download the repository.
2. Install the required libraries.
3. Run the Python files separately.

python task1_web_scraping.py
python task2_eda.py
python task4_sentiment_analysis.py

Note: Replace the sample URL in Task 1 with a valid website URL. Run Task 1 before Task 2 because EDA uses the generated CSV file.

Learning Outcomes

- Understanding web scraping techniques.
- Extracting and storing structured data.
- Performing exploratory data analysis.
- Creating data visualizations.
- Understanding sentiment analysis using NLP.

Conclusion

This project provides practical experience with Python libraries used in data analytics. It demonstrates how to collect, analyze, visualize, and interpret data using different Python techniques.

---

Project Category: Python / Data Analytics
Language: Python
Status: Completed (based on the provided task implementations)
