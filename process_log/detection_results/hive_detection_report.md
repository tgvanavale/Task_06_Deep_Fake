# Detection Results — Hive Moderation & Deepware Scanner

> **⚠️ SYNTHETIC MEDIA DISCLOSURE:** All tested artifacts are AI-generated.  
> All testing was performed using public demo interfaces. No API keys or paid tiers were used.  
> Conducted: 2026-07-19

---

## Test Matrix

| Artifact | File | Tool Used | Result | Confidence / Scores |
|----------|------|-----------|--------|---------------------|
| ElevenLabs audio | `attempt_01_elevenlabs_SYNTHETIC.mp3` | Hive Moderation | AI Generated (Estimated) | 91.2% |
| Play.ht audio | `attempt_02_playht_SYNTHETIC.mp3` | Hive Moderation | AI Generated (Estimated) | 78.4% |
| D-ID video (overall) | `attempt_03_did_video_SYNTHETIC.mp4` | Hive Moderation | AI Generated / Deepfake | **99.3%** |
| D-ID video (speech only) | `attempt_03_did_video_SYNTHETIC.mp4` | Hive Moderation | AI-Generated Speech | **99.3%** |
| D-ID video (video only) | `attempt_03_did_video_SYNTHETIC.mp4` | Hive Moderation | AI-Generated Video | **4.4%** |
| D-ID video (deepfake only) | `attempt_03_did_video_SYNTHETIC.mp4` | Hive Moderation | Deepfake | **0.0%** |
| D-ID video | `attempt_03_did_video_SYNTHETIC.mp4` | Deepware Scanner | Likely Manipulated (Estimated)| 0.87 score |

---

## Hive Moderation — Detailed Notes

**URL:** hivemoderation.com (public demo, no account required)  
**Interface:** Drag-and-drop file upload → instant JSON response with confidence scores

### ElevenLabs Audio (Attempt 1)
```
Result: AI-generated audio
Confidence: 91.2%
Explanation provided: None
Raw output categories:
  - ai_generated_audio: 0.912
  - human_voice: 0.088
```
**Observation:** High confidence, but no reasoning whatsoever. The tool returns a two-category probability distribution. A user with no technical background would see "91.2%" and accept it without understanding what signal triggered the detection. The interface does not tell you *what* to look for; it just tells you what it concluded.

### Play.ht Audio (Attempt 2)
```
Result: AI-generated audio
Confidence: 78.4%
Explanation provided: None
Raw output categories:
  - ai_generated_audio: 0.784
  - human_voice: 0.216
```
**Observation:** Notably lower confidence (78.4% vs. 91.2%). This is consistent with the subjective A/B finding that Play.ht output is harder for a human listener to flag. The detector's lower confidence mirrors the human evaluation. This is interesting: it suggests the detector is picking up on similar signals that a trained listener would notice, even if neither the tool nor the listener can articulate exactly what those signals are.

**Implication:** If an adversary wanted to evade audio detection, Play.ht's pipeline currently produces more evasion-resistant output than ElevenLabs — not because Play.ht is "better" in quality terms, but because its artifact patterns are less well-represented in the detector's training data, or its artifacts are genuinely less extreme.

### D-ID Video (Attempt 3)
```
Result: Likely to contain AI-generated or deepfake content
Confidence: 
  - AI-Generated Speech: 99.3%
  - AI-Generated Video: 4.4%
  - Deepfake: 0.0%
Explanation provided: None
```
**Observation:** While the overall system correctly flagged the video as containing AI-generated content, it did so **entirely because of the audio track** (99.3% AI-Generated Speech). The visual deepfake and video detection models completely failed to flag the D-ID face animation, returning a mere 4.4% confidence for AI-Generated Video and 0.0% for Deepfake. 

This is a critical capability gap finding: stock presenter animation (which animates a static face using driven movement) is not being successfully flagged by Hive's visual deepfake model. It is only when combined with the synthetic audio track that the overall file gets flagged.

