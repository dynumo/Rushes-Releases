# Rushes

Write a screenplay in the terminal. Work by hand, plan a story with a local model, or start from a manuscript. Each project keeps the script, scene cards, story bible and revision history together.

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
2. Press **F2** to browse projects, or type `/new My-Film` to start one.
3. Press **F3** to write a new scene. Start with a heading such as `EXT. HARBOUR - DAWN`, leave a blank line and add the action. **Ctrl+S** saves it.
4. Use `/read` to see the draft and `/export` to create Fountain, FDX, print HTML and other working files. **F1** opens the guide.

The Windows shortcut starts in `%USERPROFILE%\Rushes`. The default project is `Rushes-room` inside your working folder. The full guide is in the download.

## Optional model connection

The editor works offline. For AI features, run an OpenAI-compatible model server and use `/settings` to check the address. The default is `http://127.0.0.1:8080/v1`. Use `/models` to list available models and `/model ID` to select one. No model is bundled.

Use `/ask` to brainstorm or `/plan` to propose a scene board. You can import a DOCX, TXT or Markdown manuscript with `/novel PATH`. Import happens locally. **Analysis sends the text to your chosen server.** Check that address before sending private work.

## Updates

Use `/update` for a one-off check or `/update on` for a daily check when opening the desk. Use `/update off` to disable checks. On Windows x64, `/update install` verifies and opens Setup for a newer version. Close the old desk before continuing. On macOS and Linux, follow the release link to download a new archive.

Update checks are optional and off by default. They contact GitHub without sending project data or model credentials.
