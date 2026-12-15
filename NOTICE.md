# Notices for Cornerstone Keyboard

Cornerstone Keyboard is a **modified version of FUTO Keyboard**, MODIFIED by Kush Beaver Productionz.
It is not made or endorsed by FUTO Holdings, Inc.

## Licences that apply to this repository

| Part | Licence | Where |
|---|---|---|
| FUTO Keyboard code, and this fork's changes to it | FUTO Source First License 1.1-kb | [LICENSE.md](LICENSE.md) |
| Original AOSP keyboard code (Android Open Source Project, 2008) | Apache License 2.0 | [NOTICE](NOTICE) |

FUTO's licence terms, copyright notices and payment-related functionality are kept unchanged. Please read LICENSE.md before you use, copy or change this code.

## Modification notice

This is a modified version of FUTO Keyboard. Changes made by Kush Beaver Productionz are in this repository's git history, starting with the first commit in it (11 August 2026). The changes add the Agent Hub, Cornerstone Voice (Parakeet dictation), on-device text correction with the Qwen model, the GIF picker, quick clipboard, text expansion and the Cornerstone theme. The README lists them.

The FUTO base version this fork was copied from is not recorded in this repository. See the pull request for the owner's question about it.

## Third-party components

Each item is checked against its own source (GitHub or Hugging Face) unless marked "not verified".

| Component | Licence (as checked) | How it is used here |
|---|---|---|
| sherpa-onnx (k2-fsa), Android AAR v1.13.6 | Apache-2.0 (github.com/k2-fsa/sherpa-onnx) | Downloaded by the build from the official release. SHA-256 is pinned in `voiceinput-shared/build.gradle`. Not stored in the repo. |
| Parakeet TDT 0.6B v2 (NVIDIA), int8 conversion (k2-fsa / csukuangfj) | CC-BY-4.0 (huggingface.co/nvidia/parakeet-tdt-0.6b-v2, csukuangfj/sherpa-onnx-nemo-parakeet-tdt-0.6b-v2-int8). Attribution required. | Downloaded at run time by `ParakeetModelDownloader`. Not bundled in the APK. |
| Parakeet TDT 0.6B v3 (NVIDIA), optional loader | CC-BY-4.0 (huggingface.co/nvidia/parakeet-tdt-0.6b-v3). Attribution required. | Optional model path in the app. Downloaded at run time. |
| Qwen3.5-0.8B (Qwen), Q4_K_M GGUF by Unsloth | Apache-2.0 (huggingface.co/Qwen/Qwen3.5-0.8B, huggingface.co/unsloth/Qwen3.5-0.8B-GGUF) | On-device text correction. The GGUF file is **not in this repository**; the build needs it (see the README). SHA-256 is checked by the build. |
| sentencepiece (Google) | Apache-2.0 (github.com/google/sentencepiece) | Native code under `native/jni/src/sentencepiece`. |
| mozc (Google), `libs/mozc-release.aar` | BSD-style licence (see the mozc LICENSE file) | Japanese input, from FUTO's android-libs. |
| FUTO AAR libraries in `libs/` (futo-swipe, pocketfft, rime, tensorflow-lite, vad) | Not verified individually. They come from FUTO's android-libs; see `libs/README.md`. | Build-time dependencies. |
| FUTO Model Weights (`java/assets/futo-swipe`) | FUTO Model Weights License 1.0 (FUTO Holdings, Inc.) — `java/assets/futo-swipe/LICENSE.md` | Swipe typing model. |
| OpenAI Whisper | MIT (github.com/openai/whisper). Listed in the app's credits. | Not verified: whether the code still ships it. |
| GIPHY | Provider terms not verified in this pass. "Powered by GIPHY" attribution is shown in the app when GIPHY is active. | GIF picker. Needs a GIPHY API key from you. |
| Klipy | Provider terms not verified in this pass. "Powered by" attribution is shown in the app. | GIF picker alternative. Needs a Klipy API key from you. |

Tracked binary `java/res-large/raw/ml4_q6_k.gguf` comes from FUTO's large-resources set. It is not verified in this pass.

## Not included

- The Qwen GGUF model (see above).
- Parakeet model files (downloaded at run time).
- Any API keys, signing keys or endpoints for the owner's own services. These are read from `local.properties` and `keystore.properties`, which are not tracked.
