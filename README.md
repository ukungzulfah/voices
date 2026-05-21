# 🎙️ Voices — TTS Model Repository

Public repository for Text-to-Speech model files used by [Agent7](https://github.com/ukungzulfah/agent-ui).

## Supertonic-3 TTS

Local AI text-to-speech engine supporting **31 languages** including Indonesian.

### Model Files (GitHub Release)

The ONNX model files are too large for Git and are distributed via [GitHub Releases](https://github.com/ukungzulfah/voices/releases/tag/v1.0.0):

| File | Size | Description |
|---|---|---|
| `duration_predictor.onnx` | 3.5 MB | Predicts speech duration per character |
| `text_encoder.onnx` | 35 MB | Encodes text + style into embeddings |
| `vector_estimator.onnx` | 245 MB | Denoising diffusion model (main model) |
| `vocoder.onnx` | 97 MB | Converts latent to waveform |

**Total: ~380 MB**

### Download URL Pattern

All files can be downloaded using this pattern:

```
https://github.com/ukungzulfah/voices/releases/download/v1.0.0/{filename}
```

For example:
- `https://github.com/ukungzulfah/voices/releases/download/v1.0.0/vector_estimator.onnx`
- `https://github.com/ukungzulfah/voices/releases/download/v1.0.0/vocoder.onnx`
- `https://github.com/ukungzulfah/voices/releases/download/v1.0.0/text_encoder.onnx`
- `https://github.com/ukungzulfah/voices/releases/download/v1.0.0/duration_predictor.onnx`

### Repository Structure (in Git)

```
supertonic/
├── config.toml
├── onnx/
│   ├── tts.json              # Model configuration
│   └── unicode_indexer.json  # Unicode → index mapping
└── voice_styles/
    ├── M1.json ... M5.json   # Male voices
    └── F1.json ... F5.json   # Female voices
```

### Supported Languages

`en`, `ko`, `ja`, `ar`, `bg`, `cs`, `da`, `de`, `el`, `es`, `et`, `fi`, `fr`, `hi`, `hr`, `hu`, `id`, `it`, `lt`, `lv`, `nl`, `pl`, `pt`, `ro`, `ru`, `sk`, `sl`, `sv`, `tr`, `uk`, `vi`, `na`

### Voice Styles

| ID | Gender | Description |
|---|---|---|
| M1 | Male | Natural, conversational |
| M2 | Male | Warm, friendly |
| M3 | Male | Professional, clear |
| M4 | Male | Deep, authoritative |
| M5 | Male | Energetic, dynamic |
| F1 | Female | Natural, conversational |
| F2 | Female | Warm, friendly |
| F3 | Female | Professional, clear |
| F4 | Female | Soft, gentle |
| F5 | Female | Energetic, dynamic |