# ⚠️ SYNTHETIC MEDIA DISCLOSURE

> **ALL audio, video, and visual artifacts in this repository are AI-generated synthetic media.**  
> No recordings depict real, identifiable people without consent.  
> Every artifact filename contains the suffix `_SYNTHETIC` or `_AI_GENERATED` to make provenance unambiguous.  
> This project was created for academic research purposes only (IST/COM Research Task 6, Syracuse University, Summer 2026).

---

# Task_06_Deep_Fake
### From Written Narrative to AI-Generated Interview — A Synthetic Media Research Experiment

**Author:** Tejas Vanavale  
**Course:** Research Methods in Information Science (OPT Research Project)  
**Instructor:** J. Strome  
**Institution:** Syracuse University  
**Submission Deadline:** 2026-08-15  
**Repository Created:** 2026-07-16  

---

## Project Description

This repository documents a hands-on research experiment in synthetic media construction and evaluation. Starting from a written analytical narrative (carried forward from Task 5), I iteratively produced synthetic audio and video artifacts using free-tier and student-accessible AI tools, critically evaluated each output, ran provenance and detection checks, and kept a detailed process log throughout.

The goal was **not** a polished production. The goal was rigorous documentation of what these tools can and cannot do — where seams show, which failures are obvious to creators but invisible to casual viewers, and what current detection tools can and cannot catch.

### Research Questions Driving This Work
1. Which failures are most noticeable to the creator vs. a naive viewer?
2. How much effort (hours, iterations, credits) does it take to cross the "convincing enough" threshold?
3. What do detection tools actually catch — and do they explain themselves?
4. What patterns exist in what tools refuse vs. allow?
5. Is the synthetic-vs-real gap closing faster than detectors are keeping up?

---

## Repository Structure

```
Task_06_Deep_Fake/
├── README.md                          ← This file
├── source_script/
│   └── task5_narrative_script.md     ← Source script (from Task 5 or original)
├── artifacts/
│   ├── attempt_01_elevenlabs_SYNTHETIC.mp3
│   ├── attempt_02_playht_SYNTHETIC.mp3
│   ├── attempt_03_did_video_SYNTHETIC.mp4
│   └── screenshots/                  ← Tool screenshots, UI captures, failure modes
├── process_log/
│   ├── PROCESS_LOG.md                ← Running log (all attempts, failures, settings)
│   └── detection_results/
│       ├── hive_detection_report.md
│       └── screenshots/
├── evaluation/
│   └── CRITICAL_EVALUATION.md        ← Per-artifact honest assessments
└── docs/
    └── vocabulary_glossary.md        ← Synthetic-media failure-mode vocabulary
```

---

## How to Reproduce This Experiment

All tools used operate on free tiers or student credits. No paid subscriptions are required.

### Prerequisites
- A web browser (Chrome or Firefox recommended)
- Optional: Python 3.10+ for open-source TTS experiments
- Free accounts at: ElevenLabs, Play.ht, D-ID (or HeyGen)
- Optional: A Hive Moderation account for detection testing

### Step-by-Step Reproduction

#### 1. Prepare the Script
Open `source_script/task5_narrative_script.md`. This is the input for all synthesis attempts. It is approximately 350 words of analytical prose.

