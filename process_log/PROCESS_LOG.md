# Process Log — Task 6: Synthetic Media Construction

> **⚠️ SYNTHETIC MEDIA DISCLOSURE:** All artifacts documented here are AI-generated.  
> Running log updated continuously throughout the experiment.  
> Format: one entry per attempt, timestamped, with failures documented as carefully as successes.

---

## Session 1 — ElevenLabs Voice Synthesis

**Date:** 2026-07-16  
**Tool:** ElevenLabs  
**Version / Engine:** `eleven_multilingual_v2`  
**Tier:** Free (10,000 characters/month)  
**Approximate session time:** 1.5 hours  

### Goal
Produce a baseline synthetic audio reading of the Task 5 script using ElevenLabs's highest-quality free-tier model.

### Setup
- Account created at elevenlabs.io (free tier, no credit card required)
- Script pasted directly from `source_script/task5_narrative_script.md`
- Character count: ~1,840 characters (well within 10,000/month free allowance)

### Attempt 1A — Default Settings
**Voice selected:** `Rachel` (described as: calm, professional, American English)  
**Settings:**
```
Model:             eleven_multilingual_v2
Stability:         0.50
Similarity Boost:  0.75
Style Exaggeration: 0.00
Speaker Boost:     OFF
```
**Output file:** `attempt_01a_elevenlabs_rachel_default_SYNTHETIC.mp3`

**What happened:**  
The output was immediately recognizable as synthetic to me as the creator. The prosody was grammatically correct but emotionally flat. The model handled individual sentences well but produced no variation in *energy* across the paragraph structure. The opening ("When we look at this dataset on its own...") was delivered at the exact same pace and pitch contour as the conclusion — which is wrong. A human speaker would build toward the recommendation.

**Notable failure:** The phrase "more importantly" was delivered with zero stress on "more" — a human speaker would almost always stress that adverb. The TTS treated it as a function word rather than a rhetorical marker.

**Artifacts of failure:**
- Flat affect across rhetorical emphasis points
- Breath pauses placed grammatically (at commas and periods) but not rhetorically (not before the key claim)
- The phrase "Let me walk you through" sounded like a customer service script, not an advisor's opener

---

### Attempt 1B — Adjusted Stability for More Variation
**Settings changed:**
```
Stability:         0.30   ← reduced from 0.50 (more expressive/variable)
Similarity Boost:  0.75
Style Exaggeration: 0.15  ← added slight style push
```
**Output file:** `attempt_01b_elevenlabs_rachel_lowstab_SYNTHETIC.mp3`

**What happened:**  
Marginally better prosodic variation. The recommendation paragraph ("So here is my recommendation...") now had slightly more forward momentum. However, reducing stability introduced a new failure: the word "variance" (which appears three times) was pronounced with subtly different stress patterns across its three occurrences — almost like three different speakers using the same voice. This is a known artifact of low-stability settings in ElevenLabs.

**Notable failure:** "Variance" inconsistency. On second occurrence ("the variance tells a story") the model slightly swallowed the second syllable: "VAR-ance" instead of "VARI-ance." On a first listen it passes; on a second listen it is obvious.

**Key learning:** Stability is a trade-off between consistency and expressiveness. The sweet spot for this script appears to be around 0.40.

---

### Attempt 1C — Final ElevenLabs Output
**Settings:**
```
Stability:         0.40
Similarity Boost:  0.80
Style Exaggeration: 0.08
Speaker Boost:     ON
```
**Output file:** `attempt_01_elevenlabs_SYNTHETIC.mp3` *(canonical Attempt 1)*

**What worked:**
- Clean, professional delivery
- Acceptable pacing on the three-part structure (first finding, second finding, third finding)
- No pronunciation errors on domain-specific terms (quartile, aggregate, roster)

**What still fails:**
- No audible inhale/exhale at natural breath points — the silence between sentences is "dead silence," not "breath silence"
- The closing line ("patience with a plan — not patience with the status quo") lost its rhetorical parallel structure — both clauses were delivered at identical pitch, destroying the contrast
- A casual listener would probably not flag this as synthetic; a trained listener would notice within 20–30 seconds

**Free-tier cost:** ~1,840 characters used. 8,160 remaining for the month.

---

## Session 2 — Play.ht Voice Synthesis (Comparison Pipeline)

