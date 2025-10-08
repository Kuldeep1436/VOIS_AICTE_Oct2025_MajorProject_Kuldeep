# Netflix Data Visualization and Insights

VOIS_AICTE_Oct2025_MajorProject_Kuldeep

This project analyzes the Netflix dataset to understand trends in Movies and TV Shows, popular genres, content duration, and contributions from different countries. The analysis is done using Python and Jupyter Notebook.

## Project Overview

The dataset contains 7,789 records and 11 columns, covering Netflix content from 2008 to 2021. Key attributes include Title, Director, Cast, Country, Release Date, Rating, Duration, Type, and Genre.

The main goal of this project is to provide insights into Netflix's content strategy and trends, which can help in strategic decision-making for content acquisition and production.

## Problem Statement

Netflix is one of the leading streaming platforms globally. With increasing competition from Amazon Prime, Disney+, and other OTT platforms, understanding content trends is essential.

This project addresses the question: How has Netflix’s content distribution evolved over the years in terms of Movies vs TV Shows, genres, and country contributions? The insights can help identify popular genres, audience preferences, and areas for content expansion.

## Objectives

* Analyze the distribution of Movies vs TV Shows over the years.
* Identify the most popular genres and how their popularity has changed.
* Compare country-wise contributions to Netflix’s catalog.
* Visualize trends and distributions clearly using charts.

## Tools and Libraries

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

## Visualizations and Insights

* Movies vs TV Shows by Year: Shows yearly growth and comparison.
* Top Genres: Most popular genres on Netflix.
* Top Countries: Country-wise contributions to Netflix content.
* Duration Distribution: Duration comparison between Movies and TV Shows.

All plots are stored in the `images` folder.

## Project Structure

```
VOIS_AICTE_Oct2025_MajorProject_Kuldeep/
│
├── Netflix Dataset.csv          # Original dataset
├── Netflix_cleaned.csv          # Cleaned dataset used for analysis
├── Netflix_Analysis.ipynb       # Jupyter Notebook with code
├── images/                      # Folder containing all generated plots
│   ├── movies_vs_tv_by_year.png
│   ├── top_genres.png
│   ├── top_countries.png
│   └── duration_distribution.png
├── requirements.txt             # Python dependencies
└── README.md                    # Project documentation
```

## How to Run the Project

1. Clone the repository:

```
git clone https://github.com/Kuldeep1436/VOIS_AICTE_Oct2025_MajorProject_Kuldeep.git
```

2. Open the folder in your system.
3. (Optional) Create a virtual environment:

```
python -m venv env
env\Scripts\activate       # Windows
# source env/bin/activate  # Mac/Linux
```

4. Install the required packages:

```
pip install -r requirements.txt
```

5. Open Jupyter Notebook:

```
jupyter notebook
```

6. Run `Netflix_Analysis.ipynb` cell by cell.

## Requirements

The `requirements.txt` file includes:

```
pandas
numpy
matplotlib
seaborn
```

## Results and Insights

* Movies dominate Netflix's content, but TV Shows are increasing steadily.
* Drama and Comedy are the most popular genres.
* The United States, India, and the UK contribute the majority of content.
* Netflix shows growth in international content and diversification of genres.

## Conclusion

This project provides a clear understanding of Netflix's content trends over the years. These insights can guide strategic decisions for content production, acquisition, and global expansion.

## Contact

Author: Kuldeep
GitHub Repository: [https://github.com/Kuldeep1436/VOIS_AICTE_Oct2025_MajorProject_Kuldeep](https://github.com/Kuldeep1436/VOIS_AICTE_Oct2025_MajorProject_Kuldeep)
