# Build a baseline for a small text classifier

## Define the prediction unit

Predict whether a support ticket needs a human reply. Use only fields available when the ticket arrives.

Exclude resolution notes. Otherwise the model can learn the outcome from a field that is absent at prediction time.
