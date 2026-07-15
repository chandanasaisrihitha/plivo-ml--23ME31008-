# NOTES

## Best Configuration

The best-performing configuration was the original baseline model trained for 2,000 optimization steps using the provided training corpus. The baseline achieved a development score of approximately **2.3718 bits per byte (BPB)**.

## Experiments Performed

1. Replaced the Adam optimizer with AdamW, enabled weight tying, and added gradient clipping.
   - Result: Higher BPB (worse performance).

2. Enabled weight tying while keeping the original Adam optimizer.
   - Result: Higher BPB than the baseline.

3. Added a cosine learning rate scheduler with the original Adam optimizer.
   - Result: Highest BPB among the experiments (worst performance).

## Conclusion

Under the fixed parameter budget and 2,000-step training budget, the original baseline configuration generalized better than the tested modifications. Therefore, the baseline checkpoint was selected as the final submission.