<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&pause=1000&color=6F42C1&center=true&vCenter=true&width=720&lines=IoT+Household+Power+Forecasting;Clean+%E2%86%92+Regress+%E2%86%92+LSTM;2M%2B+smart-meter+readings%2C+5+min+ahead" alt="IoT Household Power Forecasting" />

**Three graduate labs, one dataset: cleaning 2M+ minute-level smart-meter readings, then forecasting household power 5 minutes ahead with streaming regression and stacked LSTMs.**

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Course](https://img.shields.io/badge/USD-AAI--530_IoT-6f42c1?style=for-the-badge)

</div>

---

## 🧭 The three labs

| # | Lab | What it does | Headline result |
|:-:|---|---|---|
| 1 | [**Cleaning & EDA**](01-cleaning-and-eda/) | Parses, imputes and explores 2,075,259 minute-level readings (Dec 2006 to Nov 2010) | 25,979 bad rows → **0 missing** after interpolation |
| 2 | [**Streaming linear regression**](02-linear-regression/) | Edge-friendly weighted regression with an exponential forgetting factor | μ = 0.9 → **MSE 0.5988**, ~2.4x better than no forgetting |
| 3 | [**LSTM forecasting**](03-lstm/) | Stacked LSTMs on simulated streaming data, benchmarked against lab 2 | Optimized net → **val. MSE 0.1915** |

```mermaid
flowchart LR
    A[UCI household power<br/>2M+ rows] --> B[01 Clean & EDA]
    B --> C[household_power_clean.csv]
    C --> D[02 Streaming regression]
    C --> E[03 Stacked LSTM]
    D -. baseline .-> E
```

## 🚀 Run it

```bash
git clone https://github.com/oxayavongsa/aai-iot-household-power.git
cd aai-iot-household-power/02-linear-regression && unzip household_power_clean.zip
```

Each folder has its own README with full results, the pipeline diagram and run steps.

## 📜 History

This repo combines three earlier repos (`aai-iot-cleaning-and-eda`, `aai-iot-linear-regression`, `aai-iot-lstm`). Their full commit histories are kept here, and the old repos are archived and point to this one.

<div align="center"><sub>M.S. Applied Artificial Intelligence · University of San Diego · <a href="https://github.com/oxayavongsa">Ms. Thai</a></sub></div>
