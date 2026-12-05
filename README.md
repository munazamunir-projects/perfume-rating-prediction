# Perfume Rating Prediction & Scent Recommendation System

**The University of Lahore | Artificial Intelligence | Group Project (Category A: Machine Learning)**
Instructors: Asif Ahsan, M. Ahsan Shakeel
Group No: **2**

Can we predict whether a perfume will be rated **High (4.0 or more)** from its scent notes, main accords, gender, country and launch year? And can we recommend perfumes that smell similar to one a user already loves? This project answers both questions with classical machine learning and ends with an interactive demo.

---

## Team

| Member | ID | Part |
|---|---|---|
| Aima Asim | 70144708 | Part 1: data loading, cleaning, EDA |
| Fakhra Hassan | 70145629 | Part 2: features, split, baseline, tuning, model training |
| Munaza Munir | 70146760 | Part 3: testing, feature importance, error analysis |
| Yasha Ashfaq | 70147900 | Part 4: recommender, demo, limitations |

---

## What the project does

1. **Rating prediction (classification).** Logistic Regression and Random Forest predict `High` (rating ≥ 4.0) vs `Not High`, and are compared with a baseline that always guesses the majority class.
2. **Scent recommendation.** Cosine similarity over notes and accords finds similar perfumes, either from a perfume name or from a list of liked notes.
3. **Demo ("Perfume Studio").** An interactive window with three tabs: predict a rating, find similar perfumes, and see what drives ratings.

---

## Dataset

- **Fragrantica Fragrance Dataset** (Kaggle), author `olgagmiufana1`, file `fra_cleaned.csv`.
- Link: https://www.kaggle.com/datasets/olgagmiufana1/fragrantica-com-fragrance-dataset?select=fra_cleaned.csv
- 24,063 perfumes, 18 columns, every perfume has at least 26 user ratings.
- The file uses `;` as separator and `latin1` encoding, and the rating uses a decimal comma (for example `4,26`).
- The dataset is included in this repository as `fra_cleaned.csv` (in the main folder).

**Target:** `high_rating` = 1 if rating ≥ 4.0, else 0 (Not High 12,794 = 53.2%, High 11,269 = 46.8%).

---

## Method in short

- **Cleaning:** rating converted to a number, 2,037 missing years filled with the median, missing accords filled with empty text.
- **Features (346 columns):** 271 note columns and 59 accord columns (0/1, notes used by at least 100 perfumes and accords used by at least 30), 3 gender columns, 11 country columns (top 10 countries plus Other), launch year, and number of notes.
- **Split:** 80% train (19,250) and 20% test (4,813), stratified, `random_state=42`.
- **Models:** Logistic Regression (with scaling) and Random Forest (300 trees). `min_samples_leaf` chosen from 3, 10, 30 with 5-fold cross-validation (best: 3).
- **Metrics:** accuracy, precision, recall, F1, confusion matrix, 5-fold cross-validation.

---

## Results

| Model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline (majority class) | 0.532 | 0.000 | 0.000 | 0.000 |
| Logistic Regression | 0.630 | 0.618 | 0.548 | 0.581 |
| **Random Forest** | **0.649** | **0.643** | **0.567** | **0.602** |

- 5-fold cross-validation F1: Logistic Regression 0.580 (±0.008), Random Forest 0.600 (±0.007).
- Random Forest is about 12 points above the baseline accuracy.
- **Recommender test** (300 random perfumes, 5 recommendations each): the recommended perfumes share the strongest accord 34.1% of the time (random picks: 6.7%) and the same gender 65.7% of the time (random picks: 37.3%).

---

## Repository structure

```
perfume-rating-prediction/
├── README.md
├── fra_cleaned.csv                              <- dataset
├── AI_PROJECT_MunazaAimaFakhraYasha.ipynb       <- full project notebook, run this one
├── Group2_PerfumeRating_Report.pdf              <- final report
├── Group2_PerfumeRating_Slides.pptx             <- viva slides
├── AimaAI_project/                              <- Part 1 (Aima Asim)
├── FakhraAI_project/                            <- Part 2 (Fakhra Hassan)
├── MunazaAI_project/                            <- Part 3 (Munaza Munir)
└── YashaAI_project/                             <- Part 4 (Yasha Ashfaq)
```

Each member's folder contains that member's own part of the project (notebook section, report section and slides). The four parts are sections of the full notebook. They use variables created in earlier parts, so they do not run on their own. **To run the project from start to finish, use `AI_PROJECT_MunazaAimaFakhraYasha.ipynb`.**

---

## How to run

### Option 1: Google Colab (recommended)

1. Download `AI_PROJECT_MunazaAimaFakhraYasha.ipynb` and `fra_cleaned.csv` from this repository (or open the notebook in Colab with `File → Open notebook → GitHub`).
2. Open the notebook in Google Colab and run all cells in order (`Runtime → Run all`).
3. When the upload window appears (Part 1), choose `fra_cleaned.csv`.
4. The last code cell shows the **Perfume Studio** demo.

### Option 2: Locally (Jupyter)

1. Install the libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets jupyter
   ```
2. The notebook uses the Colab upload function. In the setup cell, remove the line `from google.colab import files`, and replace the upload cell with:
   ```python
   df = pd.read_csv("fra_cleaned.csv", sep=";", encoding="latin1")
   ```
3. Start Jupyter, open the full notebook and run all cells.

**Libraries:** Python 3, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, ipywidgets.

---

## Limitations and responsible AI (short)

- A rating shows taste, not quality, so very high accuracy is not expected.
- Ratings come from online Fragrantica users only, and perfumes with few votes are noisy.
- No price, brand reputation, marketing or review text is used.
- The 4.0 threshold is our own choice; a different threshold would change the results.
- Accuracy differs by gender group (women 0.676, men 0.626, unisex 0.627).
- The recommender uses only notes and accords, so it can suggest different versions of the same perfume.
- Privacy: the dataset contains public perfume information and average ratings only, not personal data about single users.
- Misuse: a rating predictor could unfairly judge small or new brands, or be used to copy popular scents.

The full discussion is in the report (`Group2_PerfumeRating_Report.pdf`).

---

## AI assistance disclosure

EDIT THIS SECTION BEFORE SUBMITTING and keep only the sentences that are true for your group:

- The report was written entirely by the group members, without any AI writing or rewriting tool.
- AI tools were not used for the code.
- (If used) An AI assistant was used for <what exactly> in <which part>. All members understand and can explain the code.

---

## References

- Fragrantica Fragrance Dataset (Kaggle), `olgagmiufana1`: https://www.kaggle.com/datasets/olgagmiufana1/fragrantica-com-fragrance-dataset?select=fra_cleaned.csv
- scikit-learn: Pedregosa et al., "Scikit-learn: Machine Learning in Python", JMLR 12, 2011.
- pandas, NumPy, Matplotlib, Seaborn, ipywidgets, Google Colab (documentation).
