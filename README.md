**# Titanic Passenger Survival Analysis

## What This Project Is About
For my **Week 2 Real-World Dataset Analysis** task, I explored the classic Titanic passenger dataset using Python. The main goal was to dig into who was on board, how they traveled, and what patterns stood out around survival—while getting more hands-on practice with exploratory data analysis (EDA) and data visualization.

## What I Worked On
- Loading and inspecting a real-world dataset in Python
- Finding and dealing with missing values and duplicate rows
- Filtering, sorting, and grouping passenger data
- Engineering a couple of new columns for deeper analysis
- Checking correlations between numerical features
- Turning the findings into clear, easy-to-read charts
- Exporting the cleaned data and summary tables

## Tech Stack
`Python` | `Pandas` | `NumPy` | `Matplotlib` | `Jupyter Notebook` | `Visual Studio Code`

## The Dataset
I used the Titanic dataset (891 passenger records, 12 original columns), covering details like age, ticket fare, passenger class, gender, and whether they survived.

- **Source:** [datasciencedojo/datasets — titanic.csv](https://github.com/datasciencedojo/datasets/blob/master/titanic.csv)

## How I Approached It
1. Imported the Python libraries I needed.
2. Loaded the CSV and did an initial pass to understand the structure and data types.
3. Checked for and handled any duplicate records.
4. Filled in missing values (median for numerical data like age, mode for categorical data like embarked port).
5. Added two calculated columns: `FamilySize` and `SurvivalStatus`.
6. Filtered and sorted records to inspect specific passenger groups.
7. Used grouping and aggregation to compare survival across classes and demographics.
8. Looked at survival rates and checked correlations between numerical columns.
9. Built four visualizations to highlight the main patterns.
10. Saved the cleaned dataset and class-level summaries back to CSV.

## Key Takeaways
- Out of **891 passengers**, **342 survived**—an overall survival rate of roughly **38.38%**.
- **First-class passengers** had the highest survival rate among the three classes.
- **Female passengers** survived at a noticeably higher rate than male passengers.
- The average recorded age was about **29.70 years**.
- **Ticket fare** had a weak positive correlation with survival.

## Visualizations
1. **Passenger Survival Distribution** — A pie chart breaking down the split between survivors and non-survivors.
2. **Survival Rate by Passenger Class** — A bar chart comparing survival rates across 1st, 2nd, and 3rd class.
3. **Passenger Age Distribution** — A histogram showing how passenger ages were spread out.
4. **Age vs. Fare** — A scatter plot looking at whether age had any noticeable relationship with ticket price.

## Project Files

| File | What It Is |
| :--- | :--- |
| `titanic analysis.ipynb` | The main Jupyter notebook with all the code and analysis |
| `titanic.csv` | The raw, original dataset |
| `cleaned_titanic.csv` | The processed dataset after cleaning |
| `class_summary.csv` | Aggregated stats grouped by passenger class |
| `requirements.txt` | Python dependencies needed to run the notebook |
| `outputs/` | Folder containing the saved charts |

## Running It Locally
1. Clone or download this repo.
2. Open the folder in VS Code.
3. Install the required packages from the terminal:

```bash
python -m pip install -r requirements.txt**

A Quick Note on Limitations
This dataset only covers a subset of everyone who sailed on the Titanic. Missing ages were filled using the median, which keeps the data usable but isn't exact. Also, the correlations noted here show associations in the data—not direct cause and effect.

What I Learned
This project was a solid step up in working with messy, real-world data. It gave me practical experience with cleaning pipelines, handling missing values, grouping and aggregating tables, running basic correlation checks, and presenting numbers visually in Python.

Wrapping Up
All in all, this notebook shows how a raw CSV file can be cleaned up and turned into clear, meaningful insights using core Python data tools.

Author: Ashwin R

B.Tech – Artificial Intelligence and Data Science
