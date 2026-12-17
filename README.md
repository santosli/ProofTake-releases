# Proof Take — releases

Proof Take is a native macOS app that checks a voiceover, narration or audiobook recording against its script. It flags suspected misread, missing and extra words, so you listen only to the flagged passages instead of the whole take. It works with human recordings and with AI voiceovers or text-to-speech (TTS) audio.

This repository only hosts the signed downloads and update files. The application source is maintained separately.

- Website: https://prooftake.app
- Download the latest version: https://github.com/santosli/ProofTake-releases/releases/latest
- Changelog: https://prooftake.app/changelog
- Mac App Store: https://apps.apple.com/app/id6844933858

## What it does

- Compares a take with the script and marks suspected misreads, skipped words and added words on the script and the waveform.
- You play each flagged passage, then confirm it, dismiss it or mark a script typo.
- Exports a list of fixes for the retake, or marker files for REAPER, Adobe Audition and Pro Tools.
- Checks a retake (V2) against the same script and links it to the issues from the previous take.
- English and Chinese scripts. For Chinese, it also checks polyphonic characters, and can optionally check tones.
- Scripts: paste text, or open TXT, DOCX, PDF or HTML. Audio: WAV, MP3 or M4A.
- Includes a `prooftake` command-line check, so AI assistants and scripts can run a check on the Mac (website version only).

Recognition results are suggestions to listen to, not a guarantee. Proof Take does not judge tone, delivery or audio quality.

## Privacy

Recognition runs on your Mac. Scripts, audio and review notes are not uploaded.

## Requirements and pricing

- macOS 14.0 or later on an Apple Silicon Mac.
- 14-day full-feature trial.
- Website version: US$19 for 1 Mac or US$29 for 2 Macs, one-time purchase, future updates included. See https://prooftake.app/#pricing.
- Mac App Store version: same features and trial, then a one-time unlock (US$29 in the US). It does not include the command-line tool.

## Guides

- [How to check a voiceover against its script](https://prooftake.app/guides/check-voiceover-against-script)
- [Check an ElevenLabs or TTS voiceover against your script](https://prooftake.app/guides/check-elevenlabs-voiceover-against-script)
- [A local, pay-once Pozotron alternative for Mac](https://prooftake.app/guides/pozotron-alternative)
- [Proofing markers for REAPER, Audition and Pro Tools](https://prooftake.app/guides/reaper-audition-pro-tools-proofing-markers)
- [Let your AI assistant check voiceovers against the script](https://prooftake.app/guides/check-voiceover-with-ai-assistant)

## Verify a download

Each release includes `SHA256SUMS.txt`. Compare it with the output of `shasum -a 256` on the downloaded DMG.

## 中文

Proof Take 是一款 Mac 应用，对照原稿检查配音、旁白和有声书录音，标出疑似读错、漏读、多读的地方。中文还会检查多音字，声调检查可选开启。识别在本机完成，原稿和音频不上传。中文介绍见 https://prooftake.app/zh/ 。

## Support

support@avalonworks.app
