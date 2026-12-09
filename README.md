# Verticapi (vertical + captions!)

Turn any video into a vertical 1080×1920 clip with auto captions. All via browser.

**Check it out**: https://makhana-lily.github.io/verticapi/

features:
- blurred background or full-frame crops
- pick your own anchor / focus area or use the face tracker (may be buggy!)
- auto captions w/ word timing, review + fix them before rendering
- variety of starter fonts (or add your own)
- exports an mp4 + .srt

works best in chrome.

tools used:
- [Mediabunny](https://mediabunny.dev) for reading + writing video
- [Transformers.js](https://github.com/huggingface/transformers.js) running Whisper for captions
- [MediaPipe](https://developers.google.com/mediapipe) for face + person detection
- fonts: Ranade (Indian Type Foundry, via Fontshare), Titan One (SIL Open Font License)

by Makhana
