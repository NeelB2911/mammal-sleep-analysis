# What Makes Mammals Sleep Less? 🐘💤

An exploratory data analysis of sleep patterns in 62 mammal species: how body size, brain size and danger from predators relate to how many hours a day an animal sleeps.

*Milestone project for Phase 1 of my AI/ML learning path (data cleaning, feature engineering, correlation analysis and visualisation with pandas, matplotlib and seaborn).*

## The question

Which features of a mammal are most strongly linked to how long it sleeps, and which ones would I use to **predict** daily sleep time?

## Dataset

- **Source:** Mammal sleep dataset (`dataset_2191_sleep.csv`, OpenML dataset 2191 / Kaggle), originally from Allison & Cicchetti (1976)
- **Size:** 62 species × 8 columns
- **Columns:** `body_weight` (kg), `brain_weight` (g), `max_life_span`, `gestation_time`, `predation_index`, `sleep_exposure_index`, `danger_index` (1 = safe … 5 = high danger), `total_sleep` (hours/day)

## What I did

1. **Cleaning:** missing values were hidden as `?` symbols, so pandas didn't count them as missing. I replaced them with `NaN` and converted the columns to numbers. This revealed 4 missing values each in `max_life_span`, `gestation_time` and `total_sleep`; the 4 species with no sleep value are left out of the sleep analysis.
2. **Outliers:** body weight ranges from 0.005 kg to 6,654 kg (the African elephant), while the median is only 3.3 kg. I used log scales to handle this huge range.
3. **Feature engineering:** I created two new features from real columns:
   - `brain_body_ratio` = brain weight ÷ body weight (converted to the same units): how "brainy" an animal is for its size
   - `log_body_weight` = log of body weight: shrinks the giant range so big and small animals can be compared fairly
4. **Analysis:** compared correlations and group averages, and made 4 charts.

## Key findings

1. **Typical sleep:** half of all species sleep between about 8 and 13 hours a day; the median is 10.5 hours.
2. **Danger matters most:** species in the safest environments (danger index 1) sleep **13.1 hours** on average, while species in the most dangerous ones (danger index 5) sleep only **4.1 hours**, about 69% less.
3. **Heavier animals sleep less:** log body weight has a moderate negative correlation with sleep (**r = −0.53**).
4. **Brain and body size grow together:** bigger animals have bigger brains. This is a structural link and doesn't on its own tell us anything about sleep.
5. **Relative brain size barely matters:** `brain_body_ratio` has only a weak correlation with sleep (**r = 0.26**).

> These are correlations, not proof of cause and effect: danger and short sleep go together, but this data alone can't show that one causes the other.

## Conclusion

To predict `total_sleep`, I would use **`danger_index`** and **`log_body_weight`**. Danger shows whether an animal can afford to sleep without getting eaten (a 9-hour gap between the safest and most dangerous groups), and body weight adds a clear size effect (r = −0.53). I'd leave out brain weight, because it mostly repeats the same information as body weight.

## Charts

The notebook includes:
- Histogram of total sleep hours
- Brain weight vs. body weight (log-log scatter)
- Average sleep by danger index (bar chart)
- Total sleep vs. log body weight (scatter with trend line)

## How to run

1. Open `mammal_sleep_analysis.ipynb` in [Google Colab](https://colab.research.google.com/) or Jupyter.
2. Put `dataset_2191_sleep.csv` in the same folder (in Colab, upload it when prompted).
3. Run all cells.

**Requirements:** Python 3, pandas, numpy, matplotlib, seaborn

## What I learned

- Missing data isn't always `NaN`: check for placeholder symbols like `?`.
- Every claim in an analysis needs a number behind it.
- Good features come from real data. Random or made-up columns add no information.
- Correlation is not causation.

## Next steps

Build a regression model with scikit-learn to predict `total_sleep` from these features, and test it on data the model hasn't seen.
