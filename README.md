# WebAudio Seamless Player

A browser-based audio player and listening workspace built as a single-page HTML application. **WebAudio Seamless Player v6** combines playlist controls, looping and playback tools, audio processing, and selectable listening profiles in a responsive interface.

The project is designed to run locally in a modern desktop browser without a build step or installation.

## Features

### Playback and library controls
- Load audio files from your device.
- Manage a playback queue and playlist.
- Clear the current queue.
- Automatic edge trimming on load (optional).
- Auto-scroll controls for the listening interface.

### Looping and playback tools
- Create and manage loop points with **Set A**, **Set B**, and **Jump A**.
- Hi-Fi Loop and Elastic loop modes.
- Loop-length presets: 1, 2, 4, or 8 beats.
- Halve or double the selected loop length.
- Shift loop positions backward or forward.
- Auto-trim and zero-crossing snap options to help create cleaner loop boundaries.
- Add bookmarks and clear bookmarks.

### Audio processing
- 10-band equalizer.
- Compressor and silence-processing controls.
- Optional automatic makeup gain and limiter.
- Mono playback option.
- Smart silence skipper.
- Audio effect and processing controls powered by the browser audio engine.

### Listening profiles and interface
- Multiple visual themes, including Midnight, Vintage, Cyberpunk, Crimson, Matrix, Nordic, and Flat.
- Preset sound profiles such as Audiobook Voice, Sony Mega Bass, Denon Warm Hi-Fi, Club V-Curve, and Broadcast.
- Interface layouts inspired by DJ, Hi-Fi, and home-audio equipment.

> Available controls and behaviour may depend on the browser, audio format, and device. The project is a browser audio player; it does not include a server-side audio library or cloud storage.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a current version of Chrome, Edge, Firefox, or another modern browser.
3. Load an audio file from your device and use the player controls.

No Node.js, package manager, compilation, or build command is required.

### Clone with Git

```bash
git clone https://github.com/hartwindersingh/WebAudio-seamless-player.git
cd WebAudio-seamless-player
```

Then open `index.html` in your browser.

## Dependencies

The application loads these browser-side libraries from public CDNs:

- [Alpine.js](https://alpinejs.dev/) — lightweight interface reactivity.
- [Tone.js](https://tonejs.github.io/) — browser audio framework.
- [Tuna](https://github.com/Theodeus/tuna) — audio effects.
- [Lucide](https://lucide.dev/) — interface icons.

An internet connection is required for the CDN-hosted libraries unless you adapt the project to serve local copies. Audio files selected by the user are handled in the browser; this repository does not provide an upload server.

## Browser notes

- Use a recent desktop browser for the best experience.
- Browsers may require a user interaction before starting audio playback.
- Keep the tab open while listening.
- Supported formats depend on the browser's native media and Web Audio support.

## Project structure

```text
WebAudio-seamless-player/
├── index.html    # Complete single-page application
├── README.md     # Project overview and usage instructions
└── LICENSE       # Proprietary, all-rights-reserved terms
```

## Development

The current release is intentionally kept as a single HTML file containing the interface, styling, and application logic. You can edit `index.html` directly and refresh the browser to test changes.

When contributing, please keep the application usable as a standalone page and test playback, queue handling, looping, bookmarks, and audio effects after making changes.

## Author

**Hartwinder Singh**

Project: [WebAudio Seamless Player](https://github.com/hartwindersingh/WebAudio-seamless-player)

## License and permissions

**Proprietary – All Rights Reserved.**

This project is not open source. No permission or licence is granted to use, copy, reproduce, modify, adapt, distribute, publish, sublicense, or commercially exploit any part of this repository without obtaining **prior written permission** from the copyright holder, Hartwinder Singh.

Viewing or downloading the source does not grant permission to reuse it. To request permission, contact the copyright holder through [GitHub](https://github.com/hartwindersingh).

See the [LICENSE](LICENSE) file for the complete terms. Any rights or exceptions that cannot legally be restricted remain unaffected.
