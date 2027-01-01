# Analyzing Website Performance: The Grammys

In February 2022, the Recording Academy split its website in two: **grammy.com** and **recordingacademy.com**. This project uses web analytics data to answer one question: **did the split improve visitor engagement?**

**[View the full project](https://cvnyl.github.io/Analyzing-Website-Performance-Grammys/)**

## Key findings

| Metric | Combined site (before) | grammy.com (after) | recordingacademy.com (after) |
|---|---|---|---|
| Pages per session | 1.86 | 2.25 | 2.78 |
| Bounce rate | 41.58% | 40.16% | 33.67% |
| Average time on site | 102.85 sec | 82.99 sec | 128.50 sec |

- **Engagement was mixed.** Visitors viewed more pages per session on both sites, but average time on grammy.com fell by about 19%.
- **Traffic depends on one event.** Awards nights averaged about 1.39 million visitors, compared with about 32,000 on other days.
- **Audiences are similar.** Just over half of visitors to both sites are aged 18–34.
- **Most grammy.com visitors use mobile.** Mobile made up 68% of visitors from April to June 2023.

**Recommendation:** Keep the two sites separate, and find out why visitors spend less time on grammy.com.

## Tools

Python, pandas, Plotly, Jupyter Notebook

## Files

| File | Contents |
|---|---|
| `Analyzing-Website-Performance-Grammys.ipynb` | Notebook with the code, charts and business memo |
| `index.html` | Web version of the notebook |
| `grammy_live_web_analytics.csv` | Daily traffic for the combined site, then grammy.com after the split |
| `ra_live_web_analytics.csv` | Daily traffic for recordingacademy.com |
| `grammys_age_demographics.csv`, `tra_age_demographics.csv` | Visitor age groups for each site |
| `desktop_users.csv`, `mobile_users.csv` | Daily visitors by device |

## How to run it

1. Download this repository.
2. Create a folder named `datasets` next to the notebook and move the six CSV files into it.
3. Install [Anaconda](https://www.anaconda.com/download), which includes Jupyter and the libraries this project uses.
4. Start Jupyter with `jupyter notebook`, open the notebook and run all cells.

## About

This is a guided course project, completed with AI assistance for coding and writing. It was not commissioned by the Recording Academy.
