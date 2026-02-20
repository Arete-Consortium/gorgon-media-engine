# Architecture

## Pipeline Stages

Every video passes through 6 stages. Each stage is a Forge workflow step with its own budget, quality gate, and retry logic.

### 1. Discovery / Research
- Source material varies by channel (folklore databases, EVE wiki, philosophy texts)
- Claude API extracts key narratives, themes, and quotes
- Output: structured topic brief (JSON)

### 2. Script Generation
- Claude API generates narration script from topic brief
- Two-voice option for Story Fire (narrator + character dialogue)
- Quality gate: minimum length, coherence check, cultural sensitivity review
- Output: timestamped script with voice assignments

### 3. Voice Generation
- Piper TTS with channel-specific voice profiles
- Per-language voice model selection
- Output: WAV audio segments

### 4. Video Composition
- FFmpeg assembles visuals + audio + transitions
- Channel-specific visual treatment (color grading, overlay style)
- Culture-appropriate imagery selection
- Output: MP4 video file

### 5. Caption Generation
- Whisper transcription of final audio
- SRT/VTT subtitle generation
- Multi-language subtitle overlay
- Output: captioned video + subtitle files

### 6. Publishing
- YouTube Data API v3 upload
- Channel-specific metadata (title templates, tags, descriptions)
- Scheduled publishing (optimal time per timezone)
- Thumbnail generation
- Output: published video URL + analytics tracking ID

## Fault Tolerance

- Each stage checkpoints to disk (Forge SQLite WAL)
- Failed stages retry 3x with exponential backoff
- Partial pipeline runs resume from last checkpoint
- Token budget enforcement prevents runaway API costs

## File Structure

```
gorgon-media-engine/
├── channels/
│   ├── story_fire/       # Channel-specific configs and templates
│   ├── new_eden/
│   └── holmes_wisdom/
├── pipeline/
│   ├── discovery.py      # Stage 1: research and topic extraction
│   ├── scriptgen.py      # Stage 2: narration script generation
│   ├── voicegen.py       # Stage 3: TTS audio generation
│   ├── videocomp.py      # Stage 4: FFmpeg video assembly
│   ├── captions.py       # Stage 5: Whisper transcription
│   └── publish.py        # Stage 6: YouTube upload
├── workflows/
│   └── *.yaml            # Forge workflow definitions per channel
├── models/
│   └── *.py              # Pydantic models for pipeline data
└── config/
    └── voices.yaml       # Voice model mapping per language
```
