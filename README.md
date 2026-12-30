# KuroGuard: downloads

KuroGuard is a free browser extension by Heldigames. It stops pop-ups and redirects you didn't ask for, warns you about scam sites, answers cookie questions with Reject, blocks ads and tidies your tabs. Everything is checked on your device.

**[Download the latest version](https://github.com/Heldigames-LTD/kuroGuard-releases/releases/latest)**

| Browser | File |
|---|---|
| Chrome, Edge, Brave, Vivaldi (119 or later, on a computer) | `browguard-<version>-chrome-edge.zip` |
| Firefox | Not yet: Firefox only installs extensions signed by Mozilla |

The file name still says "browguard", the name KuroGuard had before version 2.0.

## Install

1. Unzip the file into a folder you will keep. The browser runs KuroGuard from there, so don't move or delete it.
2. Open `chrome://extensions`, or `edge://extensions` in Edge.
3. Turn on **Developer mode**.
4. Click **Load unpacked** and choose the folder.

## Update

- **From 2.3.0 or later:** unzip over the old folder, then press the reload arrow on the KuroGuard card in `chrome://extensions`. Your settings stay.
- **From 2.2.0 or older, or from BrowGuard, once:** in Settings, General press **Export settings**, remove the old version, load the new folder, then press **Import settings…**.

## Check your download

Each release has a `SHA256SUMS.txt`. Compare it with the file you downloaded:

- macOS: `shasum -a 256 <file>`
- Windows (PowerShell): `Get-FileHash <file>`

## Help

Write to contact@heldigames.com with your browser, your KuroGuard version and the address of the page that went wrong. Leave out anything private in that address.

## Licence

KuroGuard is free to use. Copyright (c) 2026 Heldigames. This repository holds the downloads only, not the source code.

The ad rules come from the EasyList authors (GPL v3 / CC BY-SA 3.0). The scam-site list by HaGeZi (GPL v3) is downloaded by KuroGuard and is not part of the file. The licences of other components are in KuroGuard: Settings, General, Licences.
