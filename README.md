# University Restaurant Meal No-Show Prediction

Students reserve meals ahead of time. This notebook ranks booked meals by no-show risk at the start of the meal day. The evaluation covers 52,333 reservations from 1,000 student IDs between 15 February and 20 June 2025, with an overall no-show rate of about 14.5%.

## Data and method

`reservations.csv` contains the target `picked_up`, meal details, and dormitory status. The notebook joins the academic and national calendars by meal date. The original source and reuse terms of the data are undocumented.

- Exclude `pickup_time` from the features because it is observed after the prediction.
- Build each student's history and the smoothed population prior from strictly earlier meal dates. The first date uses a neutral prior of 0.5. The notebook checks that changing same-day or future labels cannot change earlier features.
- Fit models on 15 February–1 May (31,315 reservations). Select the model and operating threshold on 2–26 May (10,547 reservations). Evaluate the selected model and threshold on 27 May–20 June (10,471 reservations).
- Compare models using ROC AUC and average precision (AP) for the no-show class. Use an illustrative validation budget of no more than 20% of reservations flagged.

## Results

| Validation model | ROC AUC | No-show AP |
|---|---:|---:|
| Baseline (everyone picks up) | 0.500 | 0.132 |
| Logistic regression, calendar and meal features | 0.561 | 0.160 |
| Logistic regression + student history | 0.654 | 0.247 |
| Gradient boosting + student history | 0.652 | **0.251** |

| Held-out model | ROC AUC | No-show AP |
|---|---:|---:|
| Baseline (everyone picks up) | 0.500 | 0.146 |
| Selected gradient boosting + student history | **0.633** | **0.266** |

The validation-selected threshold flags 20.4% of held-out reservations, catches 39.7% of held-out no-shows, and has 28.4% precision. The flagged share can shift as the next period changes.

![Precision–recall curve and confusion matrix for 27 May–20 June 2025](evaluation.png)

Holiday no-shows were more common in the exploratory data. The held-out window contains no holiday reservations. The evaluation assumes that outcomes from earlier meal dates are available by the start of the next meal day. Booking creation times and kitchen costs are unavailable, so performance at reservation time and operational savings remain unmeasured.

## Run locally

```bash
pip install -r requirements.txt
jupyter notebook no_show_prediction.ipynb
```
