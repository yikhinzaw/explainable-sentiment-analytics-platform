# Research overview

## Project title

**Interpretable Fuzzy Logic-Based Sentiment Analysis with Human-Readable Reasoning for Social Media Text**

## 1. Motivation

Sentiment analysis is commonly used to identify positive, negative or neutral opinions in text. A prediction alone, however, may provide limited insight into how the system reached its decision. This project investigates a rule-based fuzzy-logic approach in which the representation of sentiment and the decision process are designed to be inspectable.

The central motivation is to explore whether linguistic variables and explicit IF–THEN rules can provide a human-readable account of a sentiment prediction, rather than relying only on a final class label or score.

## 2. Aim

The project aims to develop and evaluate an interpretable sentiment-analysis system for social-media text using a Mamdani Fuzzy Inference System, with human-readable reasoning linked to the system's linguistic features and activated rules.

## 3. Approach

The text-processing stage derives three crisp inputs:

1. **Polarity** — the orientation of sentiment in the text.
2. **Intensity** — the strength with which sentiment is expressed.
3. **Negation** — the extent to which sentiment-bearing content is affected by negation.

These inputs are represented as fuzzy linguistic variables. The Mamdani inference system evaluates an 18-rule IF–THEN rule base and produces a continuous sentiment score. The score is mapped to five output categories: Very Negative, Negative, Neutral, Positive and Very Positive.

At a high level, inference proceeds through:

1. **Fuzzification:** convert crisp input values into membership degrees.
2. **Rule evaluation:** calculate rule firing strengths using a minimum operator for the AND conditions.
3. **Implication and aggregation:** clip consequent membership functions using the firing strengths and combine them using maximum aggregation.
4. **Defuzzification:** calculate a crisp output using the centroid method.

## 4. Human-readable reasoning

The system is designed to expose intermediate information associated with an individual prediction. This includes the extracted input values, membership degrees, fired rules, firing strengths and the limiting antecedent that determines each rule's strength. The final sentiment score and label are presented alongside this trace.

The explanation is therefore tied to the system's actual rule-based inference process. It is not a post-hoc approximation of a separate black-box classifier.

## 5. Evaluation

The supplied saved evaluation record reports results for a lexicon-only fuzzy configuration, a VADER-integrated fuzzy configuration and a TF–IDF plus Logistic Regression baseline. The recorded accuracy and macro-F1 values are reproduced in `evaluation-summary.md`.

The saved result metadata indicates a test fraction of approximately 0.30, whereas the supplied evaluation script currently specifies a 0.20 test fraction. This discrepancy means the evaluation configuration must be reconciled and the experiment re-run before the figures are treated as a fully reproducible, directly controlled comparison.

## 6. Limitations

The approach depends on the quality and coverage of the sentiment lexicon used to derive polarity. The supplied feature extractor handles negation through a fixed three-token window, which is a heuristic and may not capture syntactic scope reliably. Sarcasm, irony, implicit sentiment and mixed sentiment are also challenging. The fuzzy membership functions and rules are manually specified rather than statistically optimised.

The current portfolio summary does not claim a formal user study of explanation quality or that all users interpret the rule traces in the same way.

## 7. Research contribution

The project provides a modular implementation of a Mamdani fuzzy sentiment-analysis pipeline in which linguistic feature extraction, fuzzy inference and human-readable rule traces are connected. Its contribution is the investigation and implementation of an interpretable-by-design reasoning path for sentiment classification, together with an empirical comparison against selected sentiment-analysis baselines.

## 8. Future directions

Potential extensions include improving lexicon coverage, investigating more context-sensitive negation handling, broadening evaluation across datasets and sentiment domains, and conducting a structured evaluation with users to assess whether the explanations are understandable and useful.
