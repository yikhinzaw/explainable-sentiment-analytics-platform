# System architecture (high-level)

The following diagram describes the high-level flow. It intentionally omits source code, exact membership-function parameters and the full rule definitions.

```mermaid
flowchart TD
    A[Social-media text] --> B[Text preprocessing]
    B --> C[Lexicon-based feature extraction]
    C --> D[Polarity]
    C --> E[Intensity]
    C --> F[Negation]
    D --> G[Fuzzification]
    E --> G
    F --> G
    G --> H[18-rule Mamdani inference]
    H --> I[Rule firing and contribution trace]
    H --> J[Implication and max aggregation]
    J --> K[Centroid defuzzification]
    K --> L[Sentiment score]
    L --> M[Five-level sentiment label]
    I --> N[Human-readable explanation]
    M --> N
```

## Main stages

| Stage | Purpose |
|---|---|
| Text preprocessing | Normalises social-media text while retaining selected sentiment-bearing signals. |
| Feature extraction | Derives polarity, intensity and negation values from the text. |
| Fuzzification | Maps crisp inputs to degrees of membership in linguistic sets. |
| Rule inference | Evaluates the 18 IF–THEN rules using minimum-based AND firing. |
| Aggregation | Applies Mamdani clipping and maximum aggregation to output fuzzy sets. |
| Defuzzification | Uses the centroid method to calculate a crisp sentiment score. |
| Explanation output | Reports the predicted label and a trace of fired rules and their strengths. |

## Interpretability boundary

The explanation trace makes the rule-based inference path inspectable. It does not explain every limitation in the upstream text-processing stage, guarantee that the lexicon captures context correctly, or establish through a user study that every explanation is understood as intended.
