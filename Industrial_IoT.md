# Industrial IoT Network Reliability Modeling

ITAI 3377 academic lab | Sha’Rise Griggs

## Objective and contribution

I profiled industrial network data, cleaned missing and invalid values, encoded traffic types, and compared regression workflows for age of information (AoI). I evaluated a Random Forest and a Keras network and visualized feature importance and prediction error.

## Data and saved results

The course CSV contained 10,000 rows and nine columns. Cleaning retained 8,603 rows. The notebook uses an 80/20 split with seed 42. The 100-tree Random Forest reported **R² 0.5916** and **RMSE 948.2999** for AoI. A dual-output Keras model reported **AoI R² 0.0180**.

The Random Forest used packet-loss probability as an input. The Keras model predicted it alongside AoI, so the scores do not isolate differences between model architectures. The course CSV provenance and permission to redistribute are unverified. These results describe the saved academic run.

## Setup

The academic workflow used Colab with Python, pandas, NumPy, scikit-learn, TensorFlow, Matplotlib and Seaborn. Supply an authorized copy of `iiot_network_data.csv` in the working directory. Anyone reproducing the experiment needs an authorized copy of the course CSV. Keep input features, targets, and splits consistent when comparing models.

[Existing L07 case study](https://github.com/stauriea21/Sharise-Griggs-ML-Course/tree/main/Labs/L07)
