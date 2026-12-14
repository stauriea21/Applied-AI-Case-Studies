# COMPAS Fairness Audit | Responsible AI coursework

**Objective.** Compare how preprocessing and postprocessing methods affect group fairness metrics and accuracy in a guided ITAI 4372 experiment.

**My work.** I ran and documented the AIF360 exercises for the COMPAS dataset, compared metrics across the Black and White groups configured in the lab, and interpreted the trade-offs. The workflow uses Python, pandas, NumPy, IBM AIF360, BlackBoxAuditing, and scikit-learn logistic regression.

| Experiment | Verified saved output |
| --- | --- |
| Dataset baseline | Disparate impact **0.8404** and statistical parity difference **−0.0971** |
| Reweighing | Weighted disparate impact **1.0000** and weighted statistical parity difference **0.0000** |
| Disparate Impact Remover | The saved check on label rates remained **0.8404** and **−0.0971** |
| Reject Option Classification | Equal opportunity difference **−0.0999 → 0.0000**. Average odds difference **−0.1422 → 0.0000**. Accuracy **67.80% → 55.27%**. |


## Reproduction notes

The original workflow used Colab, AIF360, BlackBoxAuditing and scikit-learn. The experiment loaded the COMPAS data through AIF360. This case study publishes aggregate metrics only.

## Limitations

Weighted dataset parity and prediction-level fairness are different checks. The unchanged label-rate check for feature repair does not measure whether repaired features improved downstream predictions. The zero gaps in the saved postprocessing check depend on the data, groups, model and thresholds used. This classroom exercise provides no evidence of deployment suitability.
