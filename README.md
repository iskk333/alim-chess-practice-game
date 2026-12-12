# Alim’s Chess Castle

A separate React + Vite game for Alim to practice how all six chess pieces move and capture. Choose Move, Capture, or Surprise. There is no timer.

## Play

The published game runs at https://iskk333.github.io/alim-chess-practice-game/ without keeping the Mac on. Optional voice can be switched on before or during play. All 60 question, hint and feedback lines are pre-generated with Kokoro `af_heart` and loaded before a voiced session. No speech model runs on the player’s device. Piece images are included locally.

## Source and development

The GitHub repository contains the ready-to-play website and `alim-chess-source.zip`, which includes the full editable source, audio, artwork and generation scripts. Extract the archive, then run:

```sh
npm ci
npm run dev
```

Vite listens on the home network, normally port 5173. Keep the Mac awake for local play. For a production build use `npm run build`; publish the contents of `dist`.

To regenerate audio, run `node scripts/generate-voice.mjs` (Kokoro and ffmpeg required). The generation model downloads only on the developer’s machine. Pre-generated recordings are already included, so this is not needed to play or build.

## Scope and credits

This is a piece-movement exercise, not a full chess rules engine: king safety, castling and en passant are not evaluated. Original practice positions and game behavior are retained.

Chess piece images are from Chess.com’s `ejgfv` set and remain their property. Kokoro uses the Apache 2.0 license included with the audio. No original books, credentials or personal documents are included.
