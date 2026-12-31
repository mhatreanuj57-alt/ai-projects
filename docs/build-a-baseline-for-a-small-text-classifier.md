# Build a baseline for a small text classifier

## Define the prediction unit

Predict whether a support ticket needs a human reply. Use only fields available when the ticket arrives.

Exclude resolution notes. Otherwise the model can learn the outcome from a field that is absent at prediction time.

## Split by conversation

Group repeated replies under the original ticket ID before splitting the data.

Check that the intersection of training and evaluation ticket IDs is empty. Keep a whole conversation together even if its subject changes.

## Measure the majority baseline

In a training sample of 80 routine and 20 urgent tickets, the most frequent class is routine.

Always predicting routine scores 80% on this sample while missing every urgent case. Record both numbers before training.