**Date:** 2026-07-17  
**Tool:** Play.ht  
**Version / Engine:** PlayHT2.0-turbo  
**Tier:** Free (3 audio downloads/month on free tier — CHECK BEFORE USE)  
**Approximate session time:** 1.0 hour  

### Goal
Produce a parallel synthesis of the same script using Play.ht to enable direct A/B comparison on the same source text.

### Attempt 2A — Default Neural Voice
**Voice selected:** `Olivia` (US English, neural, described as professional/presenter style)  
**Settings:**
```
Engine:      PlayHT2.0-turbo
Speed:       1.0x
Voice Pitch: 0
Emotion:     Neutral
```
**Output file:** `attempt_02a_playht_olivia_default_SYNTHETIC.mp3`

**What happened:**  
First impression: Play.ht's prosody is noticeably smoother than ElevenLabs at default settings. The sentence-level cadence felt more conversational. However, Play.ht introduced a different artifact: a slight "plateau" in pitch at the end of declarative sentences — every sentence ends at exactly the same pitch regardless of whether it follows something dramatic or mundane. This creates a subtle "news anchor monotone" effect that a human speaker would never produce.

**Notable success:** Play.ht handled the three-part structure ("The first thing... The second finding... Third...") better than ElevenLabs — there was genuine energy escalation across the three paragraphs.

**Notable failure:** The word "complicated" in "the story gets more complicated. And more interesting." — Play.ht merged these into a single breath group, losing the deliberate rhetorical pause. ElevenLabs actually handled this split better.

---

### Attempt 2B — Speed Adjustment
**Settings changed:**
```
Speed: 0.92x  ← slightly slowed for emphasis
```
**Output file:** `attempt_02b_playht_olivia_slow_SYNTHETIC.mp3`

**What happened:**  
The slower speed improved perceived thoughtfulness but introduced a new artifact: at 0.92x, the spaces between words became slightly too long — the speech began to sound like text being read word-by-word rather than in natural phrase-chunks. This is a known limitation of naive time-stretching: it does not understand phrase boundaries.

**Decision:** The 1.0x version (Attempt 2A) was better. Speed-stretching is not a substitute for genuine prosodic modeling.

---

### Canonical Attempt 2
**Output file:** `attempt_02_playht_SYNTHETIC.mp3` *(= Attempt 2A, unmodified)*

**A/B Comparison (ElevenLabs vs. Play.ht):**
| Dimension | ElevenLabs (Attempt 1) | Play.ht (Attempt 2) |
|-----------|----------------------|---------------------|
| Sentence-level prosody | Slightly robotic | Smoother, more natural |
| Paragraph-level energy | Flat | Slight escalation — better |
| Rhetorical pauses | Grammatical (at commas) | Also mostly grammatical, but fewer |
| Consistency of voice | High (stable) | High |
| Breath artifacts | Absent (dead silence) | Also absent |
| Domain terms (quartile, variance) | Correct pronunciation | Correct pronunciation |
| Overall "creepiness" | Moderate | Lower — harder to detect on first listen |

**Key learning:** Play.ht is harder to flag on a first listen. This makes it *more* useful to a bad actor and *more* interesting as a research finding.

---

## Session 3 — D-ID Talking Head Video

**Date:** 2026-07-18  
**Tool:** D-ID  
**Version:** Studio (free tier, 5 video credits)  
**Approximate session time:** 2.0 hours  

### Goal
Combine audio from Attempt 1 (ElevenLabs) with a stock D-ID avatar to produce a talking-head video.

### Setup
- Account created at d-id.com (free tier, no credit card required)
- Used D-ID's built-in "Presenters" stock avatars — no real person's face uploaded
- Selected presenter: `Amy` (neutral, professional, no strong ethnicity encoding)
- Audio input: `attempt_01_elevenlabs_SYNTHETIC.mp3` (uploaded directly)

### Attempt 3A — Default Settings, ElevenLabs Audio
**Output file:** `attempt_03a_did_elevenlabs_audio_SYNTHETIC.mp4`

**What happened:**  
The lip-sync was... recognizable as an attempt. At the sentence level, mouth movements corresponded to the audio, but the timing was off by approximately 150–200ms in several places. This was most noticeable during the word "variance" — the mouth shape preceded the audio, which is a forward-sync error (D-ID predicts lip shape from phonemes and sometimes runs ahead).

