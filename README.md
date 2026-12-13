# ⚽ EPL 2020-21 Exploratory Data Analysis

!\[Python](https://img.shields.io/badge/Python-3.9%2B-blue)
!\[pandas](https://img.shields.io/badge/pandas-EDA-150458)
!\[Seaborn](https://img.shields.io/badge/Seaborn-visualisation-4c72b0)
!\[License](https://img.shields.io/badge/License-MIT-green)

An exploratory data analysis of player statistics from the **2020-21 English Premier League** season,
built with Python, pandas, NumPy, Matplotlib and Seaborn. It covers goals, assists, penalties, squad
composition, ages, discipline and how well expected goals (xG) matched real finishing.

## 📌 Project overview

|||
|-|-|
|**Dataset**|532 players, 20 clubs, 18 columns|
|**Goal**|Understand scoring, creativity, squad makeup and finishing quality|
|**Tools**|pandas, NumPy, Matplotlib, Seaborn|
|**Notebook**|[`notebooks/EPL\_2020-2021\_EDA.ipynb`](notebooks/EPL_2020-2021_EDA.ipynb)|

### Questions answered

1. Who scored and created the most, and how clinical were penalty takers?
2. What do squads look like by nationality, size and age?
3. Which players over- or under-performed their expected goals?
4. Which statistics are most strongly related?

## 📂 Repository structure

```
epl-2020-21-eda/
├── data/
│   └── EPL\_20\_21.csv          # player-level season statistics
├── notebooks/
│   └── EPL\_2020-2021\_EDA.ipynb
├── images/                    # charts exported from the notebook
├── requirements.txt
├── LICENSE
└── README.md
```

## 🗂️ Data dictionary

|Column|Description|
|-|-|
|`Name`, `Club`, `Nationality`, `Position`, `Age`|Player information|
|`Matches`, `Starts`, `Mins`|Appearances and minutes played|
|`Goals`, `Assists`|Goals scored and assists|
|`Penalty\_Goals`, `Penalty\_Attempted`|Penalties scored and taken|
|`Passes\_Attempted`, `Perc\_Passes\_Completed`|Passing volume and accuracy|
|`xG`, `xA`|Expected goals and assists (per-90-minute values)|
|`Yellow\_Cards`, `Red\_Cards`|Disciplinary record|

The notebook adds engineered columns: `Mins\_Per\_Match`, `Goals\_Per\_Match`, `Primary\_Position`,
`Age\_Group`, `xG\_Total` (season xG) and `Goals\_vs\_xG`.

## 🔍 Key findings

* **Clean data:** no missing values and no duplicate rows.
* **Top scorers:** Harry Kane (23), Mohamed Salah (22) and Bruno Fernandes (18). Manchester City had the most goals as a club (82).
* **Penalties:** 102 of 125 were scored, a conversion rate of about 82%.
* **Assists:** assists equal about 69% of goals in the dataset.
* **Squads:** England supplied 192 of the 532 players, well ahead of France (31), Brazil (27) and Spain (26). About 72% of players were aged 21-30.
* **Finishing vs xG:** Son Heung-min (17 goals from about 10.4 season xG) and Gareth Bale were the biggest over-performers among players with 5+ goals. Timo Werner and Jamie Vardy finished below their xG.
* **Correlations:** goals correlate with xG (about 0.68) and assists with xA (about 0.56).

### Sample visuals

|Top scorers|Goals vs xG|
|-|-|
|!\[Top scorers](images/02\_top\_scorers.png)|!\[Goals vs xG](images/11\_goals\_vs\_xg.png)|

|Club goals and assists|Correlation heatmap|
|-|-|
|!\[Club goals and assists](images/04\_club\_goals\_assists.png)|!\[Correlation heatmap](images/12\_correlation\_heatmap.png)|

## 🚀 Getting started

```bash
# 1. Clone the repository
git clone https://github.com/shamymwamuye/epl-2020-21-eda.git
cd epl-2020-21-eda

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\\Scripts\\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch the notebook
jupyter notebook notebooks/EPL\_2020-2021\_EDA.ipynb
```

The notebook reads `../data/EPL\_20\_21.csv` with a relative path, so it runs from any machine
without editing file paths.

## ⚠️ Limitations

* Covers a single season, with no match-level or defensive data.
* Goal totals are summed from player rows and do not equal the official league total.
* `xG` and `xA` are per-90 values; the notebook converts xG to a season total before comparing with goals.

## 🔭 Next steps

* Repeat the analysis on the 2025-26 season using the same columns.
* Add team-level results (points, goal difference).
* Build a simple regression model to predict goals from xG, minutes and position.

## 👤 Author

**Shamy Mwamuye**  
GitHub: [@shamymwamuye](https://github.com/shamymwamuye)

## 📄 License

Released under the [MIT License](LICENSE).

