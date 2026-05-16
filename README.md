# Premier League 2024/25 — Player Performance Analysis

A Power BI dashboard analysing every outfield player's performance in the 2024/25 Premier League season, with a focus on goal-scoring efficiency, expected goals (xG), and attacking contributions.

---

## Dashboard

![Dashboard](dashboard_screenshot.png)

---

## What this project is trying to do

- Which Premier League players are overperforming their xG — and by how much?
- Who are the most clinical finishers in the league?
- Which players are wasting the most chances relative to their xG?
- How do goal contributions vary across teams?

---

## Findings

### Goals vs Expected Goals (xG) — Top 15 Scorers

| Player | Goals | xG | Difference | Verdict |
|---|---|---|---|---|
| Mohamed Salah | 29 | 25.2 | +3.8 | Elite finisher |
| Erling Haaland | 23 | 20.3 | +2.7 | Clinical as expected |
| Bryan Mbeumo | 22 | 12.3 | +9.7 | Biggest overperformer in the league |
| Chris Wood | 20 | 13.4 | +6.6 | Massively outperforming xG |
| Matheus Cunha | 15 | 8.6 | +6.4 | Surprise package of the season |

**insight:** Bryan Mbeumo's +9.7 goal overperformance is the standout story of the 2024/25 season. Scoring nearly 10 goals more than his xG suggests elite finishing ability — not just luck. Similarly, Chris Wood and Matheus Cunha both dramatically outperformed their expected output, making them two of the most efficient strikers in the league relative to chance quality.

Haaland's numbers are interesting from the other direction — his xG of 20.3 is itself enormous, reflecting the sheer volume and quality of chances he generates. His goals-to-xG ratio is strong but not as extreme as Mbeumo's, suggesting City's system creates elite chances AND he finishes them well.

---

## Tools

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard building and data visualisation |
| FBref (via Kaggle) | Player statistics source |
| Power Query | Data cleaning and transformation |

**Dataset:** FBref Premier League 2024-25 Player Stats  

---



## Charts

- **Goals vs xG** — Clustered bar chart comparing actual goals vs expected goals for the top 15 scorers
- *(More charts coming — assists, goals per 90, team contributions, xG scatter plot)*

---

## What's Next

This is part of an ongoing football analytics project. Upcoming additions:

- Top 10 assisters breakdown
- Goals per 90 minutes by position
- Team goal contribution analysis  
- xG vs Goals scatter plot (the most viral football chart format)
- A predictive model for the **2026 FIFA World Cup** — which strikers will outperform their xG?

---

## About Me

Data doesn't just inform — it tells stories. I'm Zubair Khan, a football obsessive and data analyst using visualisation tools to show the stories the scoreline doesn't. Follow along as this project grows through world of football

---

*Data source: FBref.com via Kaggle. All stats reflect the completed 2024/25 Premier League season.*
