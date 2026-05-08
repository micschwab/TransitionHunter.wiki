## Transition Report

TransitionHunter is built to report statistics on novel classifications of types or subtypes (to catch transitions between either) of sufficient "match quality" (a SNID-SAGE goodness of fit metric to the best-fitting template). Reporting the first instance, they appear chronologically, as well as their frequency and persistence.

### Confidence Metrics
Transition reports are printed directly to the terminal and saved in transition.log.

Transitions are reported if the data passes quality cuts, balancing the following metrics:

1. Consecutive Identifications: How persistent is the classification, is it long enough to be physical?
2. Ambiguity: How confident is SNID-SAGE in the reported type or subtype, is the second-best fit novel or what we would have expected?
3. Frequency: How many spectra were given this classification?

## Simplistic Flow Chart
<img width="1005" height="564" alt="image" src="https://github.com/user-attachments/assets/7603668f-0406-484b-8c3e-5f9712447e61" />
