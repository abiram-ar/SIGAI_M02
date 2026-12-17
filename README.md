# SIGAI Task 2: Diabetes 130-US Hospitals

Linear Regression predicts `time_in_hospital`; Logistic Regression predicts early readmission.

- **Assumption:** the data has no "within 1 week" label, so `readmitted == "<30"` is used as early readmission (30-day window).
- **Results:** Linear test R² 0.269, RMSE 2.52 days. Logistic (threshold 0.10) test recall 0.617, precision 0.155, ROC-AUC 0.636. Neither model overfits, and both are weak (underfitting).
- **Run:** put `diabetic_data.csv` in the same folder, `pip install -r requirements.txt`, then run the notebook top to bottom (seed 42).
- Dataset not included.