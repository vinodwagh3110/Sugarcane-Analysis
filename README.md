# Sugarcane Production Analysis

Hi! This is another practice project I made to learn data analysis with Python. In this project, I analyzed sugarcane production data of different countries to find out which countries and continents produce the most sugarcane.

## What is this project about?

I took a dataset of sugarcane production by country (csv file) and did some analysis on it like:

- Cleaned the data (removed extra column, removed missing values)
- Fixed the number format problem (some countries write numbers like `1.000.000,50` instead of `1,000,000.50`, so I had to convert it properly)
- Converted columns from text to numbers (float) so I can do calculations
- Found how many countries from each continent produce sugarcane
- Checked outliers and data distribution using boxplot and distplot
- Found top 10 countries with the highest land (acreage) used for sugarcane
- Found which country produces the maximum sugarcane
- Calculated production percentage and showed top 5 countries' share in a pie chart
- Found which country has the highest yield per hectare
- Checked if countries with more land actually produce more sugarcane (scatter plot)
- Did the same analysis at continent level (which continent produces the most, land vs production, etc.)


## Libraries used

I used these Python libraries:

```
pandas
numpy
matplotlib
seaborn
```

You can install them like this:

```bash
pip install pandas numpy matplotlib seaborn
```

## How to run

1. Keep the `List of Countries by Sugarcane Production.csv` file in the same folder as the notebook.
2. Open `Sugarecane_Production.ipynb` in Jupyter Notebook.
3. Run all the cells one by one from top to bottom.
4. You will see different graphs (bar, pie, boxplot, scatterplot, lineplot) showing the analysis.

## What you will get after running

- Bar chart of number of countries producing sugarcane per continent
- Boxplot and distribution plot to check outliers in the data
- Top 10 countries by land used and by production
- Pie chart of top 5 countries' production share
- Top 10 countries by yield per hectare
- Scatter plot showing land vs production relation
- Continent wise production analysis (bar chart, line plot, pie chart)

## What I learned from this project

- How to clean messy/text-based number data and convert it properly
- How to handle missing values
- How to check outliers using boxplot
- How to use groupby() for continent-wise analysis
- How to make different types of graphs (bar, pie, scatter, line, boxplot) to find insights

