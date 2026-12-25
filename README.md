<p align="center"><img src="Resources/AppIcon-readme.png" width="112" alt="Kitty Finder icon"></p>

<h1 align="center">Kitty Finder</h1>

<p align="center"><b>Your whole Google Drive in Finder, without filling up your Mac.</b></p>

<p align="center">
  <a href="https://github.com/redwan-cpp/Kitty-finder/releases/latest">Download</a> ·
  <a href="https://kittydock.vercel.app">Website</a> ·
  <a href="docs/setup.md">Setup guide</a> ·
  <a href="docs/how-it-works.md">How it works</a>
</p>

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/redwan-cpp/Kitty-finder@main/docs/media/kitty-finder-intro.mp4"><img src="docs/media/kitty-finder-intro.gif" width="720" alt="Kitty Finder intro: a Mac that is almost full gets its whole Google Drive in Finder while using 0 GB, and an 18 GB video plays at once"></a>
  <br>
  <sub><a href="https://cdn.jsdelivr.net/gh/redwan-cpp/Kitty-finder@main/docs/media/kitty-finder-intro.mp4">Watch the 30-second intro with sound</a></sub>
</p>

A Mac's storage can't be upgraded, and classic sync apps make it worse by copying the cloud onto your disk. Kitty Finder is a free, open-source menu bar app that shows your Google Drive as a normal drive and downloads a file only when you open it.

## Features

| | |
|---|---|
| **Opens on demand** | Large files download only the parts being read, so videos start without a full download. |
| **Keeps space free** | You set a limit for downloaded copies (10 GB by default). The least recently used are cleared automatically and stay in the cloud. |
| **Saves instantly** | Saving finishes at disk speed, and uploads happen in the background. |
| **Works offline** | Right-click a folder and choose **Keep Offline**. Your edits upload when you reconnect. |
| **Several accounts** | Each Google account appears as its own drive. |
| **Private** | The app talks directly to Google. There is no Kitty Finder server, account or analytics, and sign-ins are stored encrypted. |
| **No system changes** | No kernel extension and no admin password. |

## Install

You need macOS 14 or later, on Apple silicon or Intel.

1. Download the latest zip from [Releases](https://github.com/redwan-cpp/Kitty-finder/releases/latest) and drag **Kitty Finder** into **Applications**.
2. Open it. The app isn't signed with a paid Apple Developer ID, so macOS blocks it the first time. Go to **System Settings → Privacy & Security** and click **Open Anyway**.
3. Click **Add Google Drive…** and sign in. Google also shows a "hasn't verified this app" screen; click **Advanced** to continue.

The [setup guide](docs/setup.md) covers building from source, updating, uninstalling and troubleshooting.

## How it works

Kitty Finder is a native SwiftUI and AppKit app around [rclone](https://rclone.org), which serves each drive to Finder through macOS's built-in NFS client.

Stock rclone wasn't enough for a good Finder experience, so the project carries [five patches](patches/rclone), including offline folders and a fix for a race that left ghost copies on Google Drive. The patches come with their own Go tests.

Settings are chosen by [benchmarking a real drive](spike/bench.py). Uploading 100 small files took 35 seconds, down from 80 with rclone's defaults. [Read the technical details](docs/how-it-works.md).

## Good to know

- The first open of a file takes about a second, and deleting takes about a second per file. Both are limited by Google's response time.
- Changes made elsewhere appear within about a minute.
- **Icon** and **Gallery** views download photos to draw previews. **List** view avoids that.
- Google Docs, Sheets and Slides open in your browser.

## Development

```bash
git clone https://github.com/redwan-cpp/Kitty-finder.git
cd Kitty-finder
scripts/build-rclone.sh   # builds the patched rclone (needs Go)
scripts/test.sh           # runs the unit tests
scripts/bundle.sh         # builds the app
```

To sign in from your own build, you also need a free [Google client](docs/google-setup.md).

**Next:** Dropbox and OneDrive support, then Apple's File Provider API.

Issues and pull requests are welcome. Please include a test that fails without your fix.

## License

[MIT](LICENSE). Kitty Finder bundles rclone, which is also MIT-licensed. See [NOTICE](NOTICE).
