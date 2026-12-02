# This is the "Ryko method" and is in contrast to the standard guides recommendations.

Short 8 minute Video discussing use of this is here - [https://www.youtube.com/watch?v=HqZvZZp_zTA](https://www.youtube.com/watch?v=HqZvZZp_zTA)

In the MiniMax H3 community, **Ryko** (`ryko2467`) is one of the most prolific practitioners when it comes to prompt engineering, A/B testing, and workflow optimization. While he initially adhered strictly to MiniMax's official prompt style guide, extensive hands-on testing led him to evolve a **pragmatic, streamlined prompting philosophy** that cuts out unnecessary token bloat and focuses on how H3's text encoder actually behaves.

Below is a complete breakdown of Ryko’s prompting methodology, what he does, and how he constructs prompts. Give it to your LLM when constructing prompts along with the Minimax Official Guide and ask it to complete it using the "Ryko Method".

---

### 1. Core Philosophy: How H3's Text Encoder Behaves

- **The Text Encoder is Positive and Literal**: H3's text encoder is positive-natural-language driven and distilled. Because negative prompts are fully rejected by the model architecture, telling it what *not* to do (e.g., *"no cuts"*, *"don't move the camera"*, or *"no raindrops"*) fails—the LLM focuses on those noun/verb tokens and will often generate the exact thing you tried to exclude. Always use direct, positive language telling the model what you **WANT** to see.

- **Token Priority & "Token Dilution"**: H3 prioritizes large, dense groups of tokens. If you write a long paragraph describing a character and add a short sentence like *"they get wet in the rain"*, the model prioritizes the massive character description block and discards the rain effect so it doesn't conceal character details.

- **Concise & Streamlined Over "Bloated"**: Prompts that are direct and concise win far more consistently than super-detailed ones. Over-describing every micro-detail causes the model to either miss key instructions or over-produce artifacts trying to satisfy every token.

- **Defying the Style Guide's Summary Block**: Ryko intentionally **strips out the official `summary` / `summary_description` block** (keeping only basic task labels) because repeating descriptions across multiple blocks creates token redundancy and attention dilution.

---

### 2. How Ryko Uses LLMs for Prompting (and How NOT To)

- **Avoid LLM Prompt "Drafting"**: Ryko strongly warns against letting LLMs (like ChatGPT or Grok) write H3 prompts from scratch. They tend to produce "bloated token noodles" filled with fluff that confuse the model or violate H3 syntax.

- **Proper LLM Role (Course Correction & Formatting)**: 
  1. Use LLMs to **evaluate and course-correct failed runs**: *"The video didn't look like I expected because X happened. What's a better natural language way to describe X?"*.
  2. Use LLMs to clean up or reformat human ideas into structured tags.
  3. (In testing rewriters, Ryko noted that **Kimi** produced the least bloated, most style-guide-adherent outputs).

---

### 3. Syntax, Tagging, and Prompt Structure

- **Flexible Tag Syntax (`@subject1` vs `<Subject 1>`)**: Ryko proved that strict `<Subject 1>` brackets are not hard-coded. Using `@subject1` / `@picture1` or even **actual character names** works just as well, reduces typos, and makes prompts much easier for humans to track.

- **Block Boundaries**: Keep `subject_definitions`, `retention_analysis`, and `detailed_description` distinct. Combine visual appearance, facial likeness, and voice references in clean, unified sentences within `subject_definitions`:
  ```text
  @subject1 is the woman with short wavy dark-purple hair, large blue eyes, and fair skin as depicted in @picture2; her voice sounds like @audio1.
  ```
  
- **Dialogue Placement**: Place spoken dialogue strings directly after `[Shot n]` tags or cut timestamps (e.g., `At 00:04.000, ...`). Placing dialogue early in the shot description dramatically improves lip-sync and timing adherence.

- **Speaker Order `(S#)`**: The `(S1)`, `(S2)` tags in `subject_definitions` define the **chronological order of who speaks first in the scene**, not the subject index.

---

### 4. Solving Voice References & Character "Babbling"

Audio/voice references are one of H3's most sensitive features; providing an audio reference file often causes characters to "babble" (speak gibberish or move their mouths during silent moments). Ryko developed two primary solutions:

1. **Omit Audio Reference Files for Pure Dialogue**: For simple dialogue, omit audio reference files entirely and describe the vocal timbre in natural language (e.g., *"@subject1 speaks in a light, British accent, saying <d>...</d>"*). This eliminated babbling in ~75% of test runs.
2. **The 2-Pass Denoising Workflow**: If using a voice reference file:
   * **Pass 1 (Steps 1–4):** Run the first 4 denoising steps *without* the audio reference to lock in physical video form.
   * **Pass 2 (Steps 5–8):** Pass the denoised latent to a second sampler stage where the audio reference and voice conditioning are attached.
3. **Transcribe Everything**: Transcribing spoken dialogue inside `<d>...</d>` tags or quotes yields near-100% lip-sync success.

---

### 5. Action, Camera Motion, and Timestamps

- **Action Choreography**: Avoid generic prompts like *"character A fights character B, 8K, masterpiece"*. Describe concrete physical actions and harmonize movements to visual cues.

- **Timestamps vs. Natural Flow**: Hard timestamps (`At 00:05.000...`) work well for camera cuts, but forcing tight timestamps on complex physical actions can cause motion glitches if the model cannot complete the action in the allocated seconds. Allow buffer time for actions and speech to finish naturally.

---

### Generic example prompt of Ryko's

```
@subject1 is the woman with short wavy dark-purple hair, large blue eyes, fair skin with a soft blush, small nose as depicted in @picture2; her voice sounds like @audio1. 
@subject2 is the woman wearing the blue sleeveless top, carrying a purple shoulder bag as depicted in @picture1; her voice sounds like @audio2. 
@subject3 is the cafe interior as depicted in @picture1. 

The target video is a 12fps hand-drawn manhwa-style video that opens with @subject3. Produce the room tone of a quiet cafe throughout the clip. 

[Shot 1] Wide shot of the cafe: the wooden counter, the stool, the iced amber drink, the brick wall, and the yellow window. @subject1 sits behind the counter. She closes her eyes. She raises one hand and fans herself in short waves beside her cheek. @subject1 says <d>I should stop. Somebody might think I'm jealous or something.</d> @subject1 laughs, a short light laugh, still fanning, eyes closed. 
At 00:04.000, same camera framing, @subject2 walks into the frame from the left. @subject2 stops in front of the counter, facing @subject1. @subject2 says <d>Is something wrong?</d>  @subject1 opens her eyes. She lowers her fanning arm down to her side, her attention on @subject2.
```