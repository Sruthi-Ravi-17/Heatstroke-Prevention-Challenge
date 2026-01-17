Heatstroke Prevention Challenge

This repository contains a machine learning solution developed for the Heatstroke Prevention Challenge, which aims to forecast personal thermal comfort sensations using physiological and environmental sensor data. The objective is to predict thermal sensations for future days and unseen individuals to support early heat stress and heatstroke prevention.

The training dataset, Train2021.csv, includes six days of timestamped observations collected from twenty-seven individuals, along with labeled thermal sensation values. The test dataset, Test Data.csv, contains two days of similar observations from nine previously unseen individuals and does not include thermal sensation labels.

A supervised machine learning model based on a Random Forest classifier is trained using data from Train2021.csv. Physiological features such as heart rate variability metrics and environmental features including temperature and humidity are used as inputs. Missing values are handled using mean imputation, and feature scaling is applied to ensure stable learning. Subject identifiers and timestamps are excluded from the feature set to encourage generalization across individuals.

After training, the model predicts thermal sensations for each timestamped observation in Test Data.csv. The predicted labels are saved in Thermal_Sensation_Predictions_2021.csv, which contains only the required columns: datetime, subject, and the predicted thermal sensation.

The complete, reproducible machine learning pipeline is implemented in the Google Colab notebook Heatstroke_Prediction.ipynb, which can be executed end-to-end to regenerate the final prediction file.