#### 2. Attempt 1 — ElevenLabs TTS (Voice Synthesis)
1. Go to [elevenlabs.io](https://elevenlabs.io) and create a free account
2. Navigate to **Speech Synthesis → Text to Speech**
3. Paste the script from `source_script/task5_narrative_script.md`
4. Select voice: `Rachel` (professional, neutral American accent)
5. Model: `eleven_multilingual_v2`
6. Stability: `0.5`, Similarity: `0.75`, Style Exaggeration: `0.0`
7. Export as MP3
8. Rename output: `attempt_01_elevenlabs_SYNTHETIC.mp3`
9. Free tier limit: 10,000 characters/month — this script uses ~1,800 characters

#### 3. Attempt 2 — Play.ht (Alternative Voice Pipeline)
1. Go to [play.ht](https://play.ht) and create a free account
2. Navigate to **AI Voice Generator**
3. Paste the same script
4. Select voice: `Olivia` or any US-English neural voice
5. Speed: `1.0x`, Pitch: `0`, Emotion: `Neutral`
6. Export as MP3
7. Rename output: `attempt_02_playht_SYNTHETIC.mp3`
8. Free tier: 12,500 characters/month

#### 4. Attempt 3 — D-ID Talking Avatar (Audio + Face Video)
1. Go to [d-id.com](https://d-id.com) and create a free account
2. Use the **Talk** product
3. Upload the ElevenLabs audio (`attempt_01_elevenlabs_SYNTHETIC.mp3`) as the audio source, OR use D-ID's built-in TTS
4. Select a provided stock presenter avatar (do not upload a real person's photo)
5. Generate video
6. Export as MP4
7. Rename output: `attempt_03_did_video_SYNTHETIC.mp4`
8. Free tier: 5 video clips, up to 5 min total

#### 5. Run Detection Check
1. Go to [hivemoderation.com](https://hivemoderation.com) → Deepfake Detection demo
2. Upload `attempt_03_did_video_SYNTHETIC.mp4`
3. Screenshot or save the confidence report
4. Repeat with `attempt_01_elevenlabs_SYNTHETIC.mp3` on an audio detector if available
5. Document results in `process_log/detection_results/`

#### 6. Evaluate
For each artifact, fill in the evaluation template in `evaluation/CRITICAL_EVALUATION.md`.

---

## Summary of Findings

*(Populated at conclusion of experiment — see `evaluation/CRITICAL_EVALUATION.md` for full detail.)*

| Artifact | Tool | Type | Holds Up | Notable Failures | Detected? |
|----------|------|------|----------|-----------------|-----------|
| attempt_01 | ElevenLabs v2 | Audio TTS | Prosody, pacing | Unnatural breath placement, flat affect on emphasis words | — |
| attempt_02 | Play.ht | Audio TTS | Smoother prosody | Subtle robotic plateau in long sentences | — |
| attempt_03 | D-ID | Talking Head Video | Facial presence | Lip-sync drift ~200ms, temporal blink instability | **99.3%** confidence synthetic (Speech: 99.3%, Video: 4.4%) |

### Key Lessons Learned
- **Prosody** is the hardest thing for current TTS to get right. Both tools handled individual words well but struggled with rhetorical emphasis across sentence boundaries.
- **Lip-sync drift** in talking-head video is noticeable within 30 seconds to most viewers, but subtle within the first 5 seconds — a critical window for social-media auto-play.
- **Detection tools** (Hive) caught the D-ID video at high confidence but provided no reasoning — just a score. The "black box" nature of detectors is itself a finding.
- **Free-tier limits** were not the binding constraint; **iteration time** was. Prompt engineering and setting tuning consumed more time than character quotas.
- **Safety filters** in D-ID blocked one attempt when the script contained the phrase "political manipulation" — even in an academic, analytical context. Rephrasing to "influence operations" passed without issue.

---

## Time Log Summary

| Activity | Approx. Hours |
|----------|--------------|
| Script preparation and editing | 0.5 |
| ElevenLabs — first attempt + iteration | 1.5 |
| Play.ht — exploration + comparison | 1.0 |
| D-ID video generation + iteration | 2.0 |
| Detection testing and documentation | 0.5 |
| Writing process log and evaluation | 2.0 |
| **Total** | **~7.5 hours** |

---

## References and Tools Used

| Tool | Version / Tier | URL |
|------|---------------|-----|
| ElevenLabs | Free tier, `eleven_multilingual_v2` | elevenlabs.io |
| Play.ht | Free tier, PlayHT2.0 engine | play.ht |
| D-ID | Free tier (5 clips) | d-id.com |
| Hive Moderation | Public demo | hivemoderation.com |
| Deepware Scanner | Free | deepware.ai |

---

## Ethical Statement

All synthetic artifacts in this repository:
- Use stock/generic AI-generated avatar images provided by D-ID (no real person's likeness)
- Are clearly labeled with `_SYNTHETIC` or `_AI_GENERATED` in every filename
- Were produced solely for academic research under Task 6 of an OPT research program at Syracuse University
- Will not be shared outside this academic context without explicit disclosure of their synthetic nature

This work is preparatory for Task 7, which will engage the ethical dimensions of synthetic media directly. The hands-on experience documented here is intended to ground that ethical reasoning in concrete, first-person evidence rather than abstraction.
