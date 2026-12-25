# SarvamRakshak — Architecture

Design notes for the family-voice impersonation detection build described in
[PLAN.md](PLAN.md). This document describes the intended architecture; it is
not a claim that every piece below is implemented yet.

## Overview

SarvamRakshak answers one question about a suspicious call: does the caller's
voice actually match the family member they claim to be? It combines two
independent signals into a single verdict:

1. **Voice match** — speaker-embedding similarity against enrolled family
   voices.
2. **Transcript risk** — scam-pattern signals in what was said, from Sarvam
   speech-to-text.

Neither signal alone is treated as proof. The output is a risk verdict
(match / no match / unsure, with reasons), not a guarantee.

## Enrolment flow

1. A family member records a few short voice samples with consent.
2. Each sample is converted to a speaker embedding by a pretrained model
   (ECAPA-TDNN class). No per-family model training happens; enrolment is
   just storing reference embeddings.
3. Multiple samples per person are kept as separate reference embeddings (or
   averaged after quality checks), so one noisy recording does not define the
   whole reference.
4. Raw enrolment audio is not needed after embedding extraction and should
   not be retained by default.

## Embedding store

- One record per enrolled person: a label chosen by the user, the reference
  embedding vectors, and minimal metadata (enrolment date, sample count).
- Embeddings are biometric-adjacent data: they are stored only for the
  comparison the user asked for, are never shared with third parties, and
  are deleted when the person is removed.
- The store is deliberately small and local-first in design; a family is a
  handful of people, not a searchable population database.

## Verification flow

1. A suspicious call recording (or clip) is submitted for checking.
2. The caller's speech is embedded with the same pretrained model.
3. Cosine similarity is computed against each enrolled person's reference
   embeddings; the best score per person is kept.
4. The score is compared against calibrated thresholds (below) to produce a
   voice verdict per claimed identity: match, no match, or unsure.
5. In parallel, the audio is transcribed and scored for scam patterns.
6. Voice verdict and transcript risk are fused into one final result with
   plain-language reasons.

## Threshold calibration

- A single hard threshold would lie about certainty, so two thresholds are
  used: above the upper bound is a match, below the lower bound is a
  no-match, and between them the honest answer is "unsure — verify another
  way".
- Thresholds are tuned on genuine pairs (same speaker, different recordings)
  versus impostor pairs (different speakers), watching the false-accept and
  false-reject trade-off. For a fraud tool, false accepts (waving an
  impersonator through) are the costlier error, so calibration leans strict.
- Short, noisy, or heavily compressed call audio widens the unsure band
  rather than forcing a confident verdict.
- No accuracy number is claimed until it is measured on held-out samples;
  calibration results will be reported with the sample sizes behind them.

## Sarvam STT risk fusion

- Sarvam speech-to-text transcribes the call in Hindi, English, or Hinglish,
  which is how these scams are actually spoken in India.
- The transcript is checked for scam-pattern signals: urgent money requests,
  OTP or credential asks, secrecy pressure ("don't tell anyone"), threats,
  and impersonation of bank / police / KYC authority.
- Fusion rules are conservative: a voice mismatch plus scam patterns is high
  risk; a voice match does not cancel strong scam patterns (a cloned or
  replayed genuine voice can still pass the voice check); an unsure voice
  verdict plus scam patterns still warns.
- The final output lists which signals fired, so the user sees the reasoning,
  not just a score.

## Known limits

- A high-quality clone of the actual enrolled voice, or a replayed genuine
  recording, can pass the voice check. That is why a family challenge phrase
  (a question only the real person can answer) is part of the recommended
  flow.
- Speaker embeddings degrade with very short clips, background noise, illness,
  and strong emotion — all common in distress-scam calls. The unsure verdict
  exists for exactly this.
- This checks a recording after the fact; it is not live in-call interception,
  and no such capability is claimed.

## Privacy notes

- Voice samples are sensitive personal data. Enrolment audio is used only to
  derive embeddings, retention is minimised, and samples are not shared with
  third parties.
- Enrolment requires the family member's consent; anyone enrolled can be
  removed, which deletes their embeddings.
- Only the audio needed for a check is processed, and check results focus on
  the verdict and reasons rather than storing full call recordings.
- The design is DPDP Act 2023 aware; no formal compliance claim is made.
