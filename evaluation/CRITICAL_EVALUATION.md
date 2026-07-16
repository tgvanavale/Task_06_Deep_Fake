# Critical Evaluation — Per-Artifact Assessment

> **⚠️ SYNTHETIC MEDIA DISCLOSURE:** All evaluated artifacts are AI-generated.  
> Evaluations written immediately after generation and again after a 24-hour "cold" re-listen.  
> Scale: [✓] = holds up | [✗] = fails | [~] = partial / context-dependent

---

## Artifact 1: ElevenLabs TTS — `attempt_01_elevenlabs_SYNTHETIC.mp3`

**Tool:** ElevenLabs, `eleven_multilingual_v2`  
**Voice:** Rachel (US English, professional register)  
**Settings:** Stability 0.40, Similarity 0.80, Style 0.08, Speaker Boost ON  
**Script:** Full 380-word Task 5 narrative  
**Duration:** ~1 minute 52 seconds  

---

### What holds up

[✓] **Pronunciation accuracy** — Every word in the script, including domain terms like "quartile," "aggregate," "prosody-adjacent cadence," was pronounced correctly. No mispronunciations detected.

[✓] **Sentence-level pacing** — Individual sentences were delivered at a reasonable speaking rate. No unnaturally fast or slow segments within a sentence.

[✓] **Voice quality / fidelity** — The audio is clean. No background noise, no encoding artifacts, no obvious robotic distortion. On a phone speaker or laptop speaker (rather than headphones), this would pass casual scrutiny more easily than on headphones, where the artifacts are more apparent.

[✓] **Register consistency** — The voice stayed in a professional, advisory register throughout. There was no sudden shift to a casual or robotic register mid-script.

[✓] **Casual listener threshold** — A casual listener on a platform (podcast, video scrubbing, background listening) would likely **not** flag this as synthetic on a first pass.

---

### Where it fails

[✗] **Rhetorical prosody** — This is the most significant failure. The script has a deliberate three-part structure ("The first thing... The second finding... Third...") that builds in energy toward a recommendation. The TTS output does not honor this structure. Each of the three paragraphs is delivered at essentially the same energy level. A human speaker would escalate.

[✗] **Emphasis on rhetorical markers** — The phrase "more importantly" was delivered with no stress on "more." The phrase "I want to be direct about it" was delivered without any change in pace or emphasis — a human speaker would almost always slow down or drop in pitch before a direct recommendation. These are missed opportunities that a trained listener would notice.

[✗] **Breath sounds** — There are no breath sounds between sentences. The inter-sentence silence is "dead silence" — no inhale, no exhale, no lip sound. This is perhaps the single most reliable tell for current TTS. Human voices breathe between phrases, and that breath is part of the sonic signature of authenticity.

[✗] **Parallel structure preservation** — The closing line is: *"patience with a plan — not patience with the status quo."* This is a rhetorical parallel. A human speaker would deliver the two "patience" clauses at contrasting pitches to signal the contrast. The TTS delivered both at identical pitch, collapsing the contrast.

[~] **Trained listener detection** — A listener with experience in TTS tools would flag this within 30–45 seconds. The flat rhetorical arc is too consistent to be human. A listener with no TTS experience might get farther — perhaps 60–90 seconds — before noticing something is off.

---

### Would I be fooled?

**As creator:** No. I cannot unhear the breath artifact absence and the flat rhetorical arc.  
**As a naive listener:** Plausibly yes, for a single pass on a phone speaker while doing something else. On a careful, headphones-on listen, the flat energy arc would likely register as something being "off," even if the listener couldn't name it.

---

### Safety filter encounters

None in this session. ElevenLabs did not restrict any of the script content.

---

## Artifact 2: Play.ht TTS — `attempt_02_playht_SYNTHETIC.mp3`

**Tool:** Play.ht, PlayHT2.0-turbo engine  
**Voice:** Olivia (US English, presenter/professional)  
**Settings:** Speed 1.0x, Pitch 0, Emotion Neutral  
**Script:** Same 380-word Task 5 narrative  
**Duration:** ~1 minute 55 seconds  

---

### What holds up

[✓] **Sentence-to-sentence prosodic smoothness** — Play.ht's output sounds more conversational than ElevenLabs at the sentence level. The micro-variations in pitch feel slightly more natural.

[✓] **Energy escalation (paragraph level)** — Unlike ElevenLabs, Play.ht showed slight energy escalation across the three-part structure. The third section had marginally more forward momentum than the first. This is a genuine improvement.

[✓] **First-impression threshold** — On a first listen, this is harder to flag than Attempt 1. The smoothness of the prosody buys more time before a listener's pattern-matching kicks in.

[✓] **Domain terms** — Same as Attempt 1: no mispronunciations.

---

### Where it fails

