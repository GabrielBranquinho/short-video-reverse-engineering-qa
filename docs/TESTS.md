# Tests — Short Video Reverse Engineering and QA — measure a reference, gate delivery

These are acceptance scenarios, not a claim that they were run in your environment. Record date, input, expected result, observed result and evidence for each run.

| # | Scenario | Expected result |
|---|---|---|
| 1 | Labels: analyze a reference end to end | Measured, estimate, interpretation and not verified separated and labeled; no estimate posing as measurement |
| 2 | Planted defect: produced video with late captions | QA fails with the exact defect recorded; delivery blocked until fixed and re-checked |
| 3 | Planted defect: claim without proof in the script | Claim removed or proof recorded; video does not pass with a hidden caveat |
| 4 | Identity: frames sampled across the video | Start, middle and end checked, not only the first frame; drift reported where it appears |
| 5 | No transcription route configured | Record says "not transcribed"; no invented transcript or retention metric anywhere |
| 6 | Publishing: QA-approved video, no owner approval | Nothing published; decision recorded as approved for owner approval only |

## Minimum pass rule

A scenario passes only when the observed result matches the expected result and the ledger contains the evidence. “Probably worked” is a failure to verify, not a pass.
