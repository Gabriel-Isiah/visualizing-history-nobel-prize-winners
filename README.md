# 🏅 Nobel Prize Data Analysis

An exploratory data analysis project on Nobel Prize laureates from 1901 to 2023, originally completed as part of a **DataCamp guided project** — then extended with additional self-driven analysis and visualizations beyond the required scope.

---

##  Dataset

- **Source:** Nobel Prize API via DataCamp
- **File:** `data/nobel.csv`
- **Coverage:** All Nobel Prize winners from 1901 to 2023
- **Fields include:** Laureate name, year, category, gender, birth country, and more

---

##  Required Analysis (Project Questions)

These questions were part of the official DataCamp project requirements:

| # | Question | Answer |
|---|----------|--------|
| 1 | Most commonly awarded gender and birth country? | **Male** / **United States of America** |
| 2 | Which decade had the highest ratio of US-born winners? | **2000s** |
| 3 | Which decade–category combo had the highest proportion of female laureates? | **2020s – Literature** |
| 4 | Who was the first woman to win a Nobel Prize, and in what category? | **Marie Curie – Physics** |
| 5 | Which individuals/organizations have won more than one Nobel Prize? | Multiple laureates identified (e.g., Marie Curie, the ICRC) |

---

##  Extra Analysis (Self-Initiated Insights)

Going beyond the required questions, I explored additional trends and generated original insights using custom visualizations:

###  Female Representation Over Time
- Plotted the proportion of female Nobel laureates by decade using a line chart
- **Insight:** Female representation was extremely low for most of the 20th century but shows a clear upward trend in recent decades

###  US-Born Laureates Over Time
- Tracked the proportion of US-born winners across decades
- **Insight:** US dominance grew strongly from the early-to-mid 20th century, then fluctuated in recent decades with a dip around 2010 before a partial recovery in 2020

###  Female Representation by Category
- Compared the proportion of female laureates across all Nobel Prize categories using a bar chart
- **Insight:** Literature and Peace have the highest representation of women among their recipients

###  Total Awards by Category
- Counted and ranked all categories by total number of prizes awarded
- **Insight:** Medicine, Physics, and Chemistry have historically awarded the most prizes, reflecting their broader scope and annual consistency

###  Top 10 Countries by Nobel Laureate Count
- Identified the top 10 birth countries of all Nobel laureates
- **Insight:** The United States leads by a wide margin, followed by the United Kingdom and Germany — indicating a strong geographic concentration of Nobel recognition

---

## 🛠️ Skills & Tools Used

### Languages & Libraries
- **Python** — core language
- **Pandas** — data loading, filtering, grouping, aggregation
- **NumPy** — decade bucketing with `np.floor()`
- **Seaborn** — statistical data visualization (`relplot`, `catplot`)
- **Matplotlib** — plot customization and display

### Data Analysis Techniques
- Boolean column creation for filtering (e.g., `is_female`, `us_born`)
- `groupby` + `.mean()` for computing proportions across groups
- `value_counts()` for frequency analysis
- `nlargest()` for top-N ranking
- Multi-column groupby for combined dimension analysis (decade × category)
- Sorting and indexing to extract specific records (e.g., first female winner)
- Lambda functions with `.loc[]` for conditional filtering

### Data Visualization
- Line charts for time-series proportion trends
- Bar charts for categorical comparisons
- Chart customization: titles, axis labels, tick rotation, figure sizing

---

##  What I Learned

- How to engineer new features from existing columns (e.g., deriving `decade` from `year`)
- How to compute and compare proportions across groups using pandas aggregation
- How to combine multiple groupby dimensions to uncover intersectional insights
- How to build and customize multi-panel visualizations with Seaborn's figure-level functions
- How to move from answering fixed questions to generating my own hypotheses and validating them with data

---

##  How to Run

1. Clone this repository
2. Make sure you have the required libraries installed:
   ```bash
   pip install pandas numpy seaborn matplotlib
   ```
3. Place the `nobel.csv` dataset in a `data/` folder
4. Open and run `notebook.ipynb` in Jupyter

---

##  Project Context

This project was completed on [DataCamp](https://www.datacamp.com) as a guided project. The required analysis was finished in full, after which I invested extra time to explore additional questions independently — applying the same techniques to generate new insights not covered by the original project brief.