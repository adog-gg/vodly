<p align="center"><img src="docs/banner.jpg" alt="VODLY: highlights and TikTok clips from your gaming VODs" width="100%"></p>

<p align="center">
  <b>Drop in a stream recording. VODLY finds the best moments, adds subtitles,<br>and makes vertical clips ready for TikTok, Shorts and Reels.</b><br>
  Free. Runs on your own Windows PC. Your videos are never uploaded.
</p>

<p align="center">
  <a href="https://github.com/ttvadrianf23/vodly/releases/latest"><img src="https://img.shields.io/github/v/release/ttvadrianf23/vodly?label=Download%20for%20Windows&style=for-the-badge&color=ffb454&labelColor=05070e" alt="Download for Windows"></a>
</p>

<p align="center"><img src="docs/demo.gif" alt="VODLY finding highlights and making a vertical clip with subtitles" width="300"></p>

## What it does

1. **Drop in your recording.** An OBS recording, a stream VOD, any gameplay video. VODLY reads it where it is and never changes it.
2. **VODLY goes through every minute.** It listens for gunfights, explosions, laughing and shouting, reads what everyone says, and watches for menus and dead time.
3. **You get the highlights, scored.** The best moments come first, each with a score, so you can see what's worth posting.
4. **Export.** Vertical clips with subtitles burned in, or the whole stream with the boring parts cut out for YouTube.

## Features

- **Highlights found for you.** Each one gets a score and says why it was picked (shots, a sudden loud moment, a big reaction).
- **Subtitles for everyone who talks.** Each voice gets its own colour, also your friends on Discord. Words light up as they're said, with animations like Pop and Bounce.
- **Vertical clips in one click.** Blurred background, cropped to fill the screen, or your facecam on top.
- **Cleaned VOD.** The whole stream with menus, loading screens and long quiet stretches cut out.
- **Uses your OBS audio tracks.** If you record your mic, Discord and the game on separate tracks, VODLY uses them for cleaner subtitles.
- **Change anything.** Trim clips, rename them, fix a word in the subtitles, turn a voice off.
- **Keeps your PC tidy.** Your recordings are never copied, and "Free up space" shows what takes room.
- **Updates itself.** VODLY tells you when there's a new version and installs it for you.
- **Optional AI titles.** If you have [Ollama](https://ollama.com) installed, VODLY also writes a title and a description for each clip, on your PC.

## Screenshots

<table>
  <tr>
    <td><img src="docs/home.jpg" alt="Your recordings"></td>
    <td><img src="docs/process.jpg" alt="VODLY going through a recording"></td>
  </tr>
  <tr>
    <td align="center">Your recordings, newest first</td>
    <td align="center">Going through a recording, step by step</td>
  </tr>
  <tr>
    <td><img src="docs/clips.jpg" alt="Highlights with scores"></td>
    <td><img src="docs/voices.jpg" alt="Subtitles with a colour for each voice"></td>
  </tr>
  <tr>
    <td align="center">Highlights, best first</td>
    <td align="center">A colour for each voice</td>
  </tr>
  <tr>
    <td colspan="2"><img src="docs/export.jpg" alt="Exporting a vertical clip"></td>
  </tr>
  <tr>
    <td colspan="2" align="center">Vertical export with subtitles, previewed before you export</td>
  </tr>
</table>

## Install

1. Download **`VODLY-Setup-<version>.exe`** from the [latest release](https://github.com/ttvadrianf23/vodly/releases/latest).
2. Open it. Windows may show **"Windows protected your PC"**, because VODLY is new and not yet signed. Click **More info**, then **Run anyway**.
3. The first time VODLY opens, it downloads its AI files once: about 2.4 GB, or about 3.7 GB with an NVIDIA graphics card. After that it works offline.

## What your PC needs

- Windows 10 (version 1809 or newer) or Windows 11, 64-bit.
- Room for the AI files (up to about 3.7 GB), plus a preview copy of each recording (about a third of its size).
- An NVIDIA graphics card makes it much faster, but it isn't required: VODLY also runs on the processor, just slower. On an NVIDIA card, an 8-minute recording was done in under 3 minutes.

## Private by design

Everything happens on your own PC. Your recordings, voices and clips are never uploaded anywhere. VODLY only goes online to download its AI files the first time and to check for updates.

## Questions and bugs

Found a bug or have an idea? [Open an issue](https://github.com/ttvadrianf23/vodly/issues).

VODLY uses FFmpeg, Whisper, CLIP, WeSpeaker and PANNs. Their licences come with the app.
