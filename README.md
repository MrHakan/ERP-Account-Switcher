# ERP Account Switcher

A Chrome extension for ship crews of Geden Lines that switches between the vessel account and crew accounts on the company's ERP, GMS and FORM web portals in one click, using the weekly login-token Word files.

[![Downloads](https://img.shields.io/github/downloads/MrHakan/ERP-Account-Switcher/total?style=for-the-badge&logo=github&label=downloads&color=2563eb)](https://github.com/MrHakan/ERP-Account-Switcher/releases)
[![Latest release](https://img.shields.io/github/v/release/MrHakan/ERP-Account-Switcher?style=for-the-badge&include_prereleases&label=release&color=1f2937)](https://github.com/MrHakan/ERP-Account-Switcher/releases/latest)
![Chrome](https://img.shields.io/badge/chrome-manifest%20v3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue?style=for-the-badge)](LICENSE)

> Built for the portals at `app.gedenlines.com`, `gms.gedenlines.com` and
> `form.gedenlines.com`. It does nothing on other sites. Independent tool, not an
> official Geden Lines product.

## Features

- **One-click switching**: click an account card and the extension logs the current user out, opens the login page and fills username, password and token, then submits the form
- **Reads the token files you already get**: parses the vessel token file (`TOKEN*.docx`) and the weekly crew token table (`WEEKLY CREW TOKENS*.docx`) locally in the browser with JSZip
- **Crew list** with rank, name, e-mail and token, plus search by rank, name or e-mail and pinning of frequent accounts to the top
- **Reload from disk**: the ⟳ button re-reads the same Word files after a new weekly token arrives, without picking them again
- **Inline token editing**: editing a token on a card also writes the new value back into the source Word file (Chrome asks for permission the first time)
- **Stale-token warning** once a loaded file is older than 7 days
- **Portal-aware**: knows the login and logout routes of ERP, GMS and FORM; FORM logins go through the ERP sign-in and return to FORM's home page afterwards
- Quick buttons to open ERP, GMS and FORM, and a theme toggle (red / blue)

## Download and install

1. Download `erp-account-switcher-vX.Y.Z.zip` from the [latest release](https://github.com/MrHakan/ERP-Account-Switcher/releases/latest) and unzip it.
   The release also has a Word user guide, *Account Switcher - Installation and User Guide.docx*.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the unzipped folder.

To update, replace the old folder with the new one and press the reload arrow on the extension card in `chrome://extensions`.

Works in Chrome and other Chromium browsers that support Manifest V3 and the File System Access API (for example Edge).

## Usage

1. **Files** tab: click or drop the vessel token file and the crew token file.
   To make a token file, open the token e-mail from ERP, copy all the text, paste it into a blank Word document and save it as `.docx`.
2. **Vessel Credentials** tab: enter the vessel username and password and save.
3. Open one of the portals in the current tab.
4. **Accounts** tab: click the vessel account or a crew member to switch to that account.

### Expected file format

- **Vessel file**: the token is taken from text that looks like `... is : ABC12345` (5-12 letters or digits).
- **Crew file**: a Word table whose first row is a header; each following row needs at least five columns in this order: rank, name, e-mail, password, token.

## Privacy and security

- Files are parsed inside the extension; nothing is sent to any server other than the portal you log in to.
- Account data (including passwords and tokens) is kept in the extension's `chrome.storage.local`, which is not encrypted. Only install it on a computer you trust.
- Permissions: `storage`, `activeTab`, `scripting`, and host access to the three Geden Lines portals only.

## Project structure

| File | Purpose |
| --- | --- |
| `manifest.json` | Manifest V3 definition, version and permissions |
| `popup.html` / `popup.js` | The popup UI: accounts, files, credentials, token parsing and editing |
| `content.js` | Runs on the portals; fills the login form and handles redirects after logout/login |
| `background.js` | Keeps the toolbar icon in sync with the theme |
| `jszip.min.js` | JSZip, used to read and write `.docx` files |

## Releases

Releases are automated: bumping `version` in `manifest.json` on `main` runs
`.github/workflows/release.yml`, which validates the extension, zips it and publishes a GitHub release.

## License

GPL-3.0. See [LICENSE](LICENSE).
