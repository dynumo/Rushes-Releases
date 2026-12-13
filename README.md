<img align="right" width="100" height="100" alt="Rushes lighthouse" src="./rushes.svg">

# Rushes

Write a screenplay in the terminal. Work by hand, plan a story with a local model or ChatGPT via Codex, or start from a manuscript. Each project keeps the script, scene cards, story bible and revision history together.

## Downloads

[**Install Rushes for Windows x64**](https://github.com/dynumo/Rushes-Releases/releases/latest/download/Rushes-Setup-x64.exe)

| Platform | Download | Open Rushes |
| --- | --- | --- |
| Windows x64 | [Setup](https://github.com/dynumo/Rushes-Releases/releases/latest/download/Rushes-Setup-x64.exe) | Start menu → Rushes. Leave the PATH option enabled to use `rushes` in a new terminal. |
| Windows x64 | [Portable ZIP](https://github.com/dynumo/Rushes-Releases/releases/latest/download/Rushes-Windows.zip) | Extract, then run `.\rushes.exe` in PowerShell. |
| macOS · Apple silicon | [Archive](https://github.com/dynumo/Rushes-Releases/releases/latest/download/Rushes-macOS.tar.gz) | Extract, open Terminal in the extracted folder and run `./rushes`. |
| Linux · x86-64 | [Archive](https://github.com/dynumo/Rushes-Releases/releases/latest/download/Rushes-Linux.tar.gz) | Extract, then run `./rushes` from the extracted folder. |

[All versions](https://github.com/dynumo/Rushes-Releases/releases) · [SHA-256 checksums](https://github.com/dynumo/Rushes-Releases/releases/latest/download/SHA256SUMS.txt)

These are early builds. Windows downloads have no publisher signature. The macOS build has no Apple notarisation. Keep a backup of important writing. Choose a named download above. The automatic GitHub source archives contain this distribution page and publishing files.

## First scene

1. Type `/demo` in a new, empty project to explore a short mystery set on the North Coast. Press **Tab** for the scene board.
2. Type `/new My-Film` for the project wizard. Pick a genre and compare ideas, develop a premise, paste a brief, import a novel or write by hand. Press **F2** for your projects and **F4** to resume setup.
3. Choose **5** in the wizard or press **F3** at the desk to write a new scene. Start with a heading such as `EXT. HARBOUR - DAWN`, leave a blank line and add the action. **Ctrl+S** saves it.
4. Use `/read` to see the draft and `/export` to create Fountain, FDX, print HTML and other working files. **F1** opens the guide.

The Windows shortcut starts in `%USERPROFILE%\Rushes`. The default project is `Rushes-room` inside your working folder. The full guide is in the download.

## Optional model connection

The editor works offline. No model is bundled. To use a local model, enable the OpenAI-compatible API in your model server. Press **F5**, type a number and press Enter. The list includes the server address. Check it before sending private text.

- Strata Desktop defaults to `http://127.0.0.1:47831/v1`. Rushes can read its local port settings and check the model list. Use `/detect` if the port changes, or `/connect URL` to specify an API base yourself.
- To use ChatGPT, install the [Codex CLI](https://developers.openai.com/codex/cli/) and run `codex login`. Press **F6** and choose **2**. This sends writing requests and project context to OpenAI for the session. Switch back with `/provider local`.
- **F7** searches English Wikipedia. Press Tab there for live web search through Codex. Only the research query is included. Read the sources and use Ctrl+S to keep selected notes.
- Use `/ask` to brainstorm. `/use` turns the latest chat reply into an editable brief in a project without a board or book. `/plan` proposes scenes. To adapt a manuscript use `/novel PATH` for DOCX, TXT or Markdown. Import happens locally. **Analysis sends the text to your selected provider.**

### Interrupted replies

Open the same room. Press **Ctrl+L** to continue, or **Ctrl+B** on a chat take to use it as a brief without another request. The previous take is backed up in `before-retry.json`. Rushes now leaves token limits to the local server by default. Use `/tokens N` to choose a cap and `/tokens auto` to remove it.

## Updates

Use `/update` for a one-off check or `/update on` for a daily check when opening the desk. Use `/update off` to disable checks. On Windows x64, `/update install` verifies and opens Setup for a newer version. Close the old desk before continuing. On macOS and Linux, follow the release link to download a new archive.

Update checks are optional and off by default. They contact GitHub without sending project data or model credentials.

## Licence

Copyright © 2026 Adam McBride. Rushes is free for personal and commercial use. You may sell your work. Please share the official download link. Redistribution and resale of the software require written permission. [Read the full licence](./LICENSE).
