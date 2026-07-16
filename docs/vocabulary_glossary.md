# Synthetic Media Failure Mode Vocabulary

> A working glossary developed during Task 6 experiments.  
> Terms defined operationally — from direct observation — rather than from textbook definitions.  
> Where academic usage differs from operational usage, both are noted.

---

## Audio / TTS Failures

### Prosody
**Broad definition:** The patterns of stress, rhythm, intonation, and timing in speech.  
**In TTS systems:** The aspect of speech most difficult to replicate correctly. Modern neural TTS handles *grammatical prosody* (sentence-level pitch curves, clause-final falls) reasonably well but struggles with *rhetorical prosody* (the emphasis patterns that reflect a speaker's intent and emotional state).

**Subtypes observed:**

#### Grammatical Prosody
The pitch and timing patterns that map to grammatical structure (questions rise, statements fall, clauses have boundary cues). Current TTS models handle this adequately at the sentence level.

#### Rhetorical Prosody
The pitch, pace, and energy variations that reflect *intent and emphasis* beyond grammatical structure. Examples: slowing down before a key claim, stressing a rhetorical marker ("more importantly"), escalating energy across a three-part structure. Current TTS models handle this poorly.

**Practical observation:** If a synthesized voice sounds "correct but flat," the failure is usually rhetorical prosody rather than grammatical prosody.

---

### Breath Artifacts
**What this means:** The absence of audible breath sounds between phrases and sentences in TTS output.  
**Why it matters:** Human voices breathe. The inter-sentence silence in real speech includes faint inhale sounds, lip releases, and breath noise. In TTS, the silence between sentences is "dead silence" — no signal at all. This is one of the most reliable tells for synthetic audio.

**Related concept:** *Breath placement* in theatrical and broadcast voice coaching — the deliberate use of breath for pacing and emotional effect. TTS systems do not model this at all.

---

### Flat Affect
**What this means:** A consistent, unchanging emotional register across varied content. The synthesized voice sounds the same during a dramatic recommendation as during a transitional filler sentence.  
**Cause:** TTS models are trained on read speech, which tends toward consistency. Expressive natural speech varies affect across utterances in ways that are difficult to represent in training data.

**Related term:** *Monotone* — but flat affect is broader than monotone (same pitch). A voice can have pitch variation but still have flat affect if the emotional register does not vary.

---

### Parallel Structure Collapse
**What this means:** Failure to honor rhetorical parallelism in the prosody. In the script: *"patience with a plan — not patience with the status quo."* A human speaker would contrast the two "patience" clauses prosodically. TTS delivers both at identical pitch, collapsing the intended contrast.

**Why it matters:** Rhetorical parallelism is a fundamental structure of persuasive speech. When it collapses in synthesized audio, the speech sounds correct but unconvincing — it lacks the prosodic architecture that gives rhetoric its force.

---

### Phoneme Consistency Failure
**What this means:** The same word pronounced with subtly different stress patterns across its occurrences in the same clip.  
**Cause:** Low-stability settings in some TTS engines (notably ElevenLabs) introduce controlled randomness to prevent robotic consistency. At low settings, this randomness can be excessive, causing the same word to be rendered differently on each occurrence.

**Practical observation:** Words with three or more syllables ("variance," "aggregate," "trajectory") are most susceptible because they have multiple possible stress patterns.

---

### Sentence-Final Pitch Plateau
**What this means:** Every declarative sentence ends at the same pitch level, regardless of its position in the discourse structure. Observed strongly in Play.ht output.  
**Why it matters:** In natural speech, sentence-final pitch encodes discourse structure: a falling tone at the end of a major section, a level or slightly rising tone when more is coming. When all sentences plateau at the same pitch, the discourse loses its hierarchical structure — everything sounds equally important.

**Related term:** *Intonation unit* — a unit of speech bounded by breath and pitch reset. TTS systems reset pitch at each sentence boundary but do not model the larger-scale pitch structure across intonation units.

---

## Video / Talking-Head Failures

### Uncanny Valley
**Origin:** Masahiro Mori (1970) — the hypothesis that artificial human representations become increasingly unsettling as they approach (but do not reach) human realism.  
**In talking-head video:** The specific cluster of cues that triggers discomfort in synthetic talking-head video: wrong blink timing, fixed gaze, regular head motion, lip-sync imprecision. No single cue is necessarily disqualifying, but the accumulation of imprecision across multiple channels produces the valley effect.

---

### Lip-Sync Drift
**What this means:** The progressive temporal misalignment between mouth movements and audio in talking-head video.  
**Cause:** Lip-sync models predict viseme (mouth shape) sequences from phoneme sequences. If the prediction runs on a slightly different clock than the audio playback, the misalignment grows over time.  
**Directionality:** Can be *forward drift* (mouth moves ahead of audio) or *backward drift* (mouth lags behind audio). D-ID exhibited forward drift in Attempt 3 — the mouth shapes preceded the corresponding audio by approximately 150–200ms.

**Practical observation:** Lip-sync drift is often absent or minimal in the first 10–20 seconds of a clip (within the sync-lock window) and accumulates in the following 30–90 seconds.

---

### Blink Instability
**What this means:** Irregular or non-physiological blink timing in synthetic video.  
**Normal human blink rate:** Approximately 12–17 blinks per minute (3–5 second intervals) with Gaussian randomness.  
**Observed in D-ID:** Blinks at irregular intervals including double-blinks within 1 second and gaps of 8+ seconds without blinking. The distribution does not match human physiological data.

**Why it matters:** Blink timing is processed unconsciously by human viewers. Irregular blinking registers as "something's wrong" before the viewer can articulate what they're seeing. This makes it a particularly effective detection cue for trained observers and a particularly insidious artifact for naive viewers who feel discomfort without knowing why.

---

### Temporal Instability
**What this means:** Frame-to-frame inconsistencies in synthetic video — subtle changes in facial geometry, texture, or background that would not occur in real footage.  
**Cause:** Frame-level generative models (GANs, diffusion models) operate on individual frames or short windows. Without strong temporal consistency enforcement, small inconsistencies accumulate.  
**Observation in D-ID:** Not strongly observed in Amy avatar, which is a pre-rendered asset rather than a dynamically generated face. The temporal instability failure mode is more common in face-swap deepfakes than in talking-head avatars.

---

### Head Motion Periodicity
**What this means:** Head nods or tilts that occur on a timer rather than semantically responsive to speech content.  
**Observed in D-ID:** Head nods every ~8 seconds, regardless of whether the speech content was affirmative, transitional, or emphatic.  
**Why it matters:** Human head nods are semantically responsive — we nod to affirm our own claims, to signal agreement with an implied interlocutor, to punctuate emphasis. Timer-based nods do not encode this semantics, and viewers who are paying attention will notice that the nods do not "match" the speech.

---

### Eye Gaze Fixity
**What this means:** The avatar's gaze remains fixed at a single point throughout the video, with no natural gaze shifts.  
**Natural behavior:** Real speakers shift gaze slightly — downward during a thoughtful pause, slightly off-camera when recalling, directly at the lens during a direct statement. Fixed gaze reads as either staring (aggressive) or empty (uncanny).

---

### Lip Shape Precision Failure
**What this means:** Mouth shapes that approximate but do not precisely match the phonemes being spoken.  
**Technical cause:** The mapping from phonemes to visemes (visual mouth shapes) is not perfectly invertible. Lip-sync models learn an approximation that works at low resolution but breaks at high resolution or on phonemes with distinctive but small lip shapes (bilabial stops like /p/, /b/; labiodental fricatives like /f/, /v/).

---

## Detection / Provenance Terms

### Confidence Score
**What this means:** A probabilistic output from a detection classifier expressing how strongly the model believes the artifact is synthetic.  
**Limitation:** A confidence score is not an explanation. It tells you the model's belief but not the evidence behind it.

---

### False Negative Rate
**What this means:** The fraction of synthetic artifacts that a detector fails to flag. The current detection ecosystem appears to have meaningful false negative rates, especially for higher-quality synthesis pipelines (as illustrated by Play.ht's lower Hive confidence score).

---

### Content Credentials / C2PA
**What this means:** A standard (Coalition for Content Provenance and Authenticity) for embedding cryptographically signed metadata in media files, recording the tool, date, and identity of the creator.  
**Current status:** Neither ElevenLabs nor D-ID free tiers embed C2PA metadata. The standard exists but is not yet widely deployed in consumer synthetic-media tools.

---

### Spectral Artifacts
**What this means:** Anomalies in the frequency spectrum of audio that are characteristic of synthesis rather than recording. TTS systems may leave distinctive spectral fingerprints from their vocoder or neural decoder architectures.  
**Relevance:** Audio detectors likely use spectral analysis as one input signal, though they do not disclose their methods.

---

### Watermark (Invisible / Perceptual)
**What this means:** A hidden signal embedded in an audio or video file by the generating tool, intended to survive re-encoding and allow later identification as synthetic.  
**Survival:** Perceptual watermarks are designed to survive common transformations (re-encoding, pitch shift, time-stretch) but may not survive screen recording, which bypasses the digital file entirely and re-records the acoustic or visual signal from scratch.

---

*Vocabulary developed: 2026-07-16 to 2026-07-19. Based on direct observation during Task 6 experiments.*
