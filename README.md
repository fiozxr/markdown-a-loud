<div align="center">

# 🎧 Markdown Aloud

**A Markdown editor that reads your writing back to you, highlighting every word as it goes.**

Write on the left, read on the right, press play, and listen. Works in your browser, on your phone, with nothing to install.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![No install](https://img.shields.io/badge/install-none-brightgreen)
![Single file](https://img.shields.io/badge/app-one%20HTML%20file-orange)

**[▶ Try it live](https://fiozxr.github.io/markdown-aloud/)** &nbsp;·&nbsp; [Download](https://github.com/fiozxr/markdown-aloud/archive/refs/heads/main.zip) &nbsp;·&nbsp; [Report a problem](https://github.com/fiozxr/markdown-aloud/issues)

<img src="docs/screenshots/desktop.png" alt="WriteAloud on desktop: Markdown on the left, the rendered page on the right, and a floating audio player with the current word highlighted" width="860">

</div>

---

## What is it?

WriteAloud is a simple writing tool with a voice. You type in [Markdown](https://commonmark.org/help/) (plain text with a few symbols for **bold**, headings and lists), see the finished page appear next to it, and then press **play** to have it read aloud in a natural voice. The word being spoken lights up, like lyrics in a music app, so you can follow along, proofread by ear, or just rest your eyes.

It is a single `index.html` file. There is nothing to install, no account to create, and no server to run.

## Features

- ✍️ **Live preview.** Write, Split or Read view, with a focus mode that hides everything but your text.
- 🔊 **Read aloud with word-by-word highlighting.** Upcoming text dims, spoken text brightens, and the current word is highlighted. The page scrolls along with the voice.
- 🎚️ **A proper audio player.** A seek bar, back and forward 10 seconds, previous and next passage, and speed from 0.75× to 2×. On phones it also appears on the lock screen.
- 👆 **Tap any word to jump to it.** Select some text first and playback starts from there.
- 🗣️ **Two voice providers.** [Sarvam AI](https://www.sarvam.ai/) (English and 10 Indian languages) or [ElevenLabs](https://elevenlabs.io/). You bring your own API key.
- 💾 **Download the audio.** Save the whole document as one audio file (WAV with Sarvam, MP3 with ElevenLabs).
- 📄 **Export to PDF.** A clean, print-ready layout with page numbers, whatever theme you are using.
- 🎨 **12 colour themes.** Light, Dark, Paper, Solar, Ocean, Rose, Contrast, Nord, Dracula, Forest, Midnight, or Auto to follow your device.
- 📱 **Made for phones too.** Everything is reachable with a thumb.
- 🔒 **Private by design.** Your text and key stay in your browser. See [Privacy](#privacy-and-your-api-key).

<div align="center">
<img src="docs/screenshots/mobile-player.png" alt="WriteAloud on a phone with the floating player" width="260">
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-settings.png" alt="The settings menu on a phone" width="260">
&nbsp;&nbsp;
<img src="docs/screenshots/mobile-themes.png" alt="The theme picker on a phone" width="260">
</div>

## Quick start

1. **Open the app.** Use the live link above, or download this repo and open `index.html` in any modern browser (Chrome, Edge, Safari or Firefox).
2. **Get a voice key.** Sign up with [Sarvam AI](https://docs.sarvam.ai/) or [ElevenLabs](https://elevenlabs.io/) and create an API key in your dashboard. Both have free credits to try, and both charge by how much text you convert.
3. **Paste it in.** Tap the ⚙️ gear at the top left, choose your provider, and paste the key. It is saved on your device, so you only do this once.
4. **Press play.** Tap the round ▶ button at the bottom right and listen.

> Writing and previewing work without any key. The key is only needed for voice.

## How to use it

| I want to… | Do this |
|---|---|
| Switch between writing and reading | Use **Write / Split / Read** at the top of the screen |
| Hide everything but my text | Tap the corner-brackets icon at the top right (Esc or the Exit button brings it back) |
| Listen from the start | Tap the round ▶ button |
| Listen from a certain spot | Select some text, or tap a word while the player is open |
| Skip around | Drag the bar, or use the ⟲10 / 10⟳ and previous / next buttons |
| Change the speed | Tap the **1×** button to cycle 0.75×, 1×, 1.25×, 1.5×, 2× |
| Pause or resume | Tap the centre button (or press **Space** on a computer) |
| Change the language | ⚙️ Settings → Voice → language |
| Download the audio | ⚙️ Settings → **Download audio** |
| Save as PDF | ⚙️ Settings → **Export PDF**, then choose *Save as PDF* in the print window |
| Copy my text | ⚙️ Settings → **Copy markdown** |
| Change the colours | ⚙️ Settings → **Theme** |

Your draft is saved automatically in your browser. Editing the text while the player is open stops playback, so press play again afterwards.

## Voices and languages

| Provider | Model | Languages |
|---|---|---|
| **Sarvam AI** | `bulbul:v4-flash` | English (India), Hindi, Bengali, Gujarati, Kannada, Malayalam, Marathi, Odia, Punjabi, Tamil, Telugu |
| **ElevenLabs** | `eleven_flash_v2_5` | English, Hindi and Tamil are pinned to your choice. Other languages are detected from the text, so quality can vary. |

Each provider uses one default voice. Developers can change the voice or model by editing these constants near the top of the script in `index.html`: `MODEL` and `DEFAULT_SPK` (Sarvam), `ELEVEN_MODEL` and `ELEVEN_VOICE` (ElevenLabs).

## Privacy and your API key

- There is **no WriteAloud server**. The app is a static page, and it collects nothing and has no analytics.
- Your **draft, settings and API keys are stored in your browser's local storage**, on your device only. They are not encrypted, so use it on a device you trust and clear the site's data on shared computers.
- When you press play or download audio, the **text being read is sent straight from your browser to the provider you chose** (Sarvam AI or ElevenLabs) to be turned into speech. Their own privacy terms apply. Nothing is sent when you only write or preview.
- Fonts load from Google Fonts, and the Markdown renderer ([marked](https://marked.js.org/)) and sanitizer ([DOMPurify](https://github.com/cure53/DOMPurify)) load from the Cloudflare CDN. Without a connection, your text still shows but as plain text instead of a formatted page.
- **Never paste your key into a page you do not trust, and never commit a key to a public repo.** If a key leaks, delete it in the provider's dashboard and create a new one.

## Troubleshooting

| What you see | What to try |
|---|---|
| **"Paste your … API key above first"** | Open ⚙️ Settings and paste the key for the provider you selected. Each provider keeps its own key. |
| **"Could not reach Sarvam / ElevenLabs"** | Check your internet connection. Open `index.html` directly in your browser or from GitHub Pages rather than inside a preview pane, which can block outside requests. |
| **"…error 401" or "403"** | The key is wrong, expired or out of credits. Check it in the provider's dashboard. |
| **"…error 422" or "400"** | The provider rejected the request, for example an unsupported language or voice. The message shows the reason. |
| **Audio does not start on an iPhone** | Tap the play button once more. Browsers only allow sound after a tap. |
| **The highlight is a word or two off** | Providers do not send exact word timings, so WriteAloud estimates them. It stays close, but it is not exact. |
| **Code blocks are skipped when reading** | By design, since code is usually not meant to be read aloud. |
| **PDF has no page numbers or title at the top** | Page headers and footers need Chrome or Edge 131 or newer. Other browsers print the same layout without them. |

## Project layout

```
writealoud/
├── index.html          ← the whole app (HTML, CSS and JavaScript in one file)
├── README.md
├── LICENSE
└── docs/screenshots/   ← images used in this README
```

There is no build step. Edit `index.html`, refresh the browser, and you are done.

## Contributing

Bug reports, ideas and pull requests are welcome. Please open an [issue](https://github.com/fiozxr/markdown-aloud/issues) first for anything big. When you report a bug, include your browser, your device, which provider you used, and the message shown in the settings panel. Never include your API key.

## Credits

Built with [marked](https://marked.js.org/), [DOMPurify](https://github.com/cure53/DOMPurify), and the [Newsreader](https://fonts.google.com/specimen/Newsreader) and [JetBrains Mono](https://www.jetbrains.com/lp/mono/) fonts. Voices are provided by [Sarvam AI](https://www.sarvam.ai/) and [ElevenLabs](https://elevenlabs.io/). WriteAloud is an independent project and is not affiliated with or endorsed by either company.

## License

[MIT](LICENSE) © 2026 WriteAloud contributors
