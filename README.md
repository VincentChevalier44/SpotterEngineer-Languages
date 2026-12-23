<p align="center"><img src="docs/banner.jpg" width="100%" alt="SpotterEngineer language packs: radio voices and interface texts in French, Italian, Spanish and German, English built in. Install from the app settings window, no restart required."></p>

# SpotterEngineer — Language packs

Language packs for [SpotterEngineer](https://github.com/VincentChevalier44/SpotterEngineer), the voice spotter and race engineer for Assetto Corsa (requires [AdvancedIA](https://github.com/VincentChevalier44/AdvancedIA)).

The app itself ships in **English**. Each pack adds one language: the interface texts and the radio voices (engineer and spotter). Packs need SpotterEngineer **Beta 2.3.0** or later.

❤️ **Support my work:** SpotterEngineer and its packs are free. If you enjoy them and want to support their development, you can support me on Patreon: [WHK Racing](https://www.patreon.com/cw/WHKRacing). Thank you!

<p align="center"><a href="https://www.patreon.com/cw/WHKRacing" target="_blank"><img src="docs/patreon.gif" alt="Support SpotterEngineer on Patreon" width="70%"></a></p>

## Available languages

| Language | Code | Voices | Latest pack |
|---|---|---|---|
| Français | FR | Original voices, engineer and spotter (Qwen3-TTS) | see [Releases](https://github.com/VincentChevalier44/SpotterEngineer-Languages/releases) |
| Italiano | IT | Original voices, engineer and spotter (Qwen3-TTS) | see [Releases](https://github.com/VincentChevalier44/SpotterEngineer-Languages/releases) |
| Español | ES | Original voices, engineer and spotter (Qwen3-TTS) | see [Releases](https://github.com/VincentChevalier44/SpotterEngineer-Languages/releases) |
| Deutsch | DE | Original voices, engineer and spotter (Qwen3-TTS) | see [Releases](https://github.com/VincentChevalier44/SpotterEngineer-Languages/releases) |

English is built into the app and has no pack.

Since the 1.1.0 packs (December 2026), every voice is an original voice made offline with Qwen3-TTS (Apache 2.0): voices designed from a description, no real person cloned, each call with its own tone (calm, urgent, motivating, disappointed).

## Installing a pack

**From the app (recommended).** Open SpotterEngineer's settings window, tab **Radio & voice › Languages**, and click **Install** next to your language. The pack downloads even while you drive and installs as soon as the car is stopped or the game is paused; no restart. Then click **Use** (or pick the language in the header). When a newer pack is published for the language you use, the header shows **Update …**.

**By hand.** Close the game, download `SpotterEngineer-<CODE>-<version>.zip` from the [Releases page](https://github.com/VincentChevalier44/SpotterEngineer-Languages/releases) (a `.sha256` file is next to it), and extract it into the `assettocorsa` root folder (it contains `apps/lua/SpotterEngineer/lang/<CODE>/` and `apps/lua/SpotterEngineer/vox/<CODE>/`), or drag it onto Content Manager.

**Removing a language.** **Radio & voice › Languages**, **Remove** (confirmed by a second click), or delete `lang/<CODE>` and `vox/<CODE>` in the app folder with the game closed.

## What a pack contains

- `lang/<CODE>/pack.txt`: a plain UTF-8 text file, one `key=value` per line: interface texts (`ui.*`), radio phrases (`clip.*`), written-only notes (`note.*`), number rules (`rule.*`), voices used (`meta.*`). It is data only: the app never runs anything from a pack.
- `vox/<CODE>/`: the voice clips (MP3 named `.wav`, 24 kHz mono, radio effect), with the spotter's female copies in `vox/<CODE>/F/`.

- `vox/<CODE>/VOICE_CLIPS.md`: the list of every clip of the language, with its file name and text.

**Your own voices.** With the game closed, replace any clip with your own recording under exactly the same name (keep the `.wav` name; WAV or MP3 content both play); the spotter's versions are in `F/`. A pack update puts the original clips back: keep a copy of yours.

The app checks the SHA-256 digest of every pack and refuses any file outside these two folders. A text a pack lacks shows in English; a missing clip leaves the call written on the overlay radio only.

## Adding or improving a language

Corrections from native speakers are welcome (open an issue or a pull request). To add a language:

1. Copy [`packs/template.txt`](packs/template.txt) (the complete English text, with the rules explained at the top) to `packs/<CODE>/pack.txt` and translate every value. Keep the keys, and keep every `%s` / `%d` placeholder in the same order. Radio phrases (`clip.*`) are also read aloud by the voice: keep them short, as said on a real race radio.
2. In the SpotterEngineer repository: `python tools/langpack.py check <pack.txt>` checks the keys, placeholders and rules; `python tools/generer_voix.py --pack <pack folder>` generates the clips; `python tools/langpack.py build <pack folder> <output>` builds the zip and its `.sha256`.
3. Each pack is published as its own release, tag `<code>-<version>` (for example `it-1.0.0`), with `SpotterEngineer-<CODE>-<version>.zip` and `SpotterEngineer-<CODE>-<version>.sha256`.

The voice clips are not kept in this repository's files: they are in each release's zip.
