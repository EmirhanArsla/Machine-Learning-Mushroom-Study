Türkçe: [README.md](README.md) | English

# Mushroom Dataset: Comparing Machine Learning Algorithms

A comparison of six algorithms that predict whether a mushroom is edible or poisonous, using the UCI mushroom dataset (agaricus-lepiota). The work was prepared in Google Colab: `Mashroom.ipynb`. The written report is in `mantar-siniflandirma-raporu.docx`.

## What was done

- Categorical columns were converted to numbers with `LabelEncoder`, and the data was checked for missing values.
- The data was split 80% for training and 20% for testing (`random_state=42`).
- Models compared: decision tree, random forest, KNN, logistic regression, Naive Bayes, SVM.
- For each model, 5-fold cross-validation, test accuracy, precision, recall and F1 score were computed.
- For the decision tree, the notebook shows the confusion matrix, the 10 most important features, a classification report and the first two levels of the tree.
- The error analysis looks separately at calling a poisonous mushroom edible, because that is the most dangerous mistake.
- A correlation matrix between the features was plotted.

## Running

Open the notebook in Colab. The dataset is downloaded automatically from the UCI address.

## Results

| Model | 5-fold CV | Test accuracy | F1 (macro) |
|---|---|---|---|
| Decision Tree | 1.0000 | 1.0000 | 1.0000 |
| Random Forest | 1.0000 | 1.0000 | 1.0000 |
| KNN (k=5) | 0.9980 | 0.9963 | 0.9963 |
| SVM | 0.9877 | 0.9926 | 0.9926 |
| Logistic Regression | 0.9498 | 0.9477 | 0.9476 |
| Naive Bayes | 0.9252 | 0.9218 | 0.9218 |

## Why the top models did well

- **Decision Tree:** depth was not limited, so the tree kept splitting until its leaves were pure. Gill color was the most important feature.
- **Random Forest:** combines 100 trees built on bootstrap samples, which lowers the risk of memorizing the training data and gives stabler results.
- **KNN:** the features take discrete values, which suits distance-based classification (also noted in the literature reviewed in the report).

SVM predicted 11 poisonous mushrooms as edible, the most dangerous kind of error, despite 99.26% accuracy.
