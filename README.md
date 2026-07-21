# Exploring Bias in the New York Times and Its Effects on Society

**A data-science study of media bias in *New York Times* coverage of the Palestine–Israel conflict — using sentiment analysis, polarity analysis, bias detection, and machine learning.**

*Authors: Joshua Lin & Ihsan Alaeddin · DSAN 5000, Georgetown University*

### 📄 [**Read the full report — live site**](https://jlinnnn.github.io/nyt-bias-analysis/)

---

## Overview

News outlets were created to collect and distribute information without expressing preference or bias, so that audiences can form their own opinions. That ideal breaks down when a source folds bias into the way facts are delivered.

The *New York Times* pledges "to give the news impartially, without fear or favor, regardless of party, sect, or interests involved." Yet the Times is frequently accused of shaping narratives — nowhere more visibly than in its coverage of the Palestine–Israel conflict, where critics argue it frames Israel favorably and Palestine negatively.

This project analyzes the factors behind that bias by studying *New York Times* article **headlines** (and some article bodies) through **sentiment analysis, polarity analysis, and automated bias detection**, then uses **machine-learning models** to classify coverage as pro-Israeli or pro-Palestinian and surface the linguistic features that drive each label.

### Research questions

- What differences arise in **sentiment** between stories discussing Palestine and stories discussing Israel?
- What differences arise in **polarity** between stories discussing Palestine and stories discussing Israel?
- What percentage of articles can be classified as pro-Palestinian or pro-Israeli by machine-learning models?
- What are the top features found in pro-Palestinian vs. pro-Israeli classified articles?
- What trends in bias appear in headlines that mention Israel vs. those that mention Palestine?

---

## Key findings

- **~86% of *New York Times* content on this issue leans pro-Israeli, while ~14% leans pro-Palestinian.**
- Headlines with **high sentiment scores consistently showed high bias scores** — a strong correlation between emotional language and partisan coverage.
- For **Israel**, headlines about **ceasefire topics** carried the most *negative* sentiment; the most *positive* sentiment appeared when discussing the country's **military responses and achievements**.
- For **Palestine**, the most *negative* sentiment appeared when discussing the **Palestinian government** or using graphic vocabulary; the most *positive* appeared around **truces and reconstruction**.
- In clustering, **pro-Israeli** headlines skewed toward **nouns with high bias and polarity**, while **pro-Palestinian** headlines skewed toward **verbs with low polarity** — evidence the Times conditions readers to associate specific nouns with positive or negative news about Israel.

---

## Data & methods

