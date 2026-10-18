# Remote, Voice Control, and Themes

Dowe LanCaster 0.8.0 redesigns the Remote tab, adds Windows speech-recognition commands, and introduces persistent application-wide light and dark themes.

## Physical-remote-style controller

Select a Roku before using the remote. The controller provides:

- Back, Home, and Replay
- Circular Up, Down, Left, and Right navigation
- Dedicated OK/Select
- Rewind, Play/Pause, and Fast Forward
- Volume Down, Mute, and Volume Up
- Large keyboard text input with the placeholder Ã¢â‚¬Å“Type or dictate text to your Roku...Ã¢â‚¬Â
- Send Text to Roku
- Installed-app refresh, selection, double-click launch, and Launch Selected App

Remote commands use Roku ECP on TCP 8060. Volume and power availability varies by device; Roku TVs generally expose more controls than streaming players.

## Voice Control

Voice recognition runs locally on Windows through System.Speech 10.0.11. It uses the default microphone and requires a compatible Windows speech recognizer.

1. Select a Roku.
2. Open Remote.
3. Select **Start Voice Control**.
4. Wait for the listening status.
5. Say one supported phrase clearly.
6. Select **Stop Voice Control** when finished.

| Spoken phrase | Roku command |
| --- | --- |
| Home | Home |
| Back | Back |
| Up / Down / Left / Right | Directional navigation |
| OK / Okay / Select | Select |
| Play / Pause / Play Pause | Play/Pause |
| Rewind | Reverse |
| Fast Forward / Forward | Fast forward |
| Replay | Instant replay |
| Volume Up / Volume Down | Adjust volume |
| Mute | Toggle mute |
| Power | Power |

Recognition uses a fixed grammar. Arbitrary dictation is not sent as Roku keyboard text; type into the text field and select **Send Text to Roku**.

## Themes

The **Dark Mode** checkbox is in the main Roku toolbar. ThemeService replaces dynamic WPF brushes for backgrounds, surfaces, controls, hover states, text, borders, selections, and the status bar. The selected value is saved as `AppSettings.UseDarkMode` and restored on the next launch.

The physical remote deliberately retains its dark hardware appearance in both application themes.

## Troubleshooting

If recognition cannot start, verify that Windows has a speech recognizer, the default microphone works, and microphone privacy settings permit desktop applications. Check the voice-status text and Diagnostics tab.

If speech is recognized but no Roku action occurs, test the corresponding on-screen button. If that also fails, troubleshoot the selected Roku and TCP 8060.

If Dark Mode does not persist, toggle it and close the application normally so SettingsService can save the value.

<!-- AUTO:RELEASE-SNAPSHOT:START -->
> **Current release snapshot:** [GitHub release v0.9.5.89](https://github.com/mrjohndowe/Dowe_LanCaster/releases/tag/v0.9.5.89) · Windows app `0.9.5.89` · Roku receiver `0.9.53` · Updated 2026-10-18 UTC
<!-- AUTO:RELEASE-SNAPSHOT:END -->
