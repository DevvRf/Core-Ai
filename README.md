# Core AI

Offline Android voice assistant. Current source update: **v0.4 — Smart Hearing**.

## What's included

- Wake phrase is now **Core** or **Core AI**. Common transcription variants are accepted; the previous **Jarvis** wake phrase remains as a compatibility alias.
- Whisper Tiny multilingual runs locally. The recognizer uses automatic language detection instead of forcing Indonesian, so Indonesian/English code-switching is not deliberately forced into one language.
- A small deterministic command-normalization layer recognizes common Indonesian and English forms for opening apps, asking the time, setting alarms, and creating/opening notes.
- Indonesian and English number words are normalized in alarm/time commands.
- Approximate app-name matches require a spoken **yes/no** confirmation before an app is launched.
- Voice-note text is saved from the original recognized transcript, not from the normalized command string.
- Existing on-device notes and alarm flows are retained.

## Offline models and build

The GitHub Actions workflow downloads sherpa-onnx, Whisper Tiny INT8, Silero VAD, and the Indonesian offline TTS model during the build. The resulting app performs speech recognition and speech output locally after installation; an internet connection is not required for the voice pipeline.

Run the `Build Core AI v0.4 APK` workflow in GitHub Actions. The generated APK is published as the `core-ai-v0.4-apk` workflow artifact.

## Accuracy and limitations

This version improves language selection, command normalization, wake-phrase variants, and app-name confirmation. It does **not** contain a separately trained Core keyword-spotting model; wake-phrase detection still depends on Whisper transcribing the wake phrase. Recognition accuracy must be evaluated on the actual phone and in the user's normal environment. A successful build is not proof of real-device speech accuracy.

The Android application ID remains `com.pribadi.jarvis` intentionally to preserve upgrade identity and app-private data for existing installations. The user-facing app and assistant name is **Core AI / Core**.
