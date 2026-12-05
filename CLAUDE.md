# Kids Cartoon Channel (Remotion)

Original cartoon videos for kids aged 2–7 (India; Hindi/English/Hinglish). The owner records no voice or video:
an episode script goes in, an MP4 comes out. Strategy and content rules are in `docs/PLAYBOOK.md`. Read it ONLY
when asked about ideas, titles, thumbnails, growth or monetization.

## Commands
- `npm run dev` opens Studio (live preview)
- `npx remotion still src/index.ts Episode out/test.png --frame=120` checks one frame (use this to test, NOT a full render)
- `npm run voice -- episodes/<file>.json` creates TTS audio and writes `audio` + `durationSec` into the JSON
- `npm run episode -- episodes/<file>.json` runs voice → render 16:9 → render 9:16 Short → `out/`

## Structure
```
episodes/        one JSON per episode (the ONLY thing that changes per episode)
src/characters/  one SVG React component per character, shared <CharacterBase> handles animations
src/backgrounds/ one component per background
src/scenes/      Title, DialogueScene, Song, Quiz, EndCard
src/lib/         timing.ts, types.ts, theme.ts (colours, fonts)
scripts/         tts.mjs, episode.mjs
public/audio/    generated audio. Never read these files
```

## Episode JSON
```json
{ "title": "", "lang": "hi|en", "format": "story|song|learning|quiz", "lesson": "",
  "scenes": [{ "bg": "park", "chars": [{"id":"gappu","x":0.3}],
    "lines": [{ "who": "gappu", "text": "", "emotion": "happy", "audio": "", "durationSec": 0 }] }] }
```
Line duration = `durationSec`, otherwise words/2.3 + 0.6s (min 1.8s). Total length is computed in `calculateMetadata`.

## Characters (original, never resemble famous characters)
- **Gappu**: blue baby elephant, kind and clumsy (main character)
- **Chiku**: yellow sparrow, curious and asks "kyun?"
- **Bhaiya**: host/narrator, the owner's cartoon avatar (ref: `avatar-reference.jpg`): young Indian man, short dark hair,
  thin moustache, light stubble, warm smile, beige vertical-striped shirt with rolled sleeves, navy trousers
- All characters share: idle bounce, blink, mouth sync while speaking, entrance, emotions (happy/sad/surprised)
- One fixed TTS voice per character (IDs in `.env`)

## Working rules (save tokens)
- New episode = write a new JSON only. Do not touch `src/` unless asked.
- Edit files in place with small diffs. Never rewrite whole files or re-read files already read in this session.
- Do not read `node_modules/`, `out/`, `public/audio/`, lock files.
- Reuse existing components. Add a new one only when a feature truly needs it.
- Ask before adding any npm dependency.
- Keep replies short: what changed + how to see it. No code explanations unless asked.
- Test with `remotion still`, not full renders.

## Quality rules (every episode)
- Hook in the first 5 seconds (character + problem/question), no long intros
- One clear lesson or skill per episode. Simple words, short sentences, a repeated catchphrase
- Slow pacing, big readable subtitles, bright colours, no scary or violent content
- 3–6 min long-form; a 30–55s vertical Short from the best moment
- Everything original: stories, lyrics, characters. No copyrighted music or rhymes.