# SAGA: Script-to-Audio-Generation-Agent

*Tanish Sahu, Gautham Das, Shubham Sharma, Nishant Singh, Mudit Batra, Shrikant Venkataramani, Vasu Sharma*

**Pocket FM**

> This repository accompanies the paper **"SAGA: Script-to-Audio-Generation-Agent"** and hosts the audio demos and evaluation material referenced therein.

---

## 🎧 Audio Demos

**Demo Video:**

👉 **[[SAGA Tool Demo](https://drive.google.com/drive/folders/1koVvTT2N-gqDN7z9PEmyDyRRDP-lS4yK)]**


**Listen to the SAGA-mastered vs. human-mastered samples here:**

👉 **[[SAGA Audios](https://drive.google.com/drive/folders/1QsQFsWKpQGwSLchmC2yfGcwXMCR-_Pvx)]**

The evaluated audios range in duration from **5 to 15 minutes** (average ~8 min) and span multiple aesthetic and production dimensions.

---

## Abstract

Producing high-quality audio dramas requires herculean efforts and hours of intensive labor across analysis, generation, alignment, and mixing. This makes the process tedious for professional sound engineers and prohibitively difficult for novice creators. While a few recent automated approaches address high-level planning and speech generation, the low-level layering, placement, and mixing of background music (BGM) and sound effects (SFX) remain largely unaddressed within such end-to-end pipelines.

To bridge this gap, we present **SAGA (Script-to-Audio-Generation-Agent)**, a novel three-stage agentic framework that automates an expert sound engineer's workflow end to end — from script understanding to a final mastered episode. SAGA matches the quality of a human-in-the-loop workflow in objective evaluation scores while reducing production time from several hours to a few minutes, making it an effective tool for both expert and novice creators.

---

## Overview

SAGA turns a script into a mixed audio drama in three stages. It uses words in the script as timing cues. Once the dialogue is generated, those words tell SAGA where to place sounds in the episode.

| Stage | What SAGA does | Output |
|---|---|---|
| **A · Plan the scene** | Casts voices, marks speaker turns and emotions, and chooses words to cue music and effects. It also scores how the scene’s intensity changes on a 0–10 scale. | An annotated script and a sound plan. |
| **B · Generate and align** | Generates dialogue, music, ambience, and effects. It locates the cue words in the rendered speech to give each sound a start time. | Separate tracks aligned on one episode timeline. |
| **C · Mix and master** | Balances the tracks around the dialogue and adjusts music and ambience levels as the scene’s intensity changes. | A 48 kHz, 24-bit stereo episode mastered to −16 LUFS with a −1.5 dBTP peak ceiling. |

**Follow one cue.** Suppose the script reads “I heard a knock.” The diagram shows how the sound effect lands on *knock*, even if the actor pauses before the word.

```mermaid
flowchart TD
    cue["A · Mark the word 'knock' as a cue"]
    cue --> voice["B · Render the line and locate 'knock'"]
    cue --> effect["B · Generate the knock sound"]
    voice --> timing["Place the effect at the word’s timestamp"]
    effect --> timing
    timing --> mix["C · Balance the knock with the voice and music"]
```

---

## Key Contributions

- **From script to stereo master.** SAGA brings casting, dialogue synthesis, sound design, and mixing into one workflow. A writer can start with a script and produce a finished episode without manually assembling the tracks.
- **Sound cues tied to dialogue.** SAGA marks cue words before generating speech, then uses their timestamps in the spoken performance to place music and effects. This lets the timing follow the actor’s delivery.
- **Music that follows the scene.** SAGA uses changes in dramatic intensity to shape music and ambience levels. It adjusts the music against the loudness of the voice near scripted peaks.

---

## Evaluation

SAGA produced an episode in about **18 minutes**, compared with **11 hours** for the human team. Automated scores favored SAGA on three of four measures. In a separate listening study, professional sound engineers rated the human mixes higher on all seven dimensions. The [paper (PDF)](./SAGA_Script_to_Audio_Generation.pdf) reports the full comparison.

### Production time per episode

Creating the audio layers accounted for the largest time saving. The human team spent about eight hours generating and treating voices and selecting sounds and music. SAGA generated the layers in about 12 minutes.

| Production stage | Human team | SAGA |
|---|---:|---:|
| Script analysis | 2 h | 5 min |
| Audio layer creation | 8 h | 12 min |
| Layering, mixing, and mastering | 1 h | 1 min |
| **Total per episode** | **~11 h** | **~18 min** |

### Automated audio scores

Meta Audiobox-Aesthetics scored 35 episodes per workflow on a 1–10 scale. SAGA scored higher on **content enjoyment**, **production quality**, and **production complexity**, and matched human masters on **content usefulness**. The largest difference was **0.99 points for production complexity**. Across episodes, SAGA’s scores had roughly half the standard deviation of the human masters’ scores on each measure.

### Professional listening study

Sound engineers gave human masters their largest advantage on **sound-effect quality** (2.28 points) and their smallest on **audio levels** (1.12 points). Each entry below gives the mean rating ± the margin of its 95% confidence interval.

| Listening dimension | Human masters | SAGA |
|---|---:|---:|
| Overall audio quality | 7.48 ± 0.21 | 5.56 ± 0.24 |
| Music quality | 6.90 ± 0.27 | 5.38 ± 0.29 |
| Fit between music and scene mood | 6.66 ± 0.36 | 5.22 ± 0.32 |
| Sound-effect quality | 6.86 ± 0.32 | 4.58 ± 0.23 |
| Sound-effect timing | 7.28 ± 0.24 | 5.78 ± 0.36 |
| Mix balance | 6.92 ± 0.25 | 5.40 ± 0.25 |
| Audio levels | 7.24 ± 0.26 | 6.12 ± 0.26 |

---

## Models & Tools Used

- **LLM script analysis** — Gemini 3.8 Flash, Claude Opus 5.5
- **Text-to-Speech** — ElevenLabs (Eleven v3)
- **Text-to-Audio (SFX & BGM)** — Stable Audio 3
- **Loudness / metering** — pyloudnorm, EBU R128
- **Aesthetic evaluation** — Meta Audiobox-Aesthetics
---

## Contact

For questions about the paper or demos, email [Shubham Sharma](mailto:shubham.s@pocketfm.com) or [Tanish Sahu](mailto:tanishsahu512@gmail.com).
