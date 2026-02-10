---
name: suno-browser-songmaking-generic
description: Browser-based song creation with Suno (suno.ai). Use when a user asks to make a new song in Suno, automate the Suno UI, or generate tracks with Custom mode, optional personas, lyrics, and style tags.
---

# Suno Browser Songmaking (Generic)

## Overview
Create songs in Suno via browser automation: collect a brief, generate lyrics, set Custom mode and optional Persona, then produce and share tracks.

## Workflow

### 1) Get a song brief
Collect or confirm:
- Theme/story
- Genre + reference artists
- Mood/energy
- Tempo/length
- Vocal type (female/male/duet) and era (alt‑metal, synth‑pop, etc.)
- Any do‑not‑include constraints

If missing, propose 2–3 options and ask for a quick pick.

### 2) Generate lyrics
If needed, draft:
- Title
- Structured lyrics (verse/chorus/bridge)
- Style tags (comma‑separated)

### 3) Open Suno in browser
Prefer Chrome relay if the user is already logged in. Otherwise use the isolated OpenClaw browser and ask for login if needed.

### 4) Create in Suno
- Switch to **Custom** mode.
- Set **Persona** only if the user requested one (otherwise skip).
- Paste lyrics and style tags.
- Generate and wait for completion.

### 5) Review + iterate
Preview, capture the best output, and iterate once if needed (tweak lyrics, style tags, or mood).

### 6) Deliver
Provide the Suno link(s) and any download/share artifacts available.

## References
- See `references/suno-workflow.md` for UI-specific steps and browser notes.
