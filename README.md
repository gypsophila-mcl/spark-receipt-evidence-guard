# Purchase Receipt Evidence Guard

Local procurement receipt reconciliation using official **Spark-X2.6 1.7B** and **SparkACEHarness**. All data is fictional. No automatic payment decisions.

## Actual verified result
- Spark extracted 12/12 correct normalized records on the frozen 12-note fixture.
- The Harness structured skill produced an XLSX with 12 rows, six matched and six review-required. All six expected exception flags matched (three amount mismatches, one missing PO, one ambiguous PO, one duplicate invoice).
- Nine deterministic tests passed. An injected duplicate model record was rejected without a file; unchanged actual model records were replayed successfully through the same structured executor.
- The actual tool call completed; an extra shell inspection was denied by the runner and the five-step cap ended the turn. Independent reopened-cell verification succeeded. No claim of autonomous full-turn completion.

![Actual workflow from input through local model and tool](workflow-walkthrough.png)

![Reopened workbook preview](workbook-preview.png)

## Download and reproduce
- [Complete runnable source, data, raw trace, test results, recovery evidence and guide](Spark-Receipt-Evidence-Guard.zip)
- [Actual output workbook](review.xlsx)

Spark model: XHToken/Spark-X2.6-1.7B-GGUF, revision 547ea7e236a6021ff027eab8e393f1bc38b6de81, Q4_K_M, verified SHA256. SparkACEHarness core: c0a82c0daec68be692b8feb52cf0c1d5a4240a30. Local CPU-only Linux cloud machine, llama.cpp b13656, loopback endpoint, 6 inference threads, 16K context. The ZIP includes explicit setup and run steps. No model weights or credentials are bundled.

This is a small English text fixture, not a production benchmark, OCR or fraud system. The output is a human-review aid, not payment approval.

## Contributors and disclosure
Solo entrant Ma CangLong (@gypsophila-mcl) authorized free model download and prototype preparation. OpenAI assistant created the code, original synthetic fixture, tests, evidence illustrations and documentation, and orchestrated actual local Spark/Harness execution. The reported figures are from observed runs. Upstream dependencies retain their licenses.
