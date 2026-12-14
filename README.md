# claude-video-generation

A prompt library for generating realistic 4K 3D low-poly explainer videos with Claude Sonnet 4.5 in Tamil.

## Direction

- **Narration style:** Claude Sonnet 4.5 Tamil explainer style
- **Visual style:** Every Joule style
- **Output:** Realistic 4K 3D low-poly scenes
- **Scene length:** 8 seconds per scene
- **Audio:** Clear Tamil voiceover; no background music and no BGM noise
- **Motion:** Realistic, practical, and scientifically credible; no cartoon actions

## Structure

- `workflow.md` - Production workflow from topic to final video
- `prompts/template.md` - Reusable master prompt template
- `prompts/bus-air-brake.md` - Example prompt for an air-brake system on a bus
- `.gitignore` - Excludes local exports and generated assets

## Usage

1. Copy `prompts/template.md`.
2. Replace the topic, mechanics, shot plan, and Tamil narration.
3. Generate one 8-second scene at a time.
4. Keep voiceover timing, camera movement, and on-screen labels consistent across scenes.

