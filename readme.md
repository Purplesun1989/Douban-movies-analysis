# Douban Movie Data Scraper & Visualization Analysis System

This project is a comprehensive data analysis platform that scrapes movie information from Douban, stores it in a MySQL database, and provides a web-based dashboard for visualized insights.

---

## 🚀 Features

* **Deep Data Scraping**: Automatically fetches movie titles, ratings, directors, casts, genres, countries, languages, release dates, durations, summaries, and top reviews.
* **Multi-dimensional Analysis**:
* **Ratings**: Statistics on rating distribution and star-level percentages.
* **Time**: Analysis of movie release years and duration categories (Short, Medium, Long, Extra Long).
* **Geographics**: Distribution of movies by country and language.
* **Talent**: Rankings of the most productive directors and actors.


* **Interactive Visualization**: Integration with Echarts to display dynamic charts and graphs.
* **Data Management**: User authentication system (Login/Registry) and a management table to view or delete movie records.
* **Comment Word Cloud**: Generates word cloud images based on user comments for specific movies.

---

## 🛠️ Tech Stack

* **Backend**: Python Flask.
* **Scraper**: Requests, BeautifulSoup4, JsonPath, Re.
* **Data Processing**: Pandas, Numpy.
* **Database**: MySQL (using PyMySQL and SQLAlchemy).
* **Frontend**: HTML, CSS, Echarts, JavaScript.

---

## 📂 Project Structure

* `app.py`: The main Flask entry point containing all web routes and controller logic.
* `spider.py`: The crawler script that recursively scrapes Douban data and saves it to SQL.
* `myutils/`:
* `homeData.py`: Central data cleaning and DataFrame initialization using Pandas.
* `query.py`: Database connection configuration and SQL execution helper.
* `rateData.py`, `timeData.py`, `actor.py`, etc.: Modular logic for specific data visualizations.


* `static/`: Stores CSS, JavaScript, and generated word cloud images.
* `templates/`: HTML templates for the dashboard, login, and search pages.

---

## ⚙️ Installation & Setup

### 1. Database Configuration

Ensure you have MySQL installed. Create a database named `doubanmovie` and verify your credentials (default: `root`/`root`) in the following files:

* `myutils/query.py`
* `spider.py` (for the SQLAlchemy engine)

### 2. Install Dependencies

```bash
pip install flask pymysql pandas numpy requests beautifulsoup4 sqlalchemy jsonpath lxml

```

### 3. Initialize Data

1. Create a file named `pageNum.txt` in the root directory and write `0` inside it.
2. Run the scraper to populate the database:
```bash
python spider.py

```



### 4. Run the Web Application

```bash
python app.py

```

Visit `http://127.0.0.1:5000` in your browser to access the system.

---

## ⚠️ Important Notes

* **Anti-Crawling**: Douban has strict anti-crawler mechanisms. If you encounter a `TypeError` regarding `bool` objects, it likely means your IP or Cookie has been temporarily blocked. Increase `time.sleep()` values or update your `Cookie` in `spider.py`.
* **Table Consistency**: The crawler writes to the `movies` table by default. Ensure the table name in `spider.py` matches the one used in `homeData.py` (default: `movies`).
* **Data Integrity**: The `comments` field in the database stores JSON strings, which are parsed into Python lists during data loading.

Would you like me to create a requirements.txt file or refine the database schema for this project?