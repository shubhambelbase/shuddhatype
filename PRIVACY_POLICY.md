# ShuddhaType Privacy Policy

**Effective Date:** 2026-11-28  
**Applies to:** ShuddhaType Web Playground PWA (`@shuddhatype/web`), ShuddhaType Browser Extension for Chrome, Edge, and Firefox (`@shuddhatype/extension`, v0.3.0), and ShuddhaType Windows Desktop (`v0.3.0`).

## 1. Zero Data Collection & Offline Execution

ShuddhaType performs **all transliteration, Nepal Academy orthography checking (`varnavinyas` WebAssembly), and Unicode <-> Preeti conversion 100% locally on your device**:

- **No keystroke logging or transmission:** Text typed into web pages, textareas, Google Docs, or the ShuddhaType editor never leaves your browser.
- **No external API calls:** The runtime web app and browser extension contain zero telemetry, analytics, ads, crash reporting, or cloud transliteration endpoints.
- **No user accounts:** ShuddhaType does not collect names, email addresses, IP addresses, browsing history, or cookies.

## 2. Local On-Device Storage Only

All state stays strictly inside your browser profile on your device:

- **Extension (`chrome.storage.local` / `browser.storage.local`):** Saves your UI theme preference (`auto`/`light`/`dark`), input/output modes, active orthography style profile, per-site pause list (`disabledHosts`), and any custom words you explicitly teach or accept.
- **Web App (`localStorage` / `IndexedDB`):** Saves your personal dictionary words locally inside your browser.

Uninstalling the extension or clearing site data permanently removes all locally saved preferences and custom words.

## 3. Permission Justifications (MV3 Extension)

- `storage`: Persist settings and personal dictionary locally across browser sessions.
- `activeTab`: Inspect the current tab hostname so the user can pause/resume ShuddhaType per website cleanly.
- `contextMenus`: Provide right-click access to toggle ShuddhaType or open the Side Studio.
- `sidePanel` *(Chrome/Edge)* / `sidebar_action` *(Firefox)*: Open the built-in ShuddhaType Side Studio workbench.
- `clipboardWrite`: Support explicit user clicks on **Copy** / **Copy Preeti** buttons inside the Side Studio.
- `<all_urls>` content script: Enable inline Romanized Nepali typing and orthography checks inside editable fields on websites the user chooses to type on (pausable per domain at any time).

## 4. Contact

ShuddhaType is open-source software (`GPL-3.0-or-later` apps, `MIT`/`Apache-2.0` core engines). Questions or security reports can be filed via the project repository issue tracker.
