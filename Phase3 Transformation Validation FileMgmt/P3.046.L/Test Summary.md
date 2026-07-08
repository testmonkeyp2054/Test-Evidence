# P3.046.L - Modular transformation engine - parse stage failure stops pipeline

### Objective

Verify the pipeline stops at the parse stage when a parse error occurs, with a clear failure logged and no partial output emitted.

### Test Steps

1. Configure a modular pipeline with a parse stage.
2. Submit a malformed payload that will fail at the parse stage (e.g. invalid CSV to a CSV parser).
3. Observe pipeline behaviour and inspect logs.

### Expected Outcome

The pipeline stops at the parse stage. No partial output is emitted. A clear failure is logged identifying the stage name (parse) and the failure reason. The file is moved to Nack.
