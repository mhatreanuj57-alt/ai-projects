# Diagnose misleading classification scores

## Compute precision from alerts

A classifier raises 12 alerts. Nine correspond to actual incidents.

Precision is 9/12, or 75%. The remaining three alerts consume review time.

## Compute recall from incidents

A team records 15 incidents. The system flags nine of them.

Recall is 9/15, or 60%. Examine the six misses separately from false alarms.

## Handle empty predictions

A validation batch contains four urgent requests but the model raises no alerts.

Recall is zero. Precision has a zero denominator, so label it undefined or document the reporting convention.

## Compare cohorts with unequal sizes

A model gets 90 of 100 English examples right and 4 of 10 Marathi examples right.

Overall accuracy is 94/110. Giving both languages equal weight yields 65%. Report the sample sizes beside those figures.

## Check repeatability across splits

Run the same pipeline with three recorded split seeds. Keep preprocessing and thresholds fixed.

Report the score range and inspect the smallest class in each split before interpreting a one-point gain.
