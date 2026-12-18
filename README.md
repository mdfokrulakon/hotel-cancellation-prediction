# Predicting Hotel Cancellations and Targeting Outreach
- `cancellation_model.ipynb`: time-based train/validation/test split, leakage control, logistic regression vs gradient boosting, calibration, permutation importance, capacity-based targeting
- `index.html`: decision simulator
- `hotels_clean.csv`: cleaned Hotel booking demand data (Antonio, Almeida and Nunes, 2019)

Limits: features are assumed known at booking but the data may hold later updates; save rate and cost are assumptions to be tested with an A/B test. Built with help from an AI assistant.
