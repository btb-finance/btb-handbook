# Video runbook

How BTB videos get made. The code lives in the private BTB video repo; ask the CMO for access.

## The setup

- **Two kinds of video since 19 December 2026:**
  - **Product videos** are narrated screen recordings of our own live site (the first: funding rate arbitrage on /funding; then pools, intel, scanners, RWA). A script drives a real browser frame by frame at 1080p, with a drawn cursor, highlight rings, captions and an end card, timed to an ElevenLabs voice (Aishwarya). Code and settings: `screen/` in the video repo.
  - **Story and meme videos** stay in Remotion (videos written in React code), as below.
- Never record or screenshot other companies' apps.
- **Style:** storybook. Cream paper texture, drawn scenes (hills, sun, clouds, night sky), handwritten titles, confetti, 60 fps. The BTB logo is the mascot, with eyes above the BB mark.
- **Voice:** Kokoro text to speech, voice `af_heart`. Music and sound are made in code, so nothing needs a license. Voice sits about 13 dB above the music; loudness normalised to −16 LUFS.
- **Rendered files** go to the team drive, never into git.

## Steps

1. **Script.** Write the narration in the repo's script file, one line per scene. Spell tickers as spoken ("Ethereum", "U S D C").
2. **Scenes.** Build or reuse scenes. Keep each line's timing inside its scene.
3. **Numbers.** Every number on screen comes from the app today; note the source page in the script.
4. **Render** at 60 fps.
5. **Check** (all must pass):
   - No blank or flickering frames (run the repo's frame check script).
   - Every word sounds right; add a pronunciation override for any word that does not.
   - Length: 45 to 90 seconds for X.
   - Captions on.
   - The required risk line where a number appears (see [brand voice](../knowledge/brand-voice.md)).
6. **Approve.** The CMO watches it end to end.
7. **Post** and log it in the [post log](../templates/post-log.csv).

## Lessons already learned

- SVG filters and fading whole groups made Chrome drop frames during renders: fade shape by shape, use a pre-made paper texture image.
- Save every script, so next week's video improves on this one instead of starting over.

[Back to the handbook](../README.md)