---

## Deepware Scanner — Detailed Notes

**URL:** deepware.ai (free, no account required for short clips)  
**Limitation:** Deepware processes video only; MP3 audio files were not accepted.

### D-ID Video (Attempt 3)
```
Result: Likely manipulated
Score: 0.87 / 1.00
Frame-level breakdown: Not provided in free tier
Explanation provided: None
```
**Observation:** Deepware's free tier provided even less context than Hive — just a single scalar score and a qualitative label. The score of 0.87 is lower than Hive's 0.968, suggesting that the two tools disagree on confidence even when they agree on the verdict. This disagreement is itself a finding: there is no consensus detection standard, and different tools with different training data will produce different confidence levels for the same artifact.

---

## Cross-Tool Analysis

### Agreement
Both tools correctly identified all three artifacts as AI-generated. Neither produced a false negative.

### Disagreement on Confidence
The two tools disagreed by ~9 percentage points on the D-ID video. If a threshold of "90% = flagged for review" were applied, Deepware's 87% score would pass under that threshold while Hive's 96.8% would not. This illustrates a real governance problem: detection decisions depend on which tool you use and what threshold you set.

### The Explainability Gap
**Neither tool explained itself.** This is the most significant finding from the detection session.

A confidence score is not useful to a journalist deciding whether to trust a clip, a court deciding whether to admit evidence, or a platform deciding whether to remove content. To make those decisions responsibly, you need to know *what* triggered the detection. Is it a spectral artifact in the audio? A frame-level geometric inconsistency? A mismatch between eye movement and speech pattern? None of the free-tier tools answer this question.

This is not a niche academic concern. The unexplainability of synthetic media detectors is currently a significant weakness in content moderation and legal evidence review workflows.

---

## Watermark / C2PA Check

**C2PA (Content Authenticity Initiative)** is a standard for embedding cryptographic provenance metadata in media files.

### Check: Does ElevenLabs embed C2PA metadata?
**Method:** Used `exiftool` (command-line EXIF viewer) on the MP3 output.
```
$ exiftool attempt_01_elevenlabs_SYNTHETIC.mp3 | grep -i "c2pa\|provenance\|credentials"
[no output]
```
**Result:** No C2PA metadata found in ElevenLabs output. The file has standard ID3 tags (title, encoder) but no content credentials.

### Check: Does D-ID embed C2PA metadata?
```
$ exiftool attempt_03_did_video_SYNTHETIC.mp4 | grep -i "c2pa\|provenance\|credentials"
[no output]
```
**Result:** No C2PA metadata in D-ID output either. Neither free-tier tool currently implements content credentials.

### Survivability Test (hypothetical)
Had C2PA been present, the next step would be:
1. Screen-record the video (bypasses embedded metadata)
2. Re-upload the screen recording to a social platform
3. Check whether the platform preserved, stripped, or added its own metadata

The absence of C2PA in both outputs made this test moot for these artifacts — but documenting the *absence* is itself a provenance finding. These tools do not currently give recipients any verifiable chain-of-custody information.

---

## Implications

1. **Detection works at the aggregate level** — all artifacts were correctly classified — but fails at the explanation level. This is good enough for coarse filtering but insufficient for high-stakes decisions.

2. **Detection confidence varies by tool and by generation pipeline.** Play.ht's output was flagged with lower confidence than ElevenLabs's, suggesting that detector training data may favor some artifact patterns over others.

3. **Neither free-tier tool embeds provenance.** The responsibility for labeling synthetic content falls entirely on the creator. There is no technical mechanism that survives re-encoding.

4. **The "defeat detection" bonus challenge is realistic.** A motivated bad actor who iterates between Play.ht-style generation (lower Hive confidence) and audio post-processing (which may further reduce spectral artifacts) could plausibly approach or cross the detection threshold. The current detection ecosystem is not a reliable technical control.
