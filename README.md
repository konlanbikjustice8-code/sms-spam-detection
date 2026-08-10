# SMS Spam Message Detection Using Logistic Regression

Machine Learning group project for Artificial Intelligence — a binary text
classification system that detects whether an SMS message is spam or
legitimate ("ham").

## Overview
This project treats spam detection as a binary classification problem.
SMS messages are converted into numerical features using TF-IDF
(Term Frequency–Inverse Document Frequency) vectorization, and a
Logistic Regression classifier is trained to distinguish spam from
legitimate messages.

## Dataset
- **Source:** [SMS Spam Detection dataset on Kaggle](https://www.kaggle.com/)
- Two fields: `label` (ham or spam) and `message` (the SMS text)
- Labels are encoded numerically: `0 = Not Spam (ham)`, `1 = Spam`
- Split 80:20 into training and testing sets

## Tools and Technologies
- **Python** — core implementation language
- **Pandas** — loading, cleaning, and manipulating the dataset
- **Scikit-learn** — TF-IDF vectorization, Logistic Regression, evaluation
- **Matplotlib** — visualizing the confusion matrix and class distribution
- **Jupyter Notebook** — development environment
- **GitHub** — version control and project documentation

## Methodology
1. Load and inspect the raw SMS dataset; drop irrelevant columns and missing records
2. Encode labels numerically (ham → 0, spam → 1)
3. Split data into training (80%) and testing (20%) sets
4. Fit TF-IDF on the training messages only (avoids data leakage), then transform both train and test sets
5. Train a Logistic Regression classifier on the TF-IDF training features
6. Evaluate on the held-out test set using accuracy, precision, recall, F1-score, and a confusion matrix
7. Use the trained model to classify new, unseen SMS messages

## Results
The model achieved a test accuracy of **96.77%**.

See the full project report for detailed metrics, the confusion matrix,
and discussion of limitations.

## Limitations
- Performance depends on the quality and representativeness of the Kaggle dataset
- SMS spam patterns evolve over time and may drift from training data
- Short messages, abbreviations, emojis, and multilingual content can be harder to classify
- The model does not independently verify links, phone numbers, or senders

## Ethical Considerations
A spam filter should minimize both false positives (blocking legitimate
messages) and false negatives (letting spam through). The dataset should
be handled responsibly and in line with its applicable terms of use.

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas scikit-learn matplotlib jupyter
   ```
2. Open and run the notebook in Jupyter or Google Colab
3. The notebook will output accuracy, precision, recall, F1-score, and a confusion matrix plot

## Group Member
| Name | Index Number | GitHub |
|---|---|---|
| Konlanbik Justice Yenpaab | UEB3520023 | [sms-spam-detection](https://github.com/konlanbjikustice8-code/sms-spam-detection) |

## References
1. Kaggle — SMS Spam Detection dataset
2. Pedregosa, F. et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.
