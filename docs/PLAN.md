# SarvamRakshak — Build Plan

Sarvam Year-End Hackathon (25–30 December 2026). Solo build.

## Problem

Voice-cloning scams in India increasingly impersonate a family member — a
"son" or "daughter" in distress asking for urgent money over a call. Caller ID
and spam databases do not catch this, because the number can be new and the
voice itself is the weapon.

## Core feature

**Family-voice impersonation detection.** A user enrols short samples of
trusted family voices. When a suspicious call recording is checked, the system
compares the caller's voice against the enrolled voices and flags a mismatch
when someone is pretending to be family.

This is enrolment + comparison, not per-family model training: pretrained
speaker embeddings do the heavy lifting, so a new family member can be added
with a few seconds of audio.

## Approach

1. **Speaker embeddings** — pretrained model (ECAPA-TDNN class) converts each
   voice sample into a fixed-size embedding; enrolled family members are stored
   as reference embeddings.
2. **Threshold calibration** — cosine similarity between the caller embedding
   and each enrolled embedding, with a threshold tuned on genuine vs. impostor
   pairs so the verdict is honest about uncertainty (match / no match / unsure).
3. **Transcript risk fusion** — Sarvam speech-to-text transcribes the call
   (Hindi / English / Hinglish), and scam-pattern signals in the transcript
   (urgent money, OTP, secrecy, threats) are fused with the voice verdict into
   one final risk result.
4. **Known limits, stated plainly** — a high-quality clone of the actual
   enrolled voice or a replayed genuine recording can still pass a voice check,
   so a family challenge phrase is part of the recommended flow.

## Timeline

- **25 Dec** — setup: Sarvam API access, repo scaffolding, embedding pipeline.
- **26–27 Dec** — enrolment + verification flow, threshold calibration.
- **28 Dec** — Sarvam STT integration and risk fusion.
- **29 Dec** — demo UI, end-to-end test with genuine and impersonation samples.
- **30 Dec** — polish, demo video, submission.

## Privacy

Voice samples are sensitive. Enrolment audio is used only to derive embeddings,
retention is minimised, and no sample is shared with third parties. Design is
DPDP Act 2023 aware; no formal compliance claim is made.
