# Gorgon Media Engine — Autonomous AI Content System

Fully automated content production pipeline that generates, narrates, edits, and publishes video content across multiple channels and languages. No human in the loop after configuration.

**3 channels x 8 languages = ~480 videos/month**

## How It Works

```
Research → Script → Voice → Video → Captions → Publish
   |         |        |       |         |          |
 Claude    Claude    TTS   FFmpeg    Whisper   YouTube API
   API      API     Piper  compose   transcribe  upload
```

The pipeline runs on [Animus Forge](https://github.com/AreteDriver/animus) orchestration — YAML workflow definitions with token budgets, quality gates, and checkpoint recovery.

## Channels

| Channel | Content | Audience | Tone |
|---------|---------|----------|------|
| **Story Fire** | World folklore, mythology, oral traditions | History/culture enthusiasts | Warm, campfire storytelling |
| **New Eden Whispers** | EVE Online lore and player history | EVE community, sci-fi fans | Atmospheric, reverent |
| **Holmes Wisdom** | Philosophy, stoic wisdom, spiritual insight | Self-improvement seekers | Calm, authoritative |

Each channel produces ~20 videos/month per language (English, Spanish, French, German, Portuguese, Japanese, Hindi, Arabic).

## Architecture

```
┌──────────────────────────────────────────┐
│           Animus Forge Engine            │
│     (workflows, budgets, scheduling)     │
├──────────────────────────────────────────┤
│  Discovery  │  Script Gen  │  Voice Gen  │
│  (research) │  (Claude AI) │  (Piper TTS)│
├──────────────────────────────────────────┤
│  Video      │  Captions    │  Publishing │
│  (FFmpeg)   │  (Whisper)   │  (YT API)   │
└──────────────────────────────────────────┘
```

## Revenue Model

YouTube AdSense + channel memberships. This is a content business, not a SaaS product.

## Status

**Active Development**

Next milestone: Story Fire channel MVP — English-only pipeline end-to-end.

## Tech Stack

- **Orchestration:** Animus Forge (Python)
- **Content Generation:** Claude API (Anthropic)
- **Voice:** Piper TTS
- **Video:** FFmpeg
- **Captions:** Whisper
- **Publishing:** YouTube Data API v3
- **Scheduling:** Cron + Forge workflow triggers

## Related

- [Animus](https://github.com/AreteDriver/animus) — Engine stack powering the pipeline
- [Marketing Engine](https://github.com/AreteDriver/marketing-engine) — Channel pipeline implementations

## License

MIT