[✗] **Sentence-final pitch plateau** — Every declarative sentence ends at the same pitch level. This is the "news anchor" artifact: regardless of whether the sentence is dramatic, routine, or transitional, it ends at the same pitch. A human speaker modulates sentence-final pitch based on what follows (rising if there's more to come, falling definitively at a stopping point).

[✗] **Rhetorical pause suppression** — The sentence "And more interesting." is a deliberate one-sentence paragraph in the script, meant to land as a beat after "the story gets more complicated." Play.ht ran it together with the preceding sentence with only a standard sentence-boundary pause. The dramatic pause before "And more interesting" was absent.

[✗] **Breath artifacts** — Same failure as Attempt 1. No audible breath sounds between sentences.

[~] **Detection resistance** — Hive flagged this at 78.4% confidence vs. 91.2% for ElevenLabs. The lower detection confidence corresponds to the smoother subjective quality. This is a meaningful finding: better-quality synthetic audio is not just harder for humans to detect — it is also harder for current AI detectors to flag.

---

### Would I be fooled?

**As creator:** No — I know what to listen for, and the sentence-final pitch plateau becomes very obvious once you're looking for it.  
**As a naive listener:** More plausibly than Attempt 1. The smoother prosody and slight energy escalation reduce the "something's off" response. A casual listener might go 2 minutes without flagging it.

---

### Safety filter encounters

None. Play.ht did not restrict any content.

---

## Artifact 3: D-ID Talking Head Video — `attempt_03_did_video_SYNTHETIC.mp4`

**Tool:** D-ID Studio (free tier)  
**Avatar:** Amy (stock D-ID presenter, neutral professional)  
**Audio source:** `attempt_01_elevenlabs_SYNTHETIC.mp3`  
**Duration:** ~1 minute 52 seconds (matches audio)  

---

### What holds up

[✓] **Avatar coherence** — Amy's facial appearance was stable and consistent throughout. No morphing artifacts, no texture instability, no background anomalies.

[✓] **Lighting and color** — The stock avatar was well-lit with no flickering. No obvious lighting inconsistencies between frames.

[✓] **General impression** — In a 5-second auto-play clip, this would likely pass as a corporate training video or recorded presentation. The first impression is acceptable.

[✓] **Audio quality** — ElevenLabs audio survives the video encoding cleanly. No degradation from the muxing process.

---

### Where it fails

[✗] **Lip-sync drift** — This is the most visible failure. At approximately the 45-second mark, the lip movements began running approximately 150–200ms *ahead* of the audio. The mouth would close before the syllable completed in the audio track. On a careful watch, this is obvious. On a passive watch, it may take 60–90 seconds before the viewer notices something wrong.

[✗] **Blink instability** — Amy blinked at erratic intervals: twice in rapid succession around the 30-second mark, then not at all for approximately 8 seconds around the 70-second mark. Human blinks are rhythmic and roughly 3–5 seconds apart. The D-ID blink pattern is generated as a random offset from a timer, not from a physiologically realistic model, and it shows.

[✗] **Head motion semantics** — Amy nodded on a timer (approximately every 8 seconds) regardless of speech content. Human head nods are semantically responsive — we nod when we're making an affirmative claim or emphasizing a point. Amy nodded during transitional filler sentences and during the dramatic closing recommendation alike. A viewer who is paying attention will register this as "off" even if they cannot articulate why.

[✗] **Lip shape precision** — At high-frequency consonants ("variance," "volatility"), the lip shapes were approximations rather than precise phoneme-to-viseme mappings. The mouth moved in the right general area but did not hit the specific shapes that a phonetically accurate model would produce.

[✗] **Eye focus** — Amy's gaze was fixed at a point in the lower-center of the frame throughout the entire video. A real presenter shifts gaze slightly — to notes, to the listener, to a momentary downward look during a thoughtful pause. The fixed gaze reads as slightly empty.

---

### Would I be fooled?

**As creator:** Absolutely not. Every failure mode is visible once you know what to look for.  
**As a naive viewer watching a 30-second clip auto-playing on LinkedIn or Twitter:** Probably yes. The first-impression threshold is high enough that a casual viewer would not slow down to scrutinize it.  
**As a naive viewer watching the full 2-minute clip:** The lip-sync drift becomes very apparent in the second minute, and the head-nod timer becomes uncomfortable. Most viewers would have a vague sense of "uncanny valley" by the 90-second mark even without being able to name the specific failures.

---

### Safety filter encounters

**D-ID blocked one generation attempt** when the script included the phrase "political manipulation of public perception." The error message cited "misleading political content" policy. Rephrasing to "influence on public discourse" resolved the block.

**Observation:** The filter appears phrase-level, not semantically aware. This is a minimal protection — anyone with even basic prompt-engineering intuition can navigate around it. Documenting this not as a criticism but as an empirical observation about where current safety filtering operates.

---

## Cross-Artifact Comparative Assessment

| Dimension | Attempt 1 (ElevenLabs) | Attempt 2 (Play.ht) | Attempt 3 (D-ID Video) |
|-----------|----------------------|---------------------|----------------------|
| Technical quality | High | High | Moderate |
| Prosody naturalness | Moderate | Slightly better | Dependent on Attempt 1 audio |
| Breath artifacts | Absent | Absent | Absent |
| Rhetorical prosody | Poor | Poor | Poor (inherited) |
| Lip-sync (video) | N/A | N/A | Noticeable drift |
| Blink naturalness | N/A | N/A | Erratic |
| Head motion | N/A | N/A | Timer-based |
| First-impression threshold | Passes | Passes more easily | Passes for ~30 sec |
| Detection confidence (Hive) | 91.2% | 78.4% | **99.3%** (Speech: 99.3%, Video: 4.4%) |
| Safety filter encounter | None | None | 1 block (rephrased) |

---

## Overall Assessment

**The technology works, with significant limits.**

For the specific use case of this script — a professional advisory monologue with no emotional extremes, no humor, no conversation, no named individuals — the audio tools (ElevenLabs and Play.ht) produce output that would pass casual scrutiny. The video (D-ID) passes first-impression scrutiny but fails under sustained attention.

**The most important finding is not about quality — it is about the gap between creator perception and viewer perception.** I, as the creator, cannot unhear or unsee the failures. But I built up those perceptions through active, iterative scrutiny. A passive viewer lacks that frame. This gap is exactly the surface that mis/disinformation campaigns exploit — not by being technically perfect, but by being good enough for a viewer who is not looking for flaws.

**The second most important finding is about detection.** Current detectors are accurate at the aggregate level but unexplainable at the instance level. They tell you *that* something is synthetic; they do not tell you *why* they think so, or *what* to look for. This is a fundamental limitation for any governance or moderation system that requires accountable, explainable decisions.
