# Third-party parts used by tela studio

tela studio is a page and helper that starts other people's software and models. Each part keeps its own licence.

| Part | What it does | Licence | Where it comes from |
|---|---|---|---|
| MiniMax H3 models and add-ons made from them (FastVideo, FastH3, pi-H3 1.5, Pika Flex) | make the video and sound | MiniMax H3 Community License Agreement (`MINIMAX_H3_LICENSE.txt`, `NOTICE.txt`) | https://huggingface.co/MiniMaxAI/MiniMax-H3 |
| Qwen3-VL 32B text model | reads the prompt | Apache License 2.0 | https://github.com/QwenLM/Qwen3-VL |
| tela | the engine that runs the models | Sfumato Source-Available Community License 1.0 (`TELA_LICENSE.txt`) | https://github.com/sfumato-ai/tela |
| FFmpeg | cuts and joins sound and video | LGPL 2.1 or later, or GPL, depending on the build installed | https://ffmpeg.org |
| Whisper large-v3-turbo, faster-whisper, CTranslate2 | find the words in a recording | MIT | https://github.com/SYSTRAN/faster-whisper |
| FastAPI, Starlette, Pydantic | the app's local web server | MIT, BSD-3-Clause, MIT | https://fastapi.tiangolo.com |
| Uvicorn, HTTPX | the app's local web server and its calls to tela | BSD-3-Clause | https://www.uvicorn.org, https://www.python-httpx.org |
| NumPy | sound maths | BSD-3-Clause | https://numpy.org |
| Archivo | the typeface of the page (its licence is in `static/fonts/OFL.txt`) | SIL OFL 1.1 | https://github.com/Omnibus-Type/Archivo |
| Pillow | reads and resizes pictures | MIT-CMU | https://python-pillow.org |
| pywebview, pythonnet, clr-loader, bottle, proxy-tools | the app's own window | BSD-3-Clause, MIT, MIT, MIT, MIT | https://pywebview.flowrl.com |
| Microsoft Edge WebView2 (part of Windows) | draws the app's window | Microsoft software licence | https://developer.microsoft.com/microsoft-edge/webview2 |
| Python, PyInstaller start-up code | run the app | PSF License 2.0; GPL 2.0 with an exception that allows any app | https://www.python.org, https://pyinstaller.org |
| python-multipart | file uploads | Apache License 2.0 | https://github.com/Kludex/python-multipart |

tela studio does not include the model files. You download them yourself, or the app downloads them for you, from
their own pages, under the licences above.
