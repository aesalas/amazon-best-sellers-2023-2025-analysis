# Amazon Top-Selling Books Analysis (2023–2025)

![Amazon Books Banner](https://images.pexels.com/photos/2946979/pexels-photo-2946979.jpeg?_gl=1*huhyh7*_ga*NDk5NzQ4NDMzLjE3NzEzNjE5MTA.*_ga_8JE65Q40S6*czE3NzEzNjE5MDkkbzEkZzEkdDE3NzEzNjIwODAkajQyJGwwJGgw)  
*(Image: Pexels – books on display)*

**Exploring trends in Amazon best-sellers: the rise of Romantasy, evergreen self-help, author dominance, pricing strategies, and reader engagement from 2023 to 2025.**

## Project Overview

This project analyzes Amazon's top-selling books across three years (2023–2025) using a manually curated Kaggle dataset. Key questions explored:

- Which genres exploded in popularity (e.g., Romantasy in 2024–2025)?
- Which authors consistently dominated the charts?
- How do ratings, review volume, price, and format (Hardcover vs. Kindle) evolve over time?
- What features most strongly predict high reader engagement (review count)?

The analysis includes **EDA**, **feature engineering**, **visualizations**, and a basic **predictive model** (Random Forest for review volume).

Perfect showcase for: data cleaning, storytelling with visuals, trend analysis, and basic ML in a real-world cultural context.

## Dataset

- **Source**: [Top Selling Books Data (2023-2025)](https://www.kaggle.com/datasets/thedrzee/top-selling-books-data2023-2025) by thedrzee on Kaggle
- **Description**: This dataset provides a comprehensive analysis of book market dynamics, offering three yearly snapshots of the top best-selling books from 2023, 2024, and 2025. It is a valuable resource for studying how literary popularity shifts, identifying recurring authors like Sarah J. Maas and Rebecca Yarros, and tracking the dominance of genres such as "Romantasy" and psychological thrillers.
- **Files**: 3 CSVs (one per year: e.g., books_2023.csv, books_2024.csv, books_2025.csv) or a combined file.
- **Columns** (approximate based on dataset description):
  - Book name
  - Author
  - Rating (out of 5)
  - Reviews count
  - Form (Hardcover, Paperback, Kindle, etc.)
  - Price (USD)
  - Reading age
  - Print Length (pages)
  - Publishing date
  - Genre (e.g., Romantasy, Self-Help, Thriller, Fiction)
- **Time period**: 2023–2025 (Amazon rankings)
- **Rows**: ~150–500 total (varies by exact files)
- **License**: Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)

## Tech Stack

- **Language**: Python 3
- **Core libraries**:
  - pandas (data manipulation)
  - matplotlib & seaborn (visualizations)
  - scikit-learn (modeling & evaluation)
  - numpy
- **Environment**: Jupyter Notebook (recommended) or Google Colab
- **Optional extras**: plotly (interactive plots), streamlit (simple dashboard)

## Project Structure
amazon-best-sellers-2023-2025/  
├── data/                     # Put downloaded CSVs here (gitignore large files or use .csv example)   
│   ├── books_2023.csv  
│   ├── books_2024.csv  
│   └── books_2025.csv  
├── notebooks/  
│   └── Top_Books_Analysis_2023-2025.ipynb   # Main analysis notebook  
├── images/                   # Saved plots & visuals for README  
├── requirements.txt  
├── README.md  
└── .gitignore  

## How to Run

1. Clone the repo:
   ```
   bash
   git clone https://github.com/YOUR-USERNAME/amazon-best-sellers-2023-2025.git
   cd amazon-best-sellers-2023-2025
   ```
2. Install dependencies:
  ```
  Bash
  pip install -r requirements.txt
  ```
  (Or use a virtual env + pip install pandas matplotlib seaborn scikit-learn jupyter)  
3. Download the dataset from Kaggle and place CSVs in /data/.  
4. Open and run the notebook:  
  ```
  Bash
  jupyter notebook notebooks/Top_Books_Analysis_2023-2025.ipynb
  ```

## Key Findings 



## Visual Highlights
Genre Trends Over Time  
Genre distribution by year – notice Romantasy surge  
Top Authors  
Most frequent top-selling authors 2023–2025  
Price by Format  
Price distribution across formats  

## Future Improvements / Extensions
Add sales proxies or external data (e.g., Goodreads API)  
Build interactive Streamlit dashboard for genre/author filtering  
Time-series forecasting of genre popularity  
Sentiment analysis on review snippets (if expanded dataset)  
Deploy model as a simple web app: "Will your book get high engagement?"  

## Acknowledgments
Dataset: thedrzee on Kaggle  
Inspiration: Tracking cultural reading trends in the post-TikTok/BookTok era  

## License
MIT License – feel free to fork, adapt, and use for your portfolio!  
Made with ❤️ by Alexandra (Cape Coral, FL) – 2026  
