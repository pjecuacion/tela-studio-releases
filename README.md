# tela studio for Windows (early release)

Make AI video clips with sound on your own PC, with the MiniMax H3 models. Free. Nothing is uploaded: your
prompts, pictures and videos stay on your PC.

**Download:** [tela-studio-setup.exe](https://github.com/pjecuacion/tela-studio-releases/releases/latest/download/tela-studio-setup.exe) (about 55 MB). More about the app: https://princeapps.app/tela-studio

This is an early release. It has been tested on one PC only; please expect rough edges.

### What you need
- Windows 11, 64-bit.
- An NVIDIA graphics card. **Tested only on an RTX 5090 (32 GB).** Smaller cards may be slow or may not work;
  we have not tried them yet.
- About 65 GB of free disk space for the models (the app shows the exact size before it downloads anything).
- An internet connection for the first set-up only.

### What the installer does and does not do
- It installs only the app (its window and controls), for your Windows user, without administrator rights.
- It does **not** contain the AI models, the tela engine or ffmpeg. On first start, the Setup window either
  finds copies you already have (for example a ComfyUI models folder) or downloads them from their makers' own
  pages, checks every file, and lets you pause and carry on.
- Windows may say "unknown publisher" because the installer is not signed yet. Choose "More info", then
  "Run anyway", if you trust this download.

### Rules you accept (short version; the app shows the full text)
- The models come under the **MiniMax H3 Community License**. It does **not** cover use in the European Union,
  the United Kingdom, the Republic of Korea or the United States of America.
- Do not copy a real person's face or voice without their consent.
- Say that your videos are AI-made when you post or share them.
- No content that exploits or harms minors, no harmful false information, no harassment, no fake reviews.
- Do not use the models or their output to train another AI model.
- You are responsible for what you make. The app comes with no warranty.

### Credits
tela studio runs on the [tela engine](https://github.com/sfumato-ai/tela) by Sfumato and the
[MiniMax H3 models](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE) by MiniMax. It is a separate
app, and it is not made or endorsed by either of them. Full list of parts and licences: "About, rules and
licences" inside the app.

### Report a problem or misuse
Email hello@princeapps.app

### Check your download (optional)
Each release lists the SHA-256 checksum of the installer. In PowerShell: `Get-FileHash tela-studio-setup.exe`.

### What is in this repository
Only the download page, the terms of use (`EULA.txt`) and the licences of the parts tela studio uses (`licences/`).
The installer is under Releases. The app's source code is not published.
