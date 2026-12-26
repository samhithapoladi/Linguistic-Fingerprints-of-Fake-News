# Fake vs. Real: Linguistic Fingerprints of Indian News Headlines

Can you tell fake news from real news by *how* a headline is written, without checking *what* it claims?

We extracted lexical, emotional and stylistic features from Indian news headlines, measured how they differ between real and fake ones, and trained a logistic regression on them. It reached **89.3% test accuracy** (always guessing "real" would get about 66% on the cleaned data).

Built as a course project for CS215 at IIT Bombay.

## Data

We used the Indian Fake News Dataset (IFND), a public CSV on Kaggle containing headline-length claims from Indian outlets and fact-checkers.

| | Raw | Cleaned |
|---|---|---|
| Rows | 56,714 | 50,531 |
| Real | 37,800 (66.6%) | 33,308 (65.9%) |
| Fake | 18,914 (33.4%) | 17,223 (34.1%) |

### Cleaning

- Loaded the file as `latin1` (it is not valid UTF-8) and repaired three kinds of garbled characters.
- Collapsed stray whitespace and removed quotation marks wrapping whole headlines.
- Dropped every copy of the 773 rows involving headlines listed as both real and fake, then removed 3,342 repeat copies.
- Fixed a category typo and converted four date formats into year and month columns.

## Features

| Group | Features |
|---|---|
| Lexical | Word count, type-token ratio, hapax ratio, average word length, long-word share, digit count, question-word start |
| Emotional and rhetorical | VADER polarity, TextBlob subjectivity, punctuation count, clickbait words, negations, direct-address words, colon/dash use |
| Stylistic | Uppercase ratio, letter frequency, vowel ratio, all-caps words, title-case ratio, quote count |

## Method

1. **Welch's t-tests** on each feature. With over 50,000 rows, the p-values were tiny almost everywhere, so they could not rank the features.
2. **Cohen's d** to measure how large each difference is.
3. **Logistic regression** on all features, with an 80/20 train-test split.
4. **Permutation importance** to see which features the model relies on.
5. **Outlet robustness check** to see whether differences persist among headlines from the same publisher.

## Results

- **Fake headlines differ most in form.** Punctuation, title-case ratio and word count had the largest effects, all higher in fake headlines.
- **Lexical diversity was lower in fake headlines** (type-token and hapax ratios). These ratios tend to fall as text gets longer, and fake headlines here are longer.
- **Sentiment differed only slightly.** VADER polarity showed a small effect, so our expectation of strongly negative fake news got little support.
- **Punctuation mattered most to the model.** Shuffling it lowered accuracy by about 12 percentage points, far more than any other feature.
- **Outlet style is not obviously the whole story.** The differences we examined remained within a single outlet publishing both labels (ThePrint).

## Limitations

- **Source confounding:** most fake headlines come from a few fact-checking sites, so the model may partly learn how those sites write. A within-outlet check on one publisher does not rule this out.
- **Headlines only:** full article text was not analysed.
- **Style, not truth:** the model cannot verify claims, so a fake headline written like a real one can slip through.
- **Correlated features:** individual regression coefficients should be interpreted with caution.
- **Syntax:** we measured surface style, not grammatical structure such as parse trees or part-of-speech patterns.

## Tech stack

Python, pandas, NumPy, SciPy, scikit-learn, VADER, TextBlob, Matplotlib, Seaborn

## Team

| Member | Contribution |
|---|---|
| Advay | Data cleaning, Cohen's d testing, logistic regression |
| Pranav | Stylistic features, robustness analysis |
| Riddhima | Lexical features, permutation importance |
| Samhitha | Emotion features, result merging, p-value testing, pipeline, report |
