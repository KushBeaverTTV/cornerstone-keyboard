# Cornerstone Keyboard

![Cornerstone Keyboard](assets/banner.png)

An Android keyboard with an AI agent built in, voice dictation, and on-device text correction.

**Based on FUTO Keyboard, MODIFIED by Kush Beaver Productionz.**

Cornerstone Keyboard is a modified version of [FUTO Keyboard](https://keyboard.futo.tech/). It is not made or endorsed by FUTO. See [NOTICE.md](NOTICE.md) for what comes from where and [LICENSE.md](LICENSE.md) for the licence.

## What it adds to FUTO Keyboard

- **Agent Hub.** Tap the agent key to talk to an agent you configure. Conversations are kept across keyboard restarts. A custom agent endpoint never receives the hub token. Needs an endpoint of your own (see Build).
- **Cornerstone Voice.** Dictation with live partial results, using the Parakeet speech model, which is downloaded on first use. Voice commands are included.
- **On-device text correction.** After a sentence, a Fix chip can correct it with a small local model (Qwen3.5-0.8B). The correction keeps negations, numbers and profanity, and flags wording it changed for review. It is on by default under Settings → Predictive text and never runs in password or incognito fields.
- **GIF picker.** Search and trending results in the action palette. Uses GIPHY by default, or Klipy. Needs an API key of your own.
- **Quick clipboard, text expansion and device actions.** Pin clipboard items, expand short text, and control volume, flashlight and media from the hub.
- **Cornerstone theme.** An amber colour scheme.

## Not finished

- The PC-side dictation feature (remote speech on a computer) is not in this repository yet.
- The correction model file is not in the repository (see Build).
- The built-in agent is fixed in the code. It cannot be renamed or pointed at a different agent from settings yet.
- Not every part has been tested on a device in this pass. See the pull request for what was and was not run.

## Build

You need Android Studio or the Android SDK. Clone the repository, then fetch the parts that are not in it:

```bash
git clone https://github.com/KushBeaverTTV/cornerstone-keyboard.git
cd cornerstone-keyboard

# Translations used by the build (FUTO's repository, not included here)
git clone https://gitlab.futo.org/keyboard/keyboard-translations-public.git translations
```

Then add the correction model. It is not in the repository. Download `Qwen3.5-0.8B-Q4_K_M.gguf` from [unsloth/Qwen3.5-0.8B-GGUF](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF) and put it in `models/`, or point the build at it with `CORNERSTONE_MODEL_PATH`. The build stops with a clear error if the file is missing or its SHA-256 does not match the one pinned in `build.gradle`.

Build the debug variant:

```bash
./gradlew assembleUnstableDebug
```

The sherpa-onnx library is downloaded by the build when it is missing and its SHA-256 is checked.

### Optional settings in `local.properties`

Create `local.properties` in the project root. It is not tracked by git.

```properties
# Agent endpoint for the Agent Hub. Leave out to build without one.
AGENT_KEY_ENDPOINT=https://your-agent.example.com
AGENT_KEY_TOKEN=your-token

# GIF picker keys (optional)
GIPHY_API_KEY=your-giphy-key
KLIPY_API_KEY=your-klipy-key
```

Plain `http://` is blocked by Android unless the host is listed. List your hosts in `CLEARTEXT_HOSTS` (comma-separated, names or IP addresses, no scheme or port) in the same file:

```properties
CLEARTEXT_HOSTS=192.0.2.10,my-server.local
```

The build writes that list into a network security config at build time, so no host addresses are stored in the repository. `https://` needs nothing. The build stops with an error if `AGENT_KEY_ENDPOINT` or `MODEL_MIRROR_URL` is `http://` and its host is not in `CLEARTEXT_HOSTS`. The addresses shown are examples from the documentation range.

### Signing

`java/shared.keystore` is FUTO's keystore, kept from upstream and referenced by `build.gradle`. Do not use it to sign a build you publish. Use your own keystore, and keep its settings in `keystore.properties`, which is not tracked.

## Licence

This is a modified version of FUTO Keyboard, MODIFIED by Kush Beaver Productionz.

Licensed under the FUTO Source First License 1.1-kb ([LICENSE.md](LICENSE.md)), with the Apache License 2.0 for the original AOSP code ([NOTICE](NOTICE)). In short, under that licence:

- Free and non-commercial only. Do not sell it, bundle it in anything paid, or put ads or paid features in it.
- FUTO's copyright notices and payment-related functionality stay in place.
- Modifications are for non-commercial purposes.

Third-party components and their licences are listed in [NOTICE.md](NOTICE.md).

## Upstream

FUTO Keyboard: https://keyboard.futo.tech/ · source: https://github.com/futo-org/android-keyboard
