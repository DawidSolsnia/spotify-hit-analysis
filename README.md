# Spotify Streaming Analysis

## Overview

This project explores Spotify streaming data to identify patterns in streaming performance across genres, countries, artists and release years.

The analysis focuses on exploratory data analysis (EDA) and data visualization using Python.

## Dataset

The dataset contains 500 records describing artists, albums and their streaming performance across different countries.

[Dataset on Kaggle](https://www.kaggle.com/datasets/atharvasoundankar/spotify-global-streaming-data-2024)

### Key variables

- Country
- Artist
- Genre
- Release Year
- Total Streams

### Other variables

- Album
- Monthly Listeners
- Total Hours Streamed
- Average Stream Duration
- Platform Type
- Streams Last 30 Days
- Skip Rate

## Project Structure

- `01_data_exploration.ipynb` - initial data exploration and data quality checks
- `02_eda.ipynb` - exploratory data analysis
- `03_insights.ipynb` - key findings and visualizations

## Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

## Key Findings

- R&B has the highest average streams per record among the analyzed genres.
- Sweden has the highest average streams per record among the analyzed countries.
- BTS has the highest total number of streams, while Dua Lipa has a higher average number of streams per record.
- Release year does not show a clear linear relationship with streaming performance.
- Genre distribution varies considerably between countries, with some countries showing strong concentration in specific genres.