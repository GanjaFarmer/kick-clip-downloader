# Kick Clip & VOD Downloader

A Chromium Manifest V3 extension (`v1.0.7`) that saves Kick videos locally as MP4 files directly in your browser.

## Install

- **Chrome, Edge, Brave, Opera, Vivaldi:** [Chrome Web Store](https://chromewebstore.google.com/detail/chmophnhkmglmpajbngdakjilfkhdhke)
- **Firefox:** [Firefox Add-ons](https://addons.mozilla.org/en-US/firefox/addon/kick-clip-downloader/)
- **Manual install:** `kick-clip-downloader-v1.0.7.zip` from [GitHub Releases](https://github.com/GanjaFarmer/kick-clip-downloader/releases) — see *Loading Unpacked Locally*.

## How Kick Media Is Captured

Kick clips and past broadcasts deliver media over HLS playlists and CDN video streams. The extension inspects the active Kick page, surfaces detected streams with quality options, and merges segments locally into an MP4 file.

### What It Does

- **Clips & VODs:** download Kick clips and recorded streams directly from kick.com pages.
- **Quality selection:** choose the resolution you want before starting the download.
- **In-browser remuxing:** segments are joined locally in your browser—no external conversion servers.
- **Live progress & notifications:** track download progress from the toolbar popup.

## Repository Layout

```text
.
├── extension/                     # Unpacked MV3 extension (load this folder directly)
│   ├── manifest.json              # v1.0.7
│   ├── background-enhanced.js     # Service worker and download handling
│   ├── popup.html                 # Toolbar popup and account activation
│   └── icons/
├── scripts/package-extension.mjs  # Manifest validator and ZIP release packager
├── CHANGELOG.md
└── LICENSE
```

## Loading Unpacked Locally

1. Download `kick-clip-downloader-v1.0.7.zip` from [GitHub Releases](https://github.com/GanjaFarmer/kick-clip-downloader/releases), or build it from this checkout:
   ```bash
   node scripts/package-extension.mjs
   ```
2. Extract the archive to a local folder (or point your browser directly at `extension/`).
3. Open `chrome://extensions`, enable **Developer mode**, click **Load unpacked**, and select the folder.
4. Open Kick, sign in if required, and use the toolbar popup to download videos you have access to.

## Permissions

- **Host permissions:** `https://api.github.com/*`, `https://auth.serp.co/*`, `https://kick.com/*`, `https://*.kick.com/*`
- `downloads`
- `activeTab`
- `storage`
- `notifications`
- `contextMenus`
- `tabs`
- `scripting`
- `offscreen`
- `declarativeNetRequest`

## Links

- Product page: https://apps.serp.co/kick-clip-downloader
- Support: https://serp.store/support
- Privacy policy: https://apps.serp.co/privacy
