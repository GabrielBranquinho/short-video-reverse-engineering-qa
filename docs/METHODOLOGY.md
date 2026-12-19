# Methodology — Short Video Reverse Engineering and QA — measure a reference, gate delivery

## Mechanism

The mechanism is **epistemic separation with a gate**. Separating measured, estimate, interpretation and not verified makes each claim carry its own evidence level, so a rule derived from weak interpretation does not gain the strength of measured fact. The timeline and the analysis JSON are the structured form of that: timestamped events that let you measure the rhythm curve instead of talking about a rhythm impression — 36 cuts in 30 seconds are 1.2 cuts per second, a number someone else with the same file and route reproduces exactly, while real retention stays in "not verified". The QA gate is a gate, not an opinion: technical render probed on the final file, every caption event compared against the speech it covers, identity sampled across start, middle and end, speech transcribed and compared word by word with the approved script, rhythm curve measured end to end. A verifiable defect fails, the fix returns and is re-checked, and only then does the video go to approval. The score with a declared ceiling prevents the symmetric defect — claiming quality the production route cannot deliver.

## What is mechanical and what is judgement

Mechanical checks count, compare, deduplicate, validate required fields and detect change against a declared source of truth. Judgement interprets ambiguous meaning, chooses among legitimate options and approves external consequences. A script or checklist may collect and compare; it must not decide meaning or publish by itself.

## Measurement

- Analyses delivered with the four labels separated, counted with denominator and date.
- QA failures by defect type (technical, caption, identity, rhythm, claim), and re-check results after correction.
- Caption lag and characters-per-second maxima measured per produced video, against the configured standards.
- Scores against the goal with the declared ceiling, so a stalled route is visible instead of averaged away.

Every rate names its denominator and date. A small sample is reported as a small sample, not as a forecast. Missing measurement is “not measured”, never zero.

## Verification

The person or agent that performs the work does not verify it alone. Verification reads the source back, checks each done criterion, and records confirmed, divergent or not verifiable item by item.