| | |
|---|---|
| **Primary data** | *New York Times* article headlines and snippets collected via the [New York Times API](https://developer.nytimes.com/), queried on three keywords: **Palestine**, **Israel**, and **Gaza**. |
| **Supporting data** | [NewsAPI](https://newsapi.org/), [Al Jazeera](https://www.aljazeera.com/), and [The Jerusalem Post](https://www.jpost.com/) for casualty and event context. |
| **Bias detection** | [`Dbias`](https://pypi.org/project/Dbias/) (Python) to score bias probability. |
| **Sentiment & polarity** | [`TextBlob`](https://textblob.readthedocs.io/) (Python). |
| **Supervised learning** | Naive Bayes, Random Forest, and Decision Tree classifiers (pro-Israeli vs. pro-Palestinian). |
| **Unsupervised learning** | K-Means clustering to surface top features per label. |
| **Visualization** | Line and bar charts for sentiment, polarity, bias probability, and label distribution. |

---

## Findings & visualizations

### Sentiment — Israel

![Top 5 highest sentiment scores when Israel is mentioned](5000_Vis/plot_1.png)

*Top 5 headlines by sentiment score when Israel is mentioned.* The top headline — *"Peace talks were nowhere in sight and, despite Yahya Sinwar's death, the violence seemed only to increase, as Israel struck northern Gaza and Hezbollah fired dozens of projectiles"* — illustrates the pattern: Israel "**struck**" (soft, ambiguous) while Hezbollah "**fired dozens of projectiles**" (detailed, alarming). The asymmetry steers reader emotion. A second headline foregrounds *"Pro-Palestinian protesters"* and compares them to campus groups "like the men's Ultimate Frisbee team," a framing that redirects attention away from the protesters' actual cause.

### Sentiment — Palestine

![Top 5 highest sentiment scores when Palestine is mentioned](5000_Vis/plot_2.png)

*Top 5 headlines by sentiment score when Palestine is mentioned.* Here the bias is harder to detect because the sentiment is positive rather than negative. Notably, several of the highest-sentiment Palestine headlines (e.g., *"Gillette in Palestine Hospital"*, *"Palestine Jews Fearful"*) date to **1944–1946**, before the establishment of Israel — a period when the Times was more sympathetic toward Palestinians. Once you control for era, positive framing of Palestine is rare.

### Polarity — Israel

![Top 10 lowest polarity scores when Israel is mentioned](5000_Vis/plot_3.png)

*Lowest (most negative) polarity when Israel is mentioned.* Negative tone toward anything Israel-adjacent clusters almost entirely around **ceasefires and peace** — framing peace as a failed or naive solution. Example: *"The Lebanese Army is tasked with ensuring that Hezbollah abides by the cease-fire. It has failed at that task before."*

![Top 10 highest polarity scores when Israel is mentioned](5000_Vis/plot_4.png)

*Highest (most positive) polarity when Israel is mentioned.* Positive tone clusters around **how Israel deals with its enemies**, often undermining the threat while praising Israeli defenses — e.g., *"Iran fired two of the largest barrages of ballistic missiles ever at Israel this year. Even the world's best defenses don't always stop them."*

### Polarity — Palestine

![Top 10 lowest polarity scores when Palestine is mentioned](5000_Vis/plot_5.png)

*Lowest (most negative) polarity when Palestine is mentioned* — the criticism is directed at the **Palestinian government**, e.g., *"What does it say about a cause that won't weed out its worst members or stamp out its worst ideas?"*

![Top 10 highest polarity scores when Palestine is mentioned](5000_Vis/plot_6.png)

*Highest (most positive) polarity when Palestine is mentioned* — dominated by **peace, ceasefires, and rebuilding**, e.g., *"The long-hoped-for truce in Palestine … is now set to go into effect at 2 A.M. tomorrow."*

> **The asymmetry:** when the tone turns negative, coverage attacks *the ceasefire* on the Israel side but attacks *the government* on the Palestine side. When the tone turns positive, it praises *Israel's war progress* but, for Palestine, only *peace and ceasefires* — an inconsistent standard applied to the two sides.

### Classification — pro-Israeli vs. pro-Palestinian

![Count of pro-Israeli vs. pro-Palestinian labels](5000_Vis/plot_7.png)

*Roughly **86%** of *New York Times* content on this issue was classified as pro-Israeli; **14%** as pro-Palestinian.*

### Cluster features — sentiment

![Top 10 cluster features and their sentiment](5000_Vis/plot_10.png)
![Top 10 cluster features and their sentiment (continued)](5000_Vis/plot_10_2.png)

Pro-Palestinian headlines are dominated by **verbs with almost no polarity**; pro-Israeli headlines carry **more sentimental value and lean on nouns**.

### Cluster features — bias

![Top 10 cluster features and their bias](5000_Vis/plot_11.png)
![Top 10 cluster features and their bias (continued)](5000_Vis/plot_11_2.png)

Words associated with pro-Israeli headlines carry **consistently high bias (> 0.7)**, whereas bias in the pro-Palestinian cluster varies far more.

---

## Societal implications & call to action

This study highlights how bias in news media plays on readers' emotions through triggering language to keep audiences engaged. The recommendation is direct: **news should be delivered consistently and impartially**, so audiences can form their own opinions without being influenced by the source itself.

## Conclusion

Across sentiment, polarity, and bias scores, *New York Times* headlines mentioning **Israel** scored higher than those mentioning **Palestine**. Negative-tone Israel coverage centered on ceasefires; negative-tone Palestine coverage criticized the government. Positive-tone coverage praised Israel's war outcomes but, for Palestine, only peace. Machine-learning classification put **~86% of headlines on the pro-Israeli side**, and unsupervised learning showed the Times conditions readers to associate specific **nouns** with positive or negative news about Israel. The analysis demonstrates that, to some degree, the Times manipulates readers through framing — underscoring why impartial reporting matters for anyone trying to understand current events.

---

## Repository structure

The full analysis was built as a Quarto website. The report above is the headline deliverable; the technical work is available as supporting notebooks.

| Path | Contents |
|---|---|
| [`index.qmd`](index.qmd) | Full written report — Quarto source for the [live site](https://jlinnnn.github.io/nyt-bias-analysis/). |
| [`docs/`](docs/) | Rendered HTML site served via GitHub Pages. |
| [`technical-details/data-collection/`](technical-details/data-collection/) | Pulling articles from the New York Times API. |
| [`technical-details/data-cleaning/`](technical-details/data-cleaning/) | Cleaning and preparing the headline corpus. |
| [`technical-details/eda/`](technical-details/eda/) | Exploratory data analysis. |
| [`technical-details/unsupervised-learning/`](technical-details/unsupervised-learning/) | K-Means clustering and feature analysis. |
| [`technical-details/supervised-learning/`](technical-details/supervised-learning/) | Naive Bayes, Random Forest, and Decision Tree classifiers. |
| [`5000_Vis/`](5000_Vis/) | Generated figures used throughout the report. |

## Tech stack

`Python` · `Dbias` · `TextBlob` · `scikit-learn` · `pandas` · `matplotlib` · `Quarto` · New York Times API

## Authors

- **Joshua Lin** — jl3205@georgetown.edu
- **Ihsan Alaeddin** — ia457@georgetown.edu

*Georgetown University · DSAN 5000: Data Science and Analytics*
