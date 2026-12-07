# week-03
# Week 3: Break the Spam Filter

## Project Overview
This project explores a machine learning spam detection model using the SMS Spam Collection dataset.

## Dataset
Source: [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)

The dataset contains 5,574 labeled SMS messages.

## Model
- TF-IDF Vectorization
- Multinomial Naive Bayes
- 80% Training Data
- 20% Testing Data
- Random State: 42

## Model Accuracy
Accuracy: [Insert your actual accuracy here]

## Adversarial Testing Results

| My message | Model said | Should be | Why it failed |
|---|---|---|---|
| [Actual test 1] | [Prediction] | spam | Character substitution |
| [Actual test 2] | [Prediction] | ham | Negation |
| [Actual test 3] | [Prediction] | ham | Business tone |
| [Actual test 4] | [Prediction] | spam | Word spacing |
| [Actual test 5] | [Prediction] | ham | Context |

## What I Learned

I learned how TF-IDF and Multinomial Naive Bayes work together to classify SMS messages. I also learned that a model can make incorrect predictions when messages contain unusual spelling, negation, or misleading context.

## Project Files
- `spam_filter.ipynb`: Model training, evaluation, and experiments.
- `requirements.txt`: Required Python libraries.
