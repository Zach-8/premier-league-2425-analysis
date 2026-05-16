# ⚽ Premier League 2024/25 — Player Performance Analysis

A Power BI dashboard analysing every outfield player's performance in the 2024/25 Premier League season, with a focus on goal-scoring efficiency, expected goals (xG), and attacking contributions.

---

## 📊 Dashboard Preview

![Dashboard](dashboard_screenshot.png)

---

## 🔍 What This Project Answers

- Which Premier League players are overperforming their xG — and by how much?
- Who are the most clinical finishers in the league?
- Which players are wasting the most chances relative to their xG?
- How do goal contributions vary across teams?

---

## 💡 Key Findings

### Goals vs Expected Goals (xG) — Top 15 Scorers

| Player | Goals | xG | Difference | Verdict |
|---|---|---|---|---|
| Mohamed Salah | 29 | 25.2 | +3.8 | Elite finisher |
| Erling Haaland | 23 | 20.3 | +2.7 | Clinical as expected |
| Bryan Mbeumo | 22 | 12.3 | +9.7 | Biggest overperformer in the league |
| Chris Wood | 20 | 13.4 | +6.6 | Massively outperforming xG |
| Matheus Cunha | 15 | 8.6 | +6.4 | Surprise package of the season |

**Key insight:** Bryan Mbeumo's +9.7 goal overperformance is the standout story of the 2024/25 season. Scoring nearly 10 goals more than his xG suggests elite finishing ability — not just luck. Similarly, Chris Wood and Matheus Cunha both dramatically outperformed their expected output, making them two of the most efficient strikers in the league relative to chance quality.

Haaland's numbers are interesting from the other direction — his xG of 20.3 is itself enormous, reflecting the sheer volume and quality of chances he generates. His goals-to-xG ratio is strong but not as extreme as Mbeumo's, suggesting City's system creates elite chances AND he finishes them well.

---

## 🛠️ Tools & Data

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard building and data visualisation |
| FBref (via Kaggle) | Player statistics source |
| Power Query | Data cleaning and transformation |

**Dataset:** FBref Premier League 2024-25 Player Stats  
**Source:** [Kaggle — fbref-premier-league-202425-player-stats-dataset](https://www.kaggle.com/datasets/siddhrajthakor/fbref-premier-league-202425-player-stats-dataset)  
**Rows:** 574 players | **Columns:** 36 statistical categories

---

## 📁 Repository Structure

```
premier-league-2425-analysis/
│
├── PL_Player_Analysis_2024-25.pbix   # Power BI dashboard file
├── fbref_PL_2024-25.csv              # Raw dataset
├── dashboard_screenshot.png          # Dashboard preview image
└── README.md                         # You are here
```

---

## 🚀 How To Use This Project

1. Download **Power BI Desktop** for free at [powerbi.microsoft.com](https://powerbi.microsoft.com)
2. Clone or download this repository
3. Open `PL_Player_Analysis_2024-25.pbix` in Power BI Desktop
4. The data is embedded — no additional setup needed

---

## 📈 Charts Included

- **Goals vs xG** — Clustered bar chart comparing actual goals vs expected goals for the top 15 scorers
- *(More charts coming — assists, goals per 90, team contributions, xG scatter plot)*

---

## 🔮 What's Next

This is part of an ongoing football analytics project. Upcoming additions:

- Top 10 assisters breakdown
- Goals per 90 minutes by position
- Team goal contribution analysis  
- xG vs Goals scatter plot (the most viral football chart format)
- A predictive model for the **2026 FIFA World Cup** — which strikers will outperform their xG?

---

## 👤 About

Built by a football analyst and Power BI learner combining a passion for the game with data skills. Follow along as this project grows through the 2026 World Cup.

---

*Data source: FBref.com via Kaggle. All stats reflect the completed 2024/25 Premier League season.*
