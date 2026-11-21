# Evaluation summary

## Recorded results

The following values are transcribed from the supplied `locked_results.json` file.

| Experiment | Accuracy | Macro precision | Macro recall | Macro F1 |
|---|---:|---:|---:|---:|
| Fuzzy system — lexicon only | 47.07% | 61.59% | 45.85% | 41.13% |
| Fuzzy system — VADER-integrated lexicon | 51.95% | 50.91% | 50.66% | 50.47% |
| TF–IDF + Logistic Regression | 84.62% | 84.89% | 83.48% | 83.70% |

## How to interpret these values

These are recorded outputs from an earlier experiment. They are not presented as independently reproduced results. The figures show that the recorded TF–IDF + Logistic Regression baseline had higher accuracy and macro-F1 than the two recorded fuzzy configurations. The fuzzy system's research focus is its explicit linguistic rule structure and inspectable inference trace, not a claim that it achieved the highest predictive performance in this experiment.

## Reproducibility warning

The metadata in `locked_results.json` records:

- random state: `42`;
- test fraction: approximately `0.30`.

The supplied `evaluate_twitter.py` script currently defines `TEST_SIZE = 0.2`. These settings do not match. The experiment should be re-run with a single documented dataset version, split, preprocessing configuration and model configuration before the results are described as a controlled, reproducible comparison.

The evaluation script also contains configurable text and label column names and a label mapping. Those settings should be recorded with any future published results.

## Reporting guidance

When these figures are cited in a CV, portfolio, presentation or research application, describe them as results recorded in the project evaluation snapshot. Do not imply that the experiment has been independently replicated or that the reported models were evaluated under a fully verified identical protocol until the discrepancy above has been resolved.
