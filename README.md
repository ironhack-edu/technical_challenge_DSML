![logo_ironhack_blue 7](https://user-images.githubusercontent.com/23629340/40541063-a07a0a8a-601a-11e8-91b5-2f13e4e6b441.png)

# Business Case Challenge: Iron Match

<br>

![ds-ml/dsml-business-case-challenge-iron-match](https://education-team-2020.s3.eu-west-1.amazonaws.com/ds-ml/dsml-business-case-challenge-iron-match.png)

<br>

## Introduction

In front of you is an exciting data challenge with Iron Match, the ultimate dating app designed to create strong and lasting connections. Today, you'll be diving into real data from Iron Match, applying your data scientist skills to solve a business problem. This is a fantastic opportunity to showcase your ability to implement a complete machine learning system from start to finish.

## Challenge Overview

We encourage you to use the latest version of Python and its associated libraries for this challenge. However, any recent version is accepted, so use what you are most comfortable with. The sections provided in this notebook are here to guide you through the expected steps, but don't feel constrained by them. Feel free to add new sections or skip those you deem unnecessary.

## Timeframe

We expect you to complete this assignment in about 3 hours. This is not a strict deadline; the goal is not to develop the best machine learning model ever but to see how you approach and implement the steps of a machine learning system.

## Getting Started

- Fork this repo
- Clone this repo
- Follow the instructions given in the `business-case-challenge-iron-match.ipynb` notebook.
- Don't forget - the dataset is provided in the "data" folder in this repo.
 
## Deliverables

- `business-case-challenge-iron-match.ipynb` with solutions. 

## Submission

Upon completion, add your deliverables to git. Then commit git and push your branch to the remote. Finally, create a Pull Request and paste the link to it to the Submission field in Student Portal.

<br>

Good luck, and have fun! We can't wait to see your innovative solutions and how you bring data to life with Iron Match.

## SEE CONCLUSION AT END OF JUPYTER NOTEBOOK
## Your Conclusion

### Overview

In this project, we developed a machine learning system to predict whether a user will like Paula based on demographic, behavioral, and platform-derived features. The approach combined structured exploratory analysis, targeted feature engineering, and comparison of both linear and non-linear models.

---

### Key Decisions

* **Feature Engineering**:
  Raw date variables were transformed into meaningful signals such as age, tenure, and registration season. We also introduced relative features (e.g., age difference from Paula) to better capture preference dynamics.

* **Handling Categorical Data**:
  The `job` variable presented high cardinality. Instead of one-hot encoding, we applied **target encoding**, balancing dimensionality reduction with predictive signal retention while carefully avoiding data leakage by computing encodings only on the training set.

* **Data Leakage Prevention**:
  The dataset was split before feature engineering and encoding. All transformations were applied consistently and independently to train and test sets.

* **Model Selection**:
  We implemented both a **Logistic Regression** (linear baseline) and a **Random Forest** (non-linear ensemble) to compare interpretability versus predictive power.

---

### Assumptions

* Profile popularity is a valid proxy for user desirability and does not directly encode the target variable.
* Age and tenure influence user behavior in a relatively stable way across users.
* Target encoding, while potentially prone to overfitting, is acceptable given dataset size and was mitigated through proper training-only computation.

---

### Model Performance

* The **Random Forest model** achieved the best performance, likely due to its ability to capture non-linear relationships and feature interactions.
* The **Logistic Regression model** provided slightly lower performance but offered strong interpretability through feature coefficients.

Overall, performance metrics (accuracy, precision, recall, and ROC-AUC) indicate that the model is **reasonably effective**, though not perfect—suggesting that user preference is influenced by additional latent factors not captured in the dataset.

---

### Key Insights

* **Profile popularity** emerged as the most influential feature, indicating that generally well-liked users are more likely to like others.
* **Relative age (years from Paula)** and **job-related patterns** also contributed meaningfully.
* Seasonal registration effects were present but less impactful.

---

### Limitations & Future Work

* The dataset is relatively small, limiting generalization.
* Target encoding could be improved using techniques like **K-fold encoding** or smoothing.
* Additional features (e.g., inferred gender, interests, behavioral activity) could significantly improve performance.
* More advanced models (e.g., gradient boosting) could further enhance predictive accuracy.

---

### Final Remark

This solution balances **predictive performance, interpretability, and practical implementation**, demonstrating a production-aware machine learning pipeline while acknowledging areas for improvement.


