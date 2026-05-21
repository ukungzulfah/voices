# Supertonic TTS Voice Models

ONNX model files for [Supertonic-3](https://github.com/supertone-inc/supertonic) — on-device text-to-speech with 31 language support.

## Structure

```
supertonic/
├── onnx/
│   ├── duration_predictor.onnx   (3.5 MB)
│   ├── text_encoder.onnx          (35 MB)
│   ├── vector_estimator.onnx      (245 MB) — Git LFS
│   ├── vocoder.onnx               (97 MB)
│   ├── tts.json                   (8 KB)
│   └── unicode_indexer.json       (271 KB)
└── voice_styles/
    ├── M1.json — Male 1: Natural, conversational
    ├── M2.json — Male 2: Warm, friendly
    ├── M3.json — Male 3: Professional, clear
    ├── M4.json — Male 4: Deep, authoritative
    ├── M5.json — Male 5: Energetic, dynamic
    ├── F1.json — Female 1: Natural, conversational
    ├── F2.json — Female 2: Warm, friendly
    ├── F3.json — Female 3: Professional, clear
    ├── F4.json — Female 4: Soft, gentle
    └── F5.json — Female 5: Energetic, dynamic
```

## Supported Languages

`en`, `ko`, `ja`, `ar`, `bg`, `cs`, `da`, `de`, `el`, `es`, `et`, `fi`, `fr`, `hi`, `hr`, `hu`, `id`, `it`, `lt`, `lv`, `nl`, `pl`, `pt`, `ro`, `ru`, `sk`, `sl`, `sv`, `tr`, `uk`, `vi`, `na`

## Usage

These models are used by the [agent-ui](https://github.com/ukungzulfah/agent-ui) Electron app for local AI-powered text-to-speech.

## License

Supertonic-3 models are released under the Supertone Inc. license. See [supertone-inc/supertonic](https://github.com/supertone-inc/supertonic) for details.