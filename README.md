# Habster CueVise

**Cue-based media playback and show control for Windows.**

Prepare video, audio and still images in a clear cue list, build linked timelines and connect media playback with lighting and external control. CueVise brings media preparation and live operation together in a focused dark interface.

![Habster CueVise cue list](assets/cue-list.png)

## What you can do

- **Build your running order:** import media, reorder cues by drag and drop, link files and prepare the next cue while other cues continue playing.
- **Edit linked timelines:** arrange audio and video tracks, set IN/OUT and sync points, adjust fades and gain automation, and create composition proxies.
- **Shape picture and sound:** use audio/video effects, multichannel routing up to eight channels, crop, shift, rotation and aspect-preserving video placement.
- **Choose your outputs:** use monitor outputs, NDI or supported Blackmagic hardware, with embedded audio where supported and configured.
- **Connect show control:** send and receive network DMX through sACN over IPv4, send and receive MIDI, place DMX/MIDI timeline markers, or control playback through the REST API and the Bitfocus Companion module.
- **Reuse your setup:** save projects and templates with output configuration; use the German or English interface and manuals.

## Windows-codec edition

Prepare H.264/AAC MP4s with **File → Prepare video with Windows codecs** before playback. CueVise uses the installed Windows decoders to make a separate FFV1/PCM copy. HEVC depends on a compatible Windows decoder. Use prepared files for cues, linked proxies and the benchmark. This edition is for evaluation on your event hardware.

## Download and install

Open this repository's **Releases** page and expand **Assets** for the version you want.

| Download | Purpose |
| --- | --- |
| `habster-cuevise-Setup-0.1.31.exe` | Windows x64 application installer with English and German manuals. |
| `HabsterBenchmark-0.1.24.zip` | Portable tester for evaluating your media and output setup. |
| `habster-cuevise-0.1.1.tgz` | Separate MIT-licensed module for Bitfocus Companion. Import it through Companion's module management. |
| `CueVise-third-party-sources-0.1.31.zip` | Corresponding sources and build information for the included libraries. |
| `SHA256SUMS.txt` | Checksums for verifying the release downloads. |

Run the installer, create a project, configure **Screens / Outputs** and the project defaults, then load your media. Select a cue and use **GO** to start playback. Double-click a cue to open its timeline.

Projects and templates are user data and are kept separate from the installed application. Keep a copy of important show files before changing your event setup.

Network DMX in this version uses sACN. Art-Net was removed. Legacy Art-Net settings and marker actions appear as inactive entries until you explicitly select sACN and set a valid universe. MIDI and REST remain available for external control.

[Website](https://www.habster.ch/habster-cuevise/) · [English manual](https://www.habster.ch/habster-cuevise/manual/en.html) · [Deutsches Handbuch](https://www.habster.ch/habster-cuevise/manual/)

## Timeline and outputs

![Linked timeline with audio, video, DMX and MIDI tracks](assets/timeline.png)

Prepare track timing, fades and control markers alongside the video preview.

![Output configuration](assets/outputs.png)

Create named output destinations and address them from your project and cue settings. Optional [NDI®](https://ndi.video/) output requires the separately installed [NDI 6 Runtime](https://ndi.video/tools/). NDI® is a registered trademark of Vizrt NDI AB. Blackmagic output requires compatible hardware and separately installed Desktop Video drivers. Available formats depend on the selected device and output path.

![DMX marker library](assets/marker-library.png)

Define reusable DMX markers with multiple channel actions, individual fades and delays. Screenshots use generated demonstration media.

## Test your setup

Unpack the complete benchmark ZIP and run `dist/HabsterBenchmark.exe`. No CueVise installation is needed. Only media files to run the benchmark with. Copy the result into the bug report if you want to support development.

Use **Focused validation** to check the intended outputs before running the longer **Event** profile. The detected output plan determines the duration. Keep the laptop on mains power and use the displays, drivers and network configuration intended for the event.


## Release status

**0.1.31 is a pre-release for practical evaluation.** Performance depends on your media, hardware and output setup; a successful reference test is not a guarantee for every device or show.

The benchmark tester includes a 40-minute mixed UHD50/HD25 cue sequence for each detected output. Validate the intended hardware, media, output resolution, show duration and physical audio/video synchronisation before live use. Additional independent player instances are not currently available in the interface.

## Feedback and support

Report reproducible issues through this repository's **Issues** tab, if enabled, or the **Report bugs** form on the website. Include the application version, reproduction steps, expected/actual behaviour and relevant system/output information. Review reports for private paths and credentials before sharing them.

CueVise is an independent project by **Reto Haberthür / Habster**. If it helps your work, voluntary support contributes to its continued development and free availability: [Support my projects](https://www.habster.ch/habster-cuevise/support.php).

## Licence

CueVise is free to use for personal, educational and professional purposes under the supplied [Software License Agreement](LICENSE.txt). The main application is proprietary; free use does not mean open-source licensing. See the licence for redistribution conditions. The separate Companion module is MIT-licensed; third-party components retain their own licences, included with the installer. See [Third-party notices](THIRD_PARTY_NOTICES.md). The version-matched third-party source archive accompanies each public release; it contains library sources and modifications, not the proprietary CueVise application code.

## Kurz auf Deutsch

Habster CueVise ist eine Windows-Software für Cue-basierte Video-, Audio- und Bildwiedergabe mit Linked-Timelines, Mehrkanalton sowie sACN-, MIDI-, REST- und Companion-Steuerung. Downloads stehen unter **Releases → Assets**. Oberfläche und Handbuch sind auf Deutsch und Englisch verfügbar. Diese Version ist ein Vorabstand für Praxisprüfungen. Prüfe das tatsächliche Veranstaltungssystem vor dem Live-Einsatz.

