# Short Video Reverse Engineering and QA — measure a reference, gate delivery

**Measure a reference short video into editing rules you can apply to your own script — and block delivery while a verifiable defect remains.**

Português: **Engenharia reversa de vídeo e controle de qualidade de vídeos curtos** — [README.pt-BR.md](README.pt-BR.md)

![Demonstration flow](assets/demo.svg)

This repository is the focused product entry point for project 014 from the [projetos-muse library](https://github.com/GabrielBranquinho/projetos-muse). The library keeps the complete method and neighbouring projects; this repository makes one problem understandable and usable without reading the whole collection first.

## The problem

Copying the "style" of a video that performed, without measuring, becomes vague imitation: the result resembles the reference from afar and does not work up close, and nobody knows which ingredient was missing. On the other side, a produced video delivered without checking goes out with late captions, identity drifting across the seconds, metronome rhythm and unproven claims — verifiable defects nobody verified. This skill has two halves that complete each other: measure the reference (transcript, second-by-second timeline, frames) separating what was measured from what is interpretation, ending in concrete editing rules; then gate delivery of the produced video while any verifiable defect remains.

## What it does

- Measures the reference instead of imitating its "style": local file, duration and resolution recorded, audio, frames and metadata extracted with a declared tool.
- Transcribes only through a verifiable route checked against the audio; with no route, records "not transcribed" and works from what is observable — never invents a transcript, timeline or retention metric.
- Builds a second-by-second timeline and a structured analysis (JSON) so rhythm is a measured curve, not an impression.
- Separates every claim into four labels that never mix unmarked: measured, estimate (declared, with its basis), interpretation, and not verified.
- Ends in concrete editing rules for a different script — cut rhythm, captions, hook structure — taking structure and rhythm, never the reference's script, identity or promise.
- Gates delivery of the produced video: technical render, captions against speech, identity in frames across the whole video, anti-metronome rhythm and claims with proof; a verifiable defect fails, gets fixed and is re-checked before approval.

## Install in one prompt

Give your AI agent this prompt:

```text
Read https://raw.githubusercontent.com/GabrielBranquinho/short-video-reverse-engineering-qa/main/SKILL.md in full and apply it to my case. Start with the adaptation interview, one question at a time. Do not invent facts about me, do not spend money, publish, send messages in my name, delete anything, or make a commercial/sensitive decision without my specific approval of the exact item. Record state outside the chat and verify by reading back before saying anything is done.
```

No connector is installed by downloading the skill. If your environment lacks an account, connector, scheduler or source access, the agent must declare that limit and work only with what you provide.

## How it works

1. Receive the reference as a local file; record duration and resolution; extract audio, frames and metadata with the declared tool.
2. Transcribe only through a verifiable route checked against the audio; with no route, record "not transcribed" and continue from the observable.
3. Build the second-by-second timeline and structured analysis of measured events.
4. Separate measured, estimate (declared, with basis), interpretation and not verified — labels never mix unmarked.
5. Derive concrete editing rules for a different script: cut rhythm, captions, hook structure; no copied content or identity.
6. Run the QA gate on the produced video: technical render, captions against speech, identity in frames across the whole video, anti-metronome rhythm, claims with proof.
7. Score honestly against the goal with the route's ceiling declared; a verifiable defect fails, is fixed and re-checked; only then does the video go to the owner's approval and official-channel publishing.

### Approval gates

- Publish only with the owner's approval of the exact video, caption and account, through the platform's official channel; QA approval is not publishing approval.
- A verifiable defect is not a "detail": it fails QA and returns for correction, with the exact defect recorded and the same checks re-run.
- A claim without proof leaves the video; it does not enter with a hidden caveat, and decorative data never poses as evidence.
- Third-party brand, identity or script detected in the material blocks delivery until it is out.

## Fictional example

A fictional quick-cooking reference is analyzed on 2026-01-15: local file, 30 seconds, 1080x1920, audio, frames and metadata extracted with a declared tool, transcript through a verifiable route checked against the audio. **Measured** — 36 cuts in 30 seconds, an average of 1.2 cuts per second (36 / 30); longest scene 2.0 seconds; captions averaging 13 characters per second; finished dish visible in the first frame and first speech at 0.5 seconds. **Estimate**, declared — about half the scenes with camera movement, by visual count in the frames. **Interpretation** — the hook shows the result before the process, the payoff at 25 seconds delivers the complete recipe, and the closing call asks for the variation the viewer would make. **Not verified** — real retention and traffic origin, which are not observable from outside. Applicable rules come out concrete: scenes up to about 2 seconds in this format, captions up to about 14 characters per second in the safe zone, result visible in the first frame, a call with a concrete reason to comment — without copying the recipe, identity or promise. The produced video then passes the QA gate: 1080x1920, H.264 at 12 Mbps, no rotation, one audio track, no cut mid-sentence; caption lag at most 0.2 seconds against speech, no overlap, in the safe zone; identity checked in start, middle and end frames with no background or color drift; varied rhythm with no metronome stretch over 6 seconds; every claim with recorded proof or out of the video. Honest score 8 of 10 against the goal, ceiling declared beside it: generated narration limits naturalness. Decision: approved for the owner's approval — not published yet.

The example is invented and declared as such. It demonstrates the format and arithmetic; it is not a result promise and contains no personal data.

## What you get

- [`SKILL.md`](SKILL.md) — self-contained English skill.
- [`SKILL.pt-BR.md`](SKILL.pt-BR.md) — complete Brazilian Portuguese skill.
- [`PROMPT.md`](PROMPT.md) — copy-ready bilingual prompt.
- [`CONFIG.example.yaml`](CONFIG.example.yaml) — commented placeholders and safe defaults.
- [`docs/WORKFLOW.md`](docs/WORKFLOW.md), [`docs/METHODOLOGY.md`](docs/METHODOLOGY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), [`docs/PRIVACY.md`](docs/PRIVACY.md) and [`docs/TESTS.md`](docs/TESTS.md).
- [`templates/ledger.md`](templates/ledger.md), [`checklists/done-when.md`](checklists/done-when.md) and [`examples/fictional-run.md`](examples/fictional-run.md).

## Honest limits

- Analysis does not prove why a video performed. Concrete case: a reference with a half-second hook and fast rhythm may have performed because of topic, timing or account; copying its structure is a working hypothesis, not a guarantee.
- QA reduces verifiable defects; it does not guarantee distribution or results. A technically perfect video can reach few people, and the QA record must not be read as a reach promise.
- Identity checked only at the start is half a check: avatar, background and transition drift tends to appear in the middle and end, which is why sampled frames cover the whole video.
- A small sample neither condemns nor absolves a format: a few videos with few views do not support concluding that script, account or distribution is the problem.

## Technical notes

The method separates fixed checks from judgement. Counting, comparing, deduplicating and checking whether a required field exists can be mechanical; deciding meaning, approving an external action and interpreting an ambiguous case remain with the owner and agent. State lives outside the chat in a ledger with source, date, decision and evidence. A blocked source or action stops only that item, is recorded with the exact reason, and is never retried in a loop or reported as success.

## Library and licence

Complete library: [https://github.com/GabrielBranquinho/projetos-muse](https://github.com/GabrielBranquinho/projetos-muse). Licence: MIT, see [`LICENSE`](LICENSE).

<sub>Optional support: if you join Muse, redeem invite code `59FREV` in Settings within 48 hours of creating your account at https://muse.ai/join; under the invite-screen terms, both you and the author receive tokens. The code is free — never pay for an invite code.</sub>
