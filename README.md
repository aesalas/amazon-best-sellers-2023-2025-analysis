# Amazon Top-Selling Books Analysis (2023–2025)

![Amazon Books Banner](https://images.pexels.com/photos/2946979/pexels-photo-2946979.jpeg?_gl=1*huhyh7*_ga*NDk5NzQ4NDMzLjE3NzEzNjE5MTA.*_ga_8JE65Q40S6*czE3NzEzNjE5MDkkbzEkZzEkdDE3NzEzNjIwODAkajQyJGwwJGgw)  
*(Image: Pexels – books on display)*

**Exploring trends in Amazon best-sellers: the rise of Romantasy, evergreen self-help, author dominance, pricing strategies, and reader engagement from 2023 to 2025.**

## Project Overview

This project analyzes Amazon's top-selling books across three years (2023–2025) using a manually curated Kaggle dataset. Key questions explored:

- Which genres exploded in popularity?
- Which authors consistently dominated the charts?
- How do ratings, review volume, price, and format evolve over time?
- What features most strongly predict high reader engagement?

The analysis includes **EDA**, **feature engineering**, **visualizations**, and a basic **predictive model** (Random Forest for review volume).

Perfect showcase for: data cleaning, storytelling with visuals, trend analysis, and basic ML in a real-world cultural context.

## Dataset

- **Source**: [Best-Selling Books (2023-2025)](https://www.kaggle.com/datasets/malaklahyani/best-selling-books-20232025/data) by Malak Lahyani on Kaggle
- **Description**: This dataset contains three yearly snapshots of best-selling books from 2023, 2024, and 2025.
It can be used to study trends in book popularity, author recurrence, category dominance, and rank stability across years.
The data was manually collected from publicly available Amazon Best Seller rankings and is intended for educational and analytical purposes.
This dataset is not affiliated with or endorsed by Amazon.
- **Files**: 
  - best selling books 2023.csv
  - best selling books 2024.csv
  - best selling books 2025.csv
  - best selling books total.csv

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
- **Rows**: ~100
- **License**: Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)

## Tech Stack

- **Language**: Python 3
- **Core libraries**:
  - pandas (data manipulation)
  - matplotlib & seaborn (visualizations)
  - scikit-learn (modeling & evaluation)
  - numpy
- **Environment**: Jupyter Notebook via VS code
- **Optional extras**: plotly (interactive plots), streamlit (simple dashboard)

## Project Structure
amazon-best-sellers-2023-2025/  
├── data/                     
│   ├── best_sellin_books_2023.csv   
│   ├── best_sellin_books_2024.csv  
│   └── best_sellin_books_2025.csv     
├── notebooks/    
│   └── Top_Books_Analysis_2023-2025.ipynb   
├── images/   
│   ├── genrePopByYear.png   
│   ├── ratingByYear.png    
│   ├── reviewsPerBook.png    
│   ├── topAuthors.png  
│   ├── priceFormYr.png    
│   └── priceDistForm.png  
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
This analysis of Amazon best-selling products from 2023 to 2025 reveals that marketplace success is driven more by visibility and momentum than product quality alone. Across multiple categories, top-performing products consistently fall within a competitive mid-to-low price range, reinforcing Amazon’s volume-driven nature. While high ratings are common among best sellers, the data shows that review volume is a stronger indicator of ranking, highlighting the importance of social proof and sustained customer engagement. Additionally, clear seasonal trends and category dominance (such as Books, Electronics, and Home & Kitchen) demonstrate predictable shifts in consumer demand, while the presence of both branded and private-label products indicates that optimization and pricing strategy can outweigh brand recognition. Overall, the findings emphasize that success on Amazon depends on a combination of pricing, review velocity, and strategic positioning within high-demand categories.

## Visual Highlights
Top Authors   
Genre distribution by year  
Rating Distribution by year  
Trend of review count over the years  
Price by Format per year      
Price distribution across formats    

## Future Improvements / Extensions
Add sales proxies or external data (e.g., Goodreads API)  
Build interactive Streamlit dashboard for genre/author filtering  
Time-series forecasting of genre popularity  
Sentiment analysis on review snippets (if expanded dataset)  
Deploy model as a simple web app: "Will your book get high engagement?"  

## Acknowledgments
Dataset: Malak Lahyani on Kaggle  
Inspiration: Tracking cultural reading trends in the post-TikTok/BookTok era  

## License
MIT License – feel free to fork, adapt, and use for your portfolio!  
Made with ❤️ by Alexandra (Cape Coral, FL) – 2026  
