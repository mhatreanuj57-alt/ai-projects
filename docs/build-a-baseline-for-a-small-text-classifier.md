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

## Build a word count baseline

Fit a word-count vocabulary on training tickets. Transform held-out messages using that frozen vocabulary.

A new word in evaluation must leave the feature dimension unchanged. Count messages with no known words separately.

## Choose a review threshold

On a validation set compare cutoffs of 0.5 and 0.8 for the same urgency scores.

Count missed urgent tickets and total referrals at each cutoff. Freeze the choice before inspecting final test labels.
