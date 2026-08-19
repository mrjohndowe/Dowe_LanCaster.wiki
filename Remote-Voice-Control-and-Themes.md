# Remote, Voice Control, and Themes

Dowe LanCaster 0.8.0 redesigns the Remote tab, adds Windows speech-recognition commands, and introduces persistent light and dark themes.

## Redesigned Roku remote

Select a Roku before using the remote. The physical-remote-style panel provides:

- Back, Home, and Replay
- A circular Up/Down/Left/Right pad and dedicated OK button
- Rewind, Play/Pause, and Fast Forward
- Volume Down, Mute, and Volume Up
- A larger text field with the placeholder: Type or dictate text to your Roku...
- An installed Roku app list and app launcher

Commands use Roku ECP on TCP port 8060. Volume and power support can vary by Roku model.

## Voice control

Recognition runs on Windows through System.Speech, uses the default microphone, and requires an installed Windows speech recognizer.

1. Select a Roku.
2. Open **Remote**.
3. Select **Start Voice Control**.
4. Wait for the listening status.
5. Say a supported command.
6. Select **Stop Voice Control** when finished.

| Spoken phrase | Roku action |
| --- | --- |
| Home | Home |
| Back | Back |
| Up / Down / Left / Right | Directional navigation |
| OK / Okay / Select | Select |
| Play / Pause / Play Pause | Play or pause |
| Rewind | Rewind |
| Fast Forward / Forward | Fast forward |
| Replay | Instant replay |
| Volume Up / Volume Down | Adjust volume |
| Mute | Toggle mute |
| Power | Power |

Recognition uses a fixed grammar. For arbitrary text, use the text box and **Send** button.

## Dark Mode

The **Dark Mode** checkbox is in the main Roku toolbar. The setting is saved and restored on the next launch.

The theme covers application backgrounds, panels, controls, text, tabs, text boxes, combo boxes, lists, selections, borders, and the status bar. The physical remote remains dark in both themes.

## Troubleshooting

If recognition fails, confirm a Windows speech recognizer is installed, the default microphone works, and privacy settings permit desktop applications. Check the voice status and Diagnostics tab.

If a recognized command does not reach the Roku, test the matching on-screen button. If that also fails, troubleshoot Roku selection and TCP 8060.

If the theme is not restored, toggle **Dark Mode** and close the application normally so the setting is saved.