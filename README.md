<p align="center"><img src="images/header.png" alt="" width="100%"></p>

# Gym churn: who is worth a retention offer?

Predicts which gym members are likely to leave and answers a money question: **who should receive a retention offer, if it costs money and does not always work?**

![Savings by success rate of the offer](images/savings_by_success_rate.png)

## Result

The base scenario is an offer that costs 1, a lost member that costs 3 and an offer that works half of the time. These are the results on 800 test members:

| Strategy | Offers | Total cost | Savings |
|---|---|---|---|
| Do nothing | 0 | 636 | 0% |
| Offer to everyone | 800 | 1,118 | -76% |
| Simple rule (new member, 1-month contract) | 193 | 602.5 | 5% |
| **Model, offer at 70% risk or more** | **175** | **562** | **12%** |

- **The offer matters more than the model.** With the same model, savings go from 0% to 52% depending on how often the offer works.
- **If the offer works in only 30% of the cases, it is better not to send any.** The gym should test the offer before investing in it.
- **The first months are critical.** 83% of the members in their first month leave, against 6% in the fifth.

The model has an AUC of 0.98 on the test set, with almost the same result in training.

## How it works

1. **Baseline:** a simple rule that the gym could use without a model.
2. **Features:** 7 features, including the drop in class frequency, created from two original columns.
3. **Model:** logistic regression, simple to explain.
4. **Probability check:** predicted and real churn rates are close in all risk ranges.
5. **Cut-off:** chosen with cross-validation in the training data, then measured in the test data.
6. **Contact list:** members ordered by the expected return of the offer.

## Project structure

```text
├── data/
│   └── raw/                   place for the Kaggle file
├── notebooks/
│   ├── gym_churn.ipynb        full analysis
│   └── archive/               earlier notebook
├── images/                    charts created by the notebook
├── requirements.txt
└── LICENSE
```

## Run it

```bash
git clone https://github.com/yuhmoreira/Gym-Churn-Prediction-Cost-Sensitivity-Analysis.git
cd Gym-Churn-Prediction-Cost-Sensitivity-Analysis
pip install -r requirements.txt
```

Download `gym_churn_us.csv` from [Kaggle](https://www.kaggle.com/datasets/adrianvinueza/gym-customers-features-and-churn), save it in `data/raw` and open `notebooks/gym_churn.ipynb`.

## Limitations

- The data is public and about a fictional gym.
- The costs and the success rate are assumptions, and the offer is considered to work equally well for everyone.
- It is not clear on which date the class frequency of the current month was recorded. If it was after the member decided to leave, the real result would be worse.

---

Made by [Rogerson Moreira](https://github.com/yuhmoreira). MIT License for the code.
