## Rushes 0.3.1

[Download the Windows installer](https://github.com/dynumo/Rushes-Releases/releases/download/v0.3.1/Rushes-Setup-x64.exe) or choose a portable archive. Existing Windows users can run `rushes update install` in a terminal. Close Rushes before continuing through Setup.

- **Type accents with AltGr.** On Windows, characters typed with AltGr, such as fadas on the Irish and UK Extended layouts, now appear instead of being ignored.
- **Character extensions in any case.** `MAE (cont'd)` is now read as a speaker, like `MAE (V.O.)`. This corrects FDX export, print layout, page counts and `/check`.
- **(MORE) and (CONT'D).** A speech that runs over a page break now carries on under the speaker's name, as screenplay pages expect.
- **Redo.** `/redo` or Ctrl+Y restores what `/undo` or Ctrl+Z reversed, until you make another change.
- **Safer Esc.** At take review, Esc now asks before quitting. Press it again to quit with the take kept on disk.
- **Word chapters in any language.** Heading 1 is recognised in manuscripts saved by non-English versions of Word.
- **Fixes.** A scene heading after an empty scene now starts its own card. A damaged settings file is set aside instead of stopping Rushes from opening. Mistyped numbers explain what is expected. `--room` and `--provider` work in either order.
- **Network.** `RUSHES_API_KEY` is only sent to a remote server over https. Remote servers now work through proxies such as `HTTPS_PROXY`. `/timeout` now limits the gap between Codex updates rather than the whole request.

Windows builds are unsigned. The macOS build is for Apple silicon and is unnotarised. The Linux build is for x86-64. Back up important projects before updating. [Quick start](https://github.com/dynumo/Rushes-Releases#first-scene).
