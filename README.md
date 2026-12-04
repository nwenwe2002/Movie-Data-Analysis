# Movie Data Analysis 

## Project Overview

This project analyses movie data using Python to explore movie trends, box office performance, popular genres, and director performance. It looks at different aspects of the movie industry to find patterns and understand what the data shows.

## Project Objectives

- Explore movie releases, box office revenue, and IMDb ratings over the years.
- Compare movie budgets with revenue, profit, and ROI.
- Find the most popular and profitable movie genres.
- Compare directors based on their movie ratings and box office performance.

## Dataset

**TMDB Movie Dataset**

Source: [Kaggle - Movie Dataset for Analytics and Visualization](https://www.kaggle.com/datasets/mjshubham21/movie-dataset-for-analytics-and-visualization)

The dataset contains movie titles, genres, release dates, budgets, worldwide box office revenue, IMDb ratings, and directors.

## Tools Used

- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

## Data Cleaning & Preparation

- Loaded and inspected the dataset using Pandas.
- Checked for missing values and data types.
- Converted the release date column into datetime format.
- Created a `ProfitUSD` column by subtracting the budget from worldwide box office revenue.
- Calculated `ROI` using the formula: (Profit / Budget) × 100.

## Key Questions

### 1. Movie Trends Over Time
- How has the number of movies released changed over the years?
- How has worldwide box office revenue changed over time?
- How have average IMDb ratings changed over the years?

### 2. Budget vs Financial Success
- What is the relationship between movie budgets and worldwide box office revenue?
- Does a higher movie budget guarantee a higher ROI?
- What do the correlation results show about budget, revenue, and ROI?

### 3. Popular and Profitable Genres
- Which movie genres are the most popular?
- Which genres generate the highest box office revenue?
- Which genres generate the highest profit?
- How has box office revenue changed across different genres over time?

### 4. The Best Directors
- Which directors have made the most movies?
- Which directors have the highest average IMDb ratings?
- Which directors have the highest average box office revenue?
- Which directors perform well in both ratings and box office revenue?

## Analysis & Visualisation

The project uses Pandas to analyse and organise the data, while Matplotlib and Seaborn are used to create charts and visualise the results.

Some of the techniques used include:

- Data cleaning and preparation
- Grouping and aggregation using `groupby()`
- Sorting and filtering data
- Calculating profit and ROI
- Correlation analysis
- Ranking directors
- Creating line charts, bar charts, and scatter plots


## How to Use

1. Download or clone this repository.
2. Open `Movie_Data_Analysis.ipynb` in Google Colab.
3. Upload `movies_dataset.csv`.
4. Run the notebook cells to view the analysis and charts.

## Disclaimer

This project is for learning and portfolio purposes. The analysis is based on the dataset used and may not represent actual movie industry performance.
