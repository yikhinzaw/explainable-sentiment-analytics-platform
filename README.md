# Interpretable Fuzzy Logic-Based Sentiment Analysis

**Research portfolio overview**

This repository presents a high-level overview of the MSc Artificial Intelligence project:

> **Interpretable Fuzzy Logic-Based Sentiment Analysis with Human-Readable Reasoning for Social Media Text**

The project investigates how a rule-based Mamdani Fuzzy Inference System (FIS) can classify social-media text while exposing a human-readable trace of the reasoning behind each prediction.

This is a **research overview repository**, not the full software release. It intentionally does not contain the complete Python implementation, the original Google Colab notebook, the dissertation report, the full fuzzy rule base, or SHAP case-study images.

## Research focus

Many sentiment-analysis systems provide a predicted class or score without making the path to that result straightforward to inspect. This project explores an interpretable-by-design alternative: represent sentiment-related properties as linguistic variables and connect them through readable IF–THEN fuzzy rules.

The system is designed to make intermediate reasoning inspectable, including the extracted input features, fuzzy membership degrees, activated rules and final sentiment score.

## High-level system design

The implementation uses three text-derived inputs:

- **Polarity** — sentiment orientation, represented on a scale from -1 to +1.
- **Intensity** — strength of the expressed language, represented from 0 to 1.
- **Negation** — the degree to which polarity-bearing content falls within a negation scope, represented from 0 to 1.

A Mamdani FIS combines these inputs through an 18-rule IF–THEN rule base. Its output is a sentiment score from -1 to +1, mapped to five labels:

`Very Negative · Negative · Neutral · Positive · Very Positive`

The inference pipeline uses fuzzification, minimum-based rule firing, Mamdani implication and maximum aggregation, followed by centroid defuzzification.

See [System architecture](docs/system-architecture.md) for a high-level diagram.

## Human-readable reasoning

The implementation returns more than a sentiment label. Its prediction trace can include:

- extracted polarity, intensity and negation values;
- membership degrees for the linguistic input sets;
- the rules that fired and their firing strengths;
- the limiting antecedent for each fired rule; and
- the aggregated output and defuzzified score.

This makes the rule-based decision process inspectable. It does not mean that every linguistic nuance or every model behaviour is fully explained.

## Evaluation snapshot

The saved evaluation record includes the following results:

| Configuration | Accuracy | Macro F1 |
|---|---:|---:|
| Fuzzy system — lexicon only | 47.07% | 41.13% |
| Fuzzy system — VADER-integrated lexicon | 51.95% | 50.47% |
| TF–IDF + Logistic Regression | 84.62% | 83.70% |

These figures are transcribed from the project's saved evaluation record. They are reported as a historical experiment snapshot, not as independently reproduced results or a claim that the configurations have been re-run under a single verified protocol.

**Reproducibility note:** the saved results record specifies a test fraction of approximately 0.30, while the supplied evaluation script currently sets `TEST_SIZE = 0.2`. This configuration discrepancy must be reconciled and the evaluation re-run before these results are used for a formal, directly comparable benchmark.

For further context, see [Evaluation summary](docs/evaluation-summary.md).

## Scope and limitations

The project focuses on English-language Twitter/social-media text and a lexicon-based feature-extraction pipeline. Important limitations include:

- sentiment lexicon coverage affects the quality of extracted polarity;
- negation is handled using a fixed token window, which may not match the grammatical scope in every sentence;
- sarcasm, irony, implicit sentiment and complex mixed sentiment remain difficult cases;
- the fuzzy membership functions and rule base are designed for interpretability and are not presented as statistically optimised parameters; and
- the evaluation record needs a reproducibility check before stronger performance conclusions are drawn.

## Technologies

The supplied implementation uses Python and NumPy for the fuzzy inference components. The evaluation script also uses pandas and scikit-learn. The Twitter-oriented preprocessing and lexicon integration are implemented in the project package.

## Repository contents

- `docs/research-overview.md` — project motivation, approach and contribution.
- `docs/system-architecture.md` — high-level inference pipeline.
- `docs/evaluation-summary.md` — recorded results and reproducibility caveats.

## Intellectual property and reuse

Copyright © 2026 Yee Kin Zaw. All rights reserved.

This repository contains an authored research overview only. It does not grant permission to copy, redistribute, adapt or commercially use the underlying private software implementation or any material not expressly included here. No open-source software licence is granted by this overview.

Before publication, confirm the applicable intellectual-property position with Manchester Metropolitan University and check attribution and permissions for any third-party dataset, lexicon or other resource mentioned in the final public version.

## Contact and academic context

This work was undertaken as an MSc Artificial Intelligence dissertation project at Manchester Metropolitan University.

For academic discussion or questions about the research overview, please use the contact details on the author's GitHub profile.
