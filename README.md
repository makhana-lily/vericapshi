# Vericapshi (vertical + captions!) 

Turn any video into a vertical 1080×1920 clip with auto captions, all in your browser!

**Check it out here!**--> https://makhana-lily.github.io/vericapshi/

features:
- blurred background or full-frame crops
- pick your own anchor / focus area or use the face tracker (may be buggy!)
- auto captions w/ word timing, review + fix them before rendering
- variety of starter fonts (or add your own)
- cut long videos into clips (suggests a length), all in one .zip
- exports an mp4 + .srt

Tested in Chrome.

tools used:
- [Mediabunny](https://mediabunny.dev) for reading + writing video
- [fflate](https://github.com/101arrowz/fflate) .zip file generation
- [Transformers.js](https://github.com/huggingface/transformers.js) running Whisper for captions
- [MediaPipe](https://developers.google.com/mediapipe) for face + person detection
- fonts: Ranade, Titan One

by Makhana
