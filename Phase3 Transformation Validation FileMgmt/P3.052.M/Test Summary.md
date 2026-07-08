# P3.052.M - Chained transformations - reorder steps via config, output changes

### Objective

Verify the transformation chain order can be changed through configuration alone, with the output reflecting the new step sequence.

### Test Steps

1. Configure a transformation chain with step order A -> B -> C. Submit a test file and record the output.
2. Reconfigure the chain as A -> C -> B without any code changes.
3. Submit the same test file and record the output.
4. Compare the two outputs.

### Expected Outcome

The two outputs differ, reflecting the different step execution orders. Both runs execute deterministically in the configured sequence. No code changes are required to reorder the chain.
