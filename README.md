# Habster CueVise

**Cue-based media playback and show control for Windows.**

Prepare video, audio and still images in a clear cue list, build linked timelines and connect media playback with lighting and external control. CueVise brings media preparation and live operation together in a focused dark interface.

![Habster CueVise cue list](assets/cue-list.png)

## What you can do

- **Build your running order:** import media, reorder cues by drag and drop, link files and prepare the next cue while other cues continue playing.
- **Edit linked timelines:** arrange audio and video tracks, set IN/OUT and sync points, adjust fades and gain automation, and create composition proxies.
- **Shape picture and sound:** use audio/video effects, multichannel routing up to eight channels, crop, shift, rotation and aspect-preserving video placement.
- **Choose your outputs:** use monitor outputs, NDI or supported Blackmagic hardware, with embedded audio where supported and configured.
- **Connect show control:** send and receive sACN/Art-Net and MIDI, place DMX/MIDI timeline markers, or control playback through the REST API and Bitfocus Companion module.
- **Reuse your setup:** save projects and templates with output configuration; use the German or English interface and manuals.

## Download and install

Open this repository's **Releases** page and expand **Assets** for the version you want.

| Download | Purpose |
| --- | --- |
| `habster-cuevise-Setup-0.1.28.exe` | Windows x64 application installer; includes Habster Testlab and the manuals. |
| `HabsterBenchmark-0.1.15.zip` | Portable tester for evaluating your media and output setup. |
| `habster-cuevise-0.1.0.tgz` | Bitfocus Companion module; import it through Companion's module management. |
| `SHA256SUMS.txt` | Checksums for verifying the release downloads. |

Run the installer, create a project, configure **Screens / Outputs** and the project defaults, then load your media. Select a cue and use **GO** to start playback. Double-click a cue to open its timeline.

Projects and templates are user data and are kept separate from the installed application. Keep a copy of important show files before changing your event setup.

[Website](https://www.habster.ch/habster-cuevise/) · [English manual](https://www.habster.ch/habster-cuevise/manual/en.html) · [Deutsches Handbuch](https://www.habster.ch/habster-cuevise/manual/)

## Timeline and outputs

![Linked timeline with audio, video, DMX and MIDI tracks](assets/timeline.png)

Prepare track timing, fades and control markers alongside the video preview.

![Output configuration](assets/outputs.png)

Create named output destinations and address them from your project and cue settings. NDI requires its runtime; Blackmagic output requires compatible hardware and Desktop Video drivers. Available formats depend on the selected device and output path.

![DMX marker library](assets/marker-library.png)

Define reusable DMX markers with multiple channel actions, individual fades and delays. Screenshots use generated demonstration media.

## Test your setup

Unpack the complete benchmark ZIP and run `dist/HabsterBenchmark.exe`. No CueVise installation is needed. Only media files to run the benchmark with. Copy the result into the bug report if you want to support development.

Use **Focused validation** to check the intended outputs before running the longer **Event** profile. The detected output plan determines the duration. Keep the laptop on mains power and use the displays, drivers and network configuration intended for the event.

Habster Testlab, included with the CueVise installer, provides test signals for **sACN, Art-Net and MIDI**.

## Release status

**0.1.28 is a pre-release for practical evaluation.** Performance depends on your media, hardware and output setup; a successful reference test is not a guarantee for every device or show.

Intermittent frame gaps remain under investigation with two simultaneous monitor outputs. Validate the intended hardware, media, output resolution, show duration and physical audio/video synchronisation before live use. Additional independent player instances are not currently available in the interface.

## Feedback and support

Report reproducible issues through this repository's **Issues** tab, if enabled, or the **Report bugs** form on the website. Include the application version, reproduction steps, expected/actual behaviour and relevant system/output information. Review reports for private paths and credentials before sharing them.

CueVise is an independent project by **Reto Haberthür / Habster**. If it helps your work, voluntary support contributes to its continued development and free availability: [Support my projects](https://www.habster.ch/habster-cuevise/support.php).

## Licence

CueVise is free to use for personal, educational and professional purposes under the supplied [Software License Agreement](LICENSE.txt). The main application is proprietary; free use does not mean open-source licensing. See the licence for redistribution conditions. The separate Companion module is MIT-licensed; third-party components retain their own licences, included with the installer.

## Kurz auf Deutsch

Habster CueVise ist eine Windows-Software für Cue-basierte Video-, Audio- und Bildwiedergabe mit Linked-Timelines, Mehrkanalton sowie DMX-, MIDI-, REST- und Companion-Steuerung. Downloads stehen unter **Releases → Assets**, die Bedienung und das Handbuch sind Deutsch/Englisch. Diese Version ist ein Vorabstand für Praxisprüfungen; das tatsächliche Veranstaltungssystem muss vor dem Live-Einsatz getestet werden.