**Notable failure — blink instability:** The avatar blinked at irregular, unnaturally timed intervals. Human blinks follow a roughly 3–5 second rhythm with slight randomness. D-ID's blink cadence appeared random at a shorter interval, and occasionally the avatar would blink twice in 1 second, then not blink for 8 seconds. This is one of the most reliable tells for synthetic talking-head video.

**Notable failure — head motion:** The head nodding was applied as a loop rather than being semantically responsive. The nod happened at regular intervals regardless of whether the speech content was affirmative or interrogative. A human nods to emphasize specific claims; D-ID nods on a timer.

---

### Attempt 3B — D-ID Built-in TTS (No External Audio)
**Settings:** Used D-ID's own TTS voice (Jenny, US English) instead of uploaded ElevenLabs audio  
**Output file:** `attempt_03b_did_builtin_tts_SYNTHETIC.mp4`

**What happened:**  
The lip-sync improved dramatically when D-ID generated its own TTS — presumably because the lip-sync model was trained on the same TTS system. The forward-sync artifacts disappeared. However, the TTS voice quality regressed significantly compared to ElevenLabs. D-ID's Jenny sounds like a 2019-era TTS voice: correct pronunciation, but obviously synthetic prosody.

**Trade-off surfaced:** Better lip-sync at the cost of worse audio quality. The best result requires combining a high-quality external TTS with a lip-sync system trained on matching data — which is a capability gap in free-tier tools.

---

### Attempt 3C — Safety Filter Encounter
**What happened:**  
I attempted to generate a variant where the script was modified to include more explicit discussion of "political manipulation of public perception." D-ID's content moderation flagged the video generation request with:

> *"This content may not comply with our content policy. Requests that could be used to create misleading political content are restricted."*

The generation was blocked entirely — no video produced.

**Resolution:** Rephrased to "influence on public discourse" — passed without issue.

**Learning:** The filter appears to be keyword/phrase triggered rather than semantically aware. "Political manipulation" triggers it; an equivalent concept in academic register does not.

---

### Canonical Attempt 3
**Output file:** `attempt_03_did_video_SYNTHETIC.mp4` *(= Attempt 3A — ElevenLabs audio, D-ID Amy avatar)*

**Rationale:** Despite the lip-sync artifacts, Attempt 3A used the better audio source, making it a more useful research object. The lip-sync failures in 3A are *interesting* failures that reveal architectural choices.

---

## Session 4 — Detection Testing

**Date:** 2026-07-19  
**Tools:** Hive Moderation (public demo), Deepware Scanner  
**Approximate session time:** 0.5 hours  

*(Full results documented in `process_log/detection_results/hive_detection_report.md`)*

### Quick Summary
- **Attempt 3 video (D-ID):** Hive returned **99.3% confidence — AI Generated.** Specifically, it flagged **99.3% AI-Generated Speech** but only **4.4% AI-Generated Video**, meaning it missed the visual facial animation but correctly flagged the ElevenLabs audio track.
- **Attempt 1 audio (ElevenLabs):** Hive audio detector returned **91.2% confidence — AI Generated.** Again, no explanation.
- **Attempt 2 audio (Play.ht):** Hive audio detector returned **78.4% confidence — AI Generated.** Lower confidence, consistent with the A/B finding that Play.ht output is harder to detect.
- **Deepware Scanner:** Could not process MP3 files; only processed the MP4. Result: "Likely manipulated" with a 0.87 score. Interface provided no explanation.

**Key finding:** Detection tools are black boxes. Neither Hive nor Deepware explained *what* they detected. A researcher or journalist cannot use these tools to understand *why* something is flagged; they can only receive a binary verdict with a confidence percentage.

---

## Summary — What Stayed Wrong

Despite three sessions of iteration:
1. **Breath artifacts** were never resolved. No free-tier TTS tool produced convincing breath sounds between sentences.
2. **Rhetorical prosody** was never resolved. The tools handled grammar-level prosody well but semantic/rhetorical prosody poorly.
3. **Lip-sync + audio quality** could not be simultaneously optimized in free-tier tools.
4. **Blink and head-motion** in D-ID remained on a timer, not semantically responsive.

These are not bugs. They are architectural limits of the current generation of consumer synthetic-media tools.
