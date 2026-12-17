# Titanic Survival Exploratory Data Analysis (EDA)

An end-to-end Exploratory Data Analysis (EDA) of the Titanic passenger dataset examining demographic, socioeconomic, and family factors associated with passenger survival.

## Repository Contents

- `titanic_dataset.ipynb` — Jupyter Notebook covering data inspection, cleaning, feature engineering, visualization, and key findings.
- `Titanic-Dataset.csv` — Passenger dataset containing 891 records across 12 features.

## Dataset Overview

| Column | Description |
| :--- | :--- |
| `PassengerId` | Unique identifier for each passenger |
| `Survived` | Survival status (`0` = No, `1` = Yes) |
| `Pclass` | Ticket / socioeconomic class (`1` = 1st, `2` = 2nd, `3` = 3rd) |
| `Name` | Passenger name |
| `Sex` | Passenger gender |
| `Age` | Passenger age in years |
| `SibSp` | Number of siblings or spouses aboard |
| `Parch` | Number of parents or children aboard |
| `Ticket` | Ticket number |
| `Fare` | Passenger fare |
| `Cabin` | Cabin number |
| `Embarked` | Port of embarkation (`C` = Cherbourg, `Q` = Queenstown, `S` = Southampton) |

## Workflow & Methodology

1. **Data Inspection & Cleaning**
   - Checked dataset shape, column data types, summary statistics, duplicates, and missing values.
   - Imputed missing `Age` values with the median and `Embarked` values with the mode.
   - Replaced missing `Cabin` values with `'NULL'`.

2. **Feature Engineering**
   - `AgeGroup`: Categorized `Age` into `Child`, `Teenager`, `Adult`, `Middle Age`, and `Senior`.
   - `FamilySize`: Calculated total family size aboard (`SibSp + Parch + 1`).
   - `IsAlone`: Binary indicator denoting solo travelers (`FamilySize == 1`).

3. **Exploratory Visualization**
   - Built distribution, comparison, and correlation plots using `matplotlib` and `seaborn` (count plots, histogram with KDE, box plot, grouped bar plots, and numeric correlation heatmap).

## Key Findings

- **Gender:** Over **74%** of female passengers survived compared to roughly **18.9%** of male passengers.
- **Passenger Class:** Survival rates dropped with ticket class — approximately **63%** in 1st class, **47%** in 2nd class, and **24%** in 3rd class.
- **Age Demographics:** Children (ages 0–12) had a survival rate of roughly **58%**, whereas seniors (60+) had a survival rate of around **22.7%**.
- **Fare:** Survivors paid a higher average fare (**£48.40**) than non-survivors (**£22.12**).
- **Family Size:** Passengers traveling in families of **2 to 4** members had survival rates between **55% and 72%**, higher than solo travelers or families of 5+ members.

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/poojagajjar20/titanic-survival-eda.git
   cd titanic-survival-eda
   ```
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. Open `titanic_dataset.ipynb` in Jupyter or Google Colab.
   > **Note:** The notebook currently loads `/content/Titanic-Dataset.csv` (Google Colab path). When running locally, update the path in the first cell to `Titanic-Dataset.csv`.
