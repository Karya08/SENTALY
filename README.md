📊 Product Review Sentiment Analyzer (Python NLP)

This project is an **interactive web app** built with [Streamlit](https://streamlit.io/) that analyzes **customer/product reviews** using **VADER Sentiment Analysis (NLP)**.

It allows users to:
✅ Upload CSV datasets of product reviews
✅ Perform **sentiment analysis** (Positive, Neutral, Negative)
✅ Generate **visualizations** (Bar Graph, Pie Chart, Donut, Scatter Plot, Box Plot, Histogram, Stem-and-Leaf Plot, Frequency Polygon, Dot Plot, Density Plot, Pareto Chart, etc.)
✅ Get **star ratings** (1–5) from sentiment scores
✅ Explore data interactively with **AgGrid tables**

🚀 Features

* Sentiment analysis using **VADER** (`vaderSentiment`)
* Interactive **data table editing** (`st-aggrid`)
* Multiple **data visualization techniques** (`plotly`, `stemgraphic`)
* Ability to **upload multiple CSV files**
* Sidebar navigation for selecting analysis type
* Custom **star rating system** based on sentiment score
* **Beautiful UI styling** with Google Fonts

🛠️ Requirements

Make sure you have **Python 3.8+** installed.

Install dependencies using pip:

```bash
pip install streamlit pandas plotly vaderSentiment st-aggrid stemgraphic
```

📂 Project Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/your-username/product-review-sentiment-analyzer.git
   cd product-review-sentiment-analyzer
   ```

2. (Optional but recommended) Create a virtual environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate  # On Linux/Mac
   .venv\Scripts\activate     # On Windows
   ```

3. Install required libraries:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the app:

   ```bash
   streamlit run app.py
   ```


📊 How to Use

1. **Upload CSV file(s)** containing product reviews.
2. **Select the column** you want to analyze (e.g., `Review Text`).
3. Click **“Analyze Sentiments”**.
4. Explore results:

   * Sentiment scores (Positive, Neutral, Negative)
   * Star ratings (1–5 scale)
   * Visualizations (Pie, Bar, Scatter, Histogram, etc.)

📸 Example Visualizations

* **Bar Graph** of sentiments
* **Pie/Donut Charts** of distribution
* **Stem-and-Leaf Plot** for numerical distribution
* **Pareto Chart** for cumulative sentiment frequency
* **Rating Chart** with interactive stars

🧑‍💻 Tech Stack

* **Python**
* **Streamlit** – UI framework
* **VADER Sentiment** – NLP sentiment analysis
* **Plotly** – Interactive visualizations
* **Pandas** – Data handling
* **st-aggrid** – Interactive table editing
* **stemgraphic** – Stem-and-leaf plots
