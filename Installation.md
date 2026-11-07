**English** · [简体中文](安装)

# Installation

Download the files from the [latest release](https://github.com/rivenhere/islet/releases/latest). Islet isn't on the Chrome Web Store or Firefox Add-ons, so it's installed by hand.

## Chrome / Edge: unpacked zip (every system)

1. Download `islet-vX.Y.Z-chrome.zip` and unzip it somewhere permanent.
2. Open `chrome://extensions` (Edge: `edge://extensions`) and turn on **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.

Keep the folder in place: the browser loads Islet from it. To update, replace the folder's contents with the new version and click the reload icon on Islet's card.

## Chrome / Edge: packed `.crx` (best on Linux)

1. Download `islet-vX.Y.Z-chrome-crx.zip` and unzip it to get the `.crx` file.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Drag the `.crx` file onto that page.

The browser keeps its own copy, so you can delete the files afterwards.

> Don't open a `.crx` straight from a download link. Chrome then tries to install it from the download and rejects it with `CRX_REQUIRED_PROOF_MISSING`, because it only installs downloaded `.crx` files from the Chrome Web Store. On Windows and macOS, Chrome may also disable a `.crx` installed by drag and drop; use the unpacked zip there.

## Firefox

1. Download `islet-vX.Y.Z-firefox.zip` and unzip it.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on** and select `manifest.json` inside the folder.

Firefox removes temporary add-ons when it restarts, so you'll need to load it again after each restart.

## After installing

Open a new tab: Islet replaces the browser's new tab page. On first use it picks your browser's language if it's English, Simplified Chinese or Japanese, and English otherwise. You can change it in [Settings](Settings).
