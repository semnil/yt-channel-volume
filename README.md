# YT Channel Volume

[![codecov](https://codecov.io/gh/semnil/yt-channel-volume/graph/badge.svg)](https://codecov.io/gh/semnil/yt-channel-volume)

Chrome extension (Manifest V3) that balances YouTube volume per channel. With LUFS auto-apply on, it brings each video to a target loudness (Target LUFS) from the loudness YouTube measures for it, and follows a live stream's loudness while it is on air, where the player shows one it can use. Otherwise it applies the volume saved for the channel when you open a video.

> 日本語版は [README.ja.md](README.ja.md) を参照してください.

## Features

- **Per-channel volume memory**: Set it once, and the saved volume applies every time you open a video from that channel, unless LUFS auto-apply is adjusting it to a detected LUFS
- **Optimal volume from Content Loudness**: Reads the Content Loudness YouTube measures for each video and computes the optimal volume against the target LUFS. One click saves it to the channel
- **Per-channel LUFS auto-apply**: The popup shows only the switch for the kind you are watching, Video or Live, and it toggles per channel and kind. For a kind that is on, any video whose LUFS is detected is adjusted to Target LUFS. On a live stream on air it follows that stream's own loudness where the player's stats for nerds show one, and reads it again every second. Where they show none, or one too low to use, a stream on air plays the saved channel volume (see [Known limitations](#known-limitations))
- **Global defaults**: The settings page sets the LUFS auto-apply default separately for Video and Live. A channel and kind with no individual Auto setting inherits it
- **Separate volume for Live and Video**: Within one channel, live streams (archives included) and ordinary videos can hold different volumes
- **Manual volume**: Set 0–600 % from the slider or the preset buttons, except while Auto is applying a detected LUFS
- **Gain overlay**: Shows the gain in force next to the player's volume bar (toggled in Settings)
- **Settings shared across computers**: when you have turned on Chrome sync, Target LUFS, the global defaults, the display unit and the gain overlay are shared by every computer where you are signed in to Chrome with the same account and have the extension installed. With Chrome sync off, they stay on this computer. Saved channels stay on each computer
- **One gain per channel and kind**: Auto and manual both update that single gain. Turning LUFS auto-apply on where LUFS is detected applies and saves the gain that matches Target LUFS; turning it off goes on with the saved gain, and where no LUFS is detected, turning it on or off leaves the volume where it was. With no LUFS detected the popup marks Current as Fallback, and Saved Channels shows it in the form `Auto (70%)`
- **Japanese / English**: Follows the browser's language setting, and English for any other language
- **No external dependencies**: No npm packages, no CDN. All code written from scratch

## Screenshots

**Popup** — the Loudness / Suggested / Current readout, applying to the channel, and manual volume

![Popup with Loudness -18.2 LUFS, Suggested 63% and Current 63% cards, the apply-to-channel button, and the manual volume slider](docs/screenshots/popup_en.png)

**Settings** — Target LUFS, the display unit, and the list of saved channels

![Settings with Target LUFS -18, display unit %, and the saved channels laid out in a Video / Live two-column table](docs/screenshots/settings_en.png)

**Gain overlay** — the gain in force, shown next to the player's volume bar (on unless turned off in Settings)

![YouTube player controls with a 63% gain shown to the right of the volume bar](docs/screenshots/overlay_en.png)

The Japanese UI images are the `*_ja.png` files in the same directory.

## Setup

### 1. Install the extension

Install from the [Chrome Web Store](https://chromewebstore.google.com/detail/yt-channel-volume/hoagpdjnapnpdbmnemhcdfpdehgokaab)

> **To run the development build**: `chrome://extensions` → turn on Developer mode → **Load unpacked** and select this repository's folder

### 2. Use it

1. Open a video from the channel
2. Turn on **Auto-apply LUFS** in the popup for the kind you are watching, Video or Live
3. On a video whose LUFS can be detected, the gain that matches Target LUFS is applied automatically
4. On a live stream on air, where the player shows the stream's own loudness, it is followed and read again every second. The volume the loudness calls for is applied at once, lower or higher. Where no loudness can be read, or it is too low to use, the saved channel volume keeps applying. Where one can be read, turning **Auto-apply LUFS** off and on applies it at once

### 3. Settings

Open the settings page from the gear icon in the popup:

- **Target LUFS**: Reference level for the gain computed from Loudness (default: -18 LUFS)
- **Auto-apply LUFS for all channels**: The Video / Live starting value for channels with no individual setting (default: off)
- **Display unit**: % or dB
- **Gain overlay**: Overlays the gain value on the player (default: on)
- **Saved Channels**: Manage the list of saved channels

Everything above but the saved channels belongs to no channel. When you have turned on Chrome sync, it is shared by every computer where you are signed in to Chrome with the same account and have the extension installed; with Chrome sync off, it stays on this computer. The saved channels stay on each computer.

## How it works

```
page-bridge.js (MAIN world, document_start)
  → ytInitialPlayerResponse / fetch hook / YouTube player DOM
  → reads loudnessDb + a live stream's loudness + isLiveContent + channelId
  → relays them to content.js with postMessage

content.js (ISOLATED world, document_idle)
  → receives loudnessDb and a live stream's loudness over postMessage
  → with the channel's LUFS auto-apply on, computes and applies the gain that brings the video or live stream to Target LUFS
  → with it off, or with no LUFS detected, applies the saved channel gain
  → drives the volume through a Web Audio API GainNode
  → hands saving the channel settings to the service worker

background.js (service worker)
  → the one context that writes per-channel settings
  → prevents entries being dropped when several tabs read the same storage area and write it back
```

- YouTube's own volume slider is never touched
- At a gain of 1.0 (passthrough) the audio chain stays disconnected → avoids the Live Caption flicker
- YouTube's CSP forbids inline script, so loudnessDb extraction runs in the MAIN world from `page-bridge.js`
- The Loudness is the one of the audio the player is playing — the audio track, **Stable Volume** and **Voice boost** included, as the player's stats for nerds name it — and it is read again when the player switches that audio mid-video
- On a live stream on air, where the player's stats for nerds show the stream's own loudness, the Loudness is that one. YouTube has not normalized it, so the gain takes it to Target LUFS as it stands. While LUFS auto-apply is on it is read again every second, and the channel volume is saved again when it has moved 1 dB or more. While the volume is held below what the loudness calls for, nothing is saved. While the popup is open it is read every second, so the popup's Loudness and Suggested, and what **Apply to channel** and turning LUFS auto-apply on apply, are the latest; LUFS auto-apply itself goes on playing the level it read last until its own next read. Where the stats show no loudness for the stream, or one at or below -45.6 LUFS (a stream with no sound shows one far below that), LUFS auto-apply plays the saved channel volume. In the popup, a loudness at or below -45.6 LUFS takes the Loudness away; a read made for the popup that finds none leaves the Loudness it read last, which **Apply to channel** then applies. LUFS auto-apply's own read, made every second while it is on, takes the Loudness away where it finds none
- A channel volume saved from this version on is kept for the video's regular audio, and adjusted to the audio playing; a live stream on air, which has neither a Content Loudness nor **Stable Volume**, plays it as it is. A volume saved on a stream on air, or by an earlier version, plays as it is on every video until it is saved again where the video's Loudness is known

## Build

```bash
# Run tests
node test.js
node test-navigation.js
python3 test-screenshots.py

# Regenerate icons
python3 gen_icons.py

# Regenerate the screenshots (docs/screenshots/)
python3 gen_screenshots.py

# Compare the committed screenshots with what the code draws, without writing
python3 gen_screenshots.py --check

# Chrome Web Store zip
python3 pack.py
# → yt-channel-volume-<version>.zip
```

## File layout

```
yt-channel-volume/
├── manifest.json         # Manifest V3 settings
├── page-bridge.js        # MAIN world — loudnessDb and live stream loudness extraction
├── content.js            # ISOLATED world — gain management, channel detection
├── background.js         # service worker — single writer for the channel settings
├── utils.js              # shared constants and utilities (content/popup/options/service worker)
├── popup.html/js         # toolbar popup
├── options.html/js       # settings page
├── _locales/             # i18n (ja, en)
├── icons/                # extension icons (16/48/128 px)
├── docs/*.md             # what each script and file does, the design decisions, and every path that changes the gain with which of them save channel settings (en, ja)
├── docs/screenshots/     # screenshots for the README and the store listing (ja, en)
├── tools/*.sh            # what the release workflows run: the tag a merged version bump asks for, the tag check and the version check; and the check of the shared files against channel-volume-core
├── tools/fonts/          # M PLUS 1p (OFL), the face the screenshots are drawn in
├── tools/mutation/       # mutation sweeps that check the test suites catch changes to the code
├── test.js               # utils unit tests, packaging and README checks, the single-writer contract
├── test-navigation.js    # navigation and data integrity tests
├── test-screenshots.py   # tests for gen_screenshots.py's arguments, output directory and --check
├── gen_icons.py          # icon generation (Python pillow)
├── gen_screenshots.py    # screenshot generation (writes into docs/screenshots/)
├── pack.py               # zip packaging
├── core/common.js        # helpers shared with the sibling extensions, from channel-volume-core
├── core.json             # the commit of semnil/channel-volume-core the shared files are copies of
├── PRIVACY_POLICY.md     # privacy policy (EN)
├── PRIVACY_POLICY_JA.md  # privacy policy (JA)
├── README.md             # README (EN)
└── README.ja.md          # README (JA)
```

## Security

- No external network requests at all
- Saved channels are stored locally in `chrome.storage.local`. The settings that belong to no channel are stored in `chrome.storage.sync`, which Chrome carries between the computers where you are signed in to Chrome with the same account when you have turned on Chrome sync, and keeps on this computer when it is off; the extension itself sends them nowhere
- YouTube is the only origin it talks to (it runs as a content script)
- Every source file is published. No third-party dependencies
- See [PRIVACY_POLICY.md](PRIVACY_POLICY.md) for details

## Known limitations

- **createMediaElementSource**: Callable once per `<video>` element. It can conflict with other volume extensions
- **Shorts**: Videos on the `/shorts/` path are not handled
- **Content Loudness on live streams**: A stream that is on air carries no Content Loudness data. Its loudness is read from the player's stats for nerds instead, and the player does not always show one there. Where it shows none, or one too low to use (a stream with no sound), LUFS auto-apply has nothing to work from, and the saved channel volume plays (set it from the archive's Loudness, or with the manual volume); what the popup shows and **Apply to channel** applies then is in [How it works](#how-it-works). Where it shows one it can use, it is followed as [How it works](#how-it-works) describes

## License

MIT
