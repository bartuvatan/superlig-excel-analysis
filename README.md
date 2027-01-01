# Super Lig Analysis 2020–2025 (Excel)

An end-to-end Excel project analysing five seasons of the Turkish Super Lig (2020-21 to 2024-25). I cleaned and combined the raw match data with Power Query, built a team-level table, answered five analytical questions with PivotTables, and summarised the results in an interactive dashboard.

![Dashboard](dashboard_1.png)
![Dashboard](dashboard_2.png)

## Questions
1. Is there a home advantage, and did it shrink in the Covid season played without fans?
2. How has the number of goals per match changed across seasons?
3. How big is the gap between the Big 4 (Galatasaray, Fenerbahce, Besiktas, Trabzonspor) and the rest of the league?
4. Which teams beat or fall short of the bookmakers' expectations?
5. Which teams are best at getting a result after trailing at half-time?

## Data
- **Source:** [football-data.co.uk](https://www.football-data.co.uk) – Turkish Super Lig, one CSV file per season
- **Size:** 1,864 matches (1,833 played + 31 forfeits), 5 seasons, 19–21 teams per season
- **Fields used:** date, teams, full-time and half-time score, shots, shots on target, cards, Bet365 win/draw/loss odds

## Process
1. **Combine:** Loaded the 5 CSV files from a folder with Power Query and created a `Season (Sezon)` column from the file name.
2. **Clean:** Set data types with the correct locale (dates in dd/mm/yyyy, decimal odds with a dot), and added a `Forfeit (Hukmen)` flag for the 31 matches awarded 3-0 without being played (e.g. after the 2023 earthquake).
3. **Reshape:** Split every match into a home row and an away row and appended them into a team-level table (3,728 rows) with result (W/D/L) and points (3/1/0).
4. **Validate:** Checked the final standings against the real league tables (e.g. 2023-24: Galatasaray 102, Fenerbahce 99; 2020-21: Besiktas and Galatasaray level on 84).
5. **Debug:** Found and fixed five data issues along the way:
   - Odds were read as 275 instead of 2.75 because of the Turkish locale → applied an English locale to those columns.
   - Odds were rounded (2.75 → 3) because they were typed as whole numbers → changed the type to decimal.
   - The away-team rows had an empty `Forfeit (Hukmen)` column, so pivots filtered them out and the win rate equalled the home win rate (45%) → fixed the column name mismatch before appending.
   - Every team's expected win probability was ~47%, which made no sense for both title contenders and relegated teams → the away query used the home team's odds (B365H) instead of B365A.
   - A 94% "points after trailing at half-time" rate was unrealistic → the away query had the half-time goals swapped; corrected the mapping.
6. **Analyse:** Used PivotTables, `% of Row Total`, averages per match (seasons have different numbers of matches), and `GETPIVOTDATA` for KPI cards and helper tables.

## Key Findings
1. **Home advantage:** In the 2020-21 season, played without fans, the home win rate fell 5.4 percentage points compared with the other four seasons (46.6% → 41.2%). About 70% of this loss turned into draws, and home teams still clearly beat away teams (41% vs 31%).
2. **Goals per match:** Goals per match ranged from 2.70 (2020-21) to 3.05 (2022-23) with no steady trend. The lowest-scoring season was again the one without fans.
3. **Big 4 gap:** The Big 4 earned on average 0.78 more points per match than the other teams. The gap was largest in 2023-24 (0.95) and smallest in 2021-22 (0.45), mainly because Galatasaray and Besiktas had poor seasons.
4. **Betting odds:** Compared with Bet365's implied probabilities, Galatasaray beat expectations the most (+6.7 points) and Ümraniyespor (−13.1) and Denizlispor (−12.5) fell furthest short. The pattern suggests bookmakers underrate favourites and overrate weaker teams (favourite–longshot bias).
5. **Comebacks:** When trailing at half-time, Fenerbahce (64%, 33 matches) and Galatasaray (58%, 19 matches) took points most often, more than twice the league average (27%).

## Data Limitations
- 31 forfeit matches have no match statistics; they are excluded from all analyses except points.
- 10 played matches have no Bet365 odds and are left out of the odds analysis.
- Bookmaker odds include a margin, so implied probabilities are slightly inflated (league average 40% expected vs 37.6% actual).
- Teams that spent only one season in the league (e.g. Eyupspor, Bodrumspor, Altay) have small samples, so their extreme values should be read with caution.
- The 2020-21 season had 21 teams and no fans, so the Covid effect cannot be fully separated from other factors.

## Dashboard
- 4 KPI cards: matches played, goals per match, home win rate, Big 4 points gap
- 5 charts, one for each question, each with a one-sentence finding
- Season slicer connected to the team-level PivotTables

## Tools
Excel: Power Query, PivotTables, GETPIVOTDATA, Slicers, Charts, INDEX/MATCH

## Files
- `SuperLig_Analiz.xlsx` – workbook with queries, pivots and dashboard
- `2020-2021.csv … 2024-2025.csv` – raw match data (one file per season)
- `dashboard_1.png, dashboard_2.png` – dashboard screenshots
