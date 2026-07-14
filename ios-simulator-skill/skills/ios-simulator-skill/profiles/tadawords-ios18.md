# Tada Words iOS 18 QA profile

Use this profile only for the Tada Words SwiftUI application.

## Build identity

- Minimum deployment target: iOS 18
- Swift language baseline: Swift 6.0
- Project: `TadaWords.xcodeproj`
- Release/debug scheme: `TadaWords`
- Local simulator QA scheme: `TadaWordsLocalQA`
- Release bundle ID: `com.tadawords.app`
- Local QA bundle ID: `com.tadawords.app.localqa`

Resolve the project root from the current checkout. Do not hardcode a user-specific absolute path in reusable commands.

## Default simulator workflow

Run simulator automation against `TadaWordsLocalQA` unless the user explicitly requests the release scheme:

```bash
python scripts/build_and_test.py \
  --project TadaWords.xcodeproj \
  --scheme TadaWordsLocalQA \
  --test

python scripts/app_launcher.py --launch com.tadawords.app.localqa
python scripts/screen_mapper.py
python scripts/accessibility_audit.py
```

Use an installed iOS 18 runtime when one is available. A newer simulator runtime may be used to check forward compatibility, but it does not replace the iOS 18 deployment build check.

## Tada Words regression focus

- The first launch selects the remembered kid profile or opens profile creation when no profile exists.
- Read Quest never speaks the answer before the child records it.
- Parent and replay controls respond on the first tap.
- Child routes remain landscape-only in both landscape orientations.
- Parent routes may rotate, and leaving Parents restores the child landscape policy.
- Read-assistance audio and picture buttons remain hidden until the configured mismatch threshold.
- Write Clear acts immediately; Help reveals the word directly; pen, color, eraser, and stroke controls remain reachable.
- Badge, theme, avatar, calendar, and daily quest progress remain consistent after relaunch.
- Minimum hit targets and VoiceOver labels remain valid for icon-only controls.

## Simulator boundary

Never mark the following accepted from simulator evidence alone:

- child speech-recognition accuracy or relaxed pronunciation matching
- microphone routing, noise suppression, or voiceprint enrollment
- expressive launch voice, word-ending clarity, sound effects, or background-music mixing
- real Pencil/touch handwriting feel and Vision recognition quality
- CloudKit sharing, cross-device sync, notification delivery, signing, or App Store readiness

These require signed physical-device QA. Preserve separate simulator, device, and release acceptance results.
