# 🎮 Video Game Market Analysis

## Global Sales, Platform Trends & Statistical Analysis

### 📌 Project Overview

Ice is an online retailer that sells video games worldwide.

Using historical video game data available through 2016, this project analyzes the factors associated with commercial success and develops insights that could support advertising and product strategy for 2017.

The analysis examines platform lifecycles, global and regional sales, game genres, critic and user reviews, ESRB ratings, and statistical differences in user ratings.

---

## 🎯 Business Objective

The main objective is to identify patterns that can help determine whether a video game is likely to succeed commercially.

The analysis focuses on:

- Identifying relevant platforms for the upcoming market period
- Understanding platform lifecycle and sales trends
- Evaluating the relationship between reviews and game sales
- Identifying commercially important genres
- Comparing consumer preferences across regions
- Evaluating ESRB rating patterns
- Testing statistical hypotheses about user ratings

---

## 🗂️ Dataset

The dataset contains historical information about video games, including:

- Game title
- Platform
- Release year
- Genre
- North American sales
- European sales
- Japanese sales
- Sales in other regions
- Critic scores
- User scores
- ESRB ratings

Regional sales are measured in millions of units.

A `total_sales` variable was created by combining sales across all regions.

---

## 🛠️ Technologies & Methods

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Correlation Analysis
- Regional Market Segmentation
- Statistical Hypothesis Testing
- Welch's t-test

---

## 📈 Market & Platform Analysis

Historical data shows substantial changes in the video game industry over time.

Game releases expanded strongly during the 2000s and peaked around 2008–2009.

Platform analysis also reveals a clear lifecycle: platforms enter the market, grow, reach peak sales, and eventually decline as newer generations replace them.

For forward-looking analysis, data from **2013–2016** was selected as the most relevant period for evaluating the 2017 market.

### Leading Platforms, 2013–2016

| Platform | Global Sales |
|---|---:|
| PS4 | 314.14M |
| PS3 | 181.43M |
| Xbox One | 159.32M |
| 3DS | 143.25M |
| Xbox 360 | 136.80M |

PS4 emerged as the strongest platform during the selected period.

---

## ⭐ Reviews and Game Sales

PS4 was selected to investigate the relationship between reviews and commercial performance.

### Correlations

**Critic Score vs. Global Sales**

Correlation ≈ **0.41**

This indicates a moderate positive relationship between professional critic scores and sales.

**User Score vs. Global Sales**

Correlation ≈ **−0.03**

User ratings showed almost no linear relationship with global sales in the analyzed PS4 data.

These results suggest that professional critic scores may provide a more useful commercial signal than user ratings for this platform, although correlation does not imply causation.

---

## 🎯 Genre Analysis

The strongest genres by global sales during 2013–2016 were:

| Genre | Global Sales |
|---|---:|
| Action | 321.87M |
| Shooter | 232.98M |
| Sports | 150.65M |
| Role-Playing | 145.89M |

Action and Shooter games dominated global sales during the selected period.

---

## 🌎 Regional Market Profiles

The analysis identified important differences between North America, Europe, and Japan.

### North America

Major platforms included:

- PS4
- Xbox One
- Xbox 360
- PS3
- 3DS

Action and Shooter were among the strongest genres.

### Europe

PS4 showed particularly strong performance.

European genre preferences were broadly similar to North America, with Action and Shooter leading sales.

### Japan

Japan showed a substantially different market structure.

The **Nintendo 3DS** was the leading platform, while **Role-Playing** was the strongest genre.

This highlights the importance of adapting marketing strategies to regional consumer preferences.

---

## 🔞 ESRB Rating Analysis

ESRB sales patterns also differed across markets.

**North America and Europe**

Games rated **M (Mature)** generated the highest sales among rated titles.

**Japan**

Games rated **T (Teen)** generated the highest sales among rated titles.

These results reinforce the differences in game consumption patterns across regions.

---

## 🧪 Statistical Hypothesis Testing

A significance level of:

**α = 0.05**

was used for both tests.

Because the sample variances differed, Welch's independent-samples t-test was applied.

### Hypothesis 1 — Xbox One vs. PC

**H₀:** Average user ratings for Xbox One and PC are equal.

**H₁:** Average user ratings for Xbox One and PC are different.

**p-value ≈ 0.148**

Since:

p > 0.05

we **fail to reject the null hypothesis**.

There is insufficient statistical evidence to conclude that the average user ratings of Xbox One and PC games differ.

---

### Hypothesis 2 — Action vs. Sports

**H₀:** Average user ratings for Action and Sports games are equal.

**H₁:** Average user ratings for Action and Sports games are different.

**p-value ≈ 1.45 × 10⁻²⁰**

Since:

p < 0.05

we **reject the null hypothesis**.

The analysis provides strong evidence that average user ratings differ between Action and Sports games.

---

## 💡 Key Findings

- Recent data is more useful than the complete historical dataset for planning the 2017 market.
- PS4 was the leading platform during 2013–2016.
- Platform lifecycles demonstrate how rapidly the video game market changes.
- Critic scores had a moderate positive relationship with PS4 sales.
- User ratings showed almost no linear relationship with PS4 sales.
- Action and Shooter generated the highest global sales.
- North America and Europe displayed relatively similar consumer preferences.
- Japan showed a distinct preference for 3DS and Role-Playing games.
- Regional ESRB sales patterns also differed.
- Xbox One and PC user-rating averages were not significantly different.
- Action and Sports user ratings were significantly different.

---

## 📊 Business Conclusion

The analysis suggests that advertising decisions should not rely on a single indicator of potential game success.

A stronger strategy combines:

**recent platform momentum + genre demand + regional preferences + critic reception**

For a campaign targeting the 2017 market, recent-generation platforms such as PS4 and Xbox One deserve particular attention, while regional differences should influence platform and genre targeting.

Japan, in particular, should be treated differently from North American and European markets because of its distinct platform and genre preferences.

---

## 📁 Repository Contents

- `video_game_market_analysis.ipynb` — Professional English portfolio analysis
- `video_game_market_analysis_original_portuguese.ipynb` — Original Portuguese TripleTen project
- `README.md` — Project overview and key findings
- `.gitignore` — Python Git configuration
- `LICENSE` — MIT License

---

## 👤 Author

**Jean R. Occenac**

Data Science & Machine Learning Portfolio Project
