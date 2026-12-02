# Install CapsWriter-Offline on Windows (i7-1245U)

Checked against the CapsWriter-Offline repo (commit 84912d5) and its v2.6 release on 2026-12-02.
Method II was test-run on Linux: dependencies install, the Qwen3-ASR q4_k model loads, and a test clip transcribes correctly.
Disk: about 2–5 GB.

**What you end up with:** hold **CapsLock** (or mouse side button X2), speak, release, and the
text is typed into the active window. Recognition is fully local. The engine is
**Qwen3-ASR-1.7B**, which handles Mandarin, Cantonese and 28 other languages.

> **Important:** CapsWriter's *Fun-ASR-Nano* model is the Chinese/English/Japanese version, **not**
> Fun-ASR-MLT-Nano, so it has **no Cantonese**. For Cantonese, use **Qwen3-ASR** (best) or
> **SenseVoice-Small** (fastest).

There are two ways to install it. Both give the same app, with the same windows, tray icon and hotkeys:

- **Method I: prebuilt .exe** (easiest, about 10 min). Pick this unless you want to review or change the code.
- **Method II: from source with uv** (about 30 min). You can read the code you run, and there's no prebuilt exe to trust.

**Are they the same version?** Almost. The release page says v2.6 was published on 30 May, but
its zips were replaced on 14 Sep 2026 (hence `-20260914` in the name). I compared the zip's bundled
source with the repo: the config files are identical and the code differs only by the newest commit
(84912d5, 14 Sep), a fix for dropped characters where long recordings are stitched together. The exe
bundles Python 3.13, while source runs on 3.14. All steps below apply to both.

After either method, do the shared steps: **A. model**, **B. configure**, **C. start**.

Commands are for **PowerShell** (Start → type `powershell` → Enter). Run them one line at a time,
and **keep the same PowerShell window open until a code block is finished**. Later lines reuse
variables such as `$zip`, which are lost if you close the window.

If `winget` is "not recognized" (some older Windows 10 installs), install **App Installer** from
the Microsoft Store (`ms-windows-store://pdp/?productid=9NBLGGH4NNS1`), then open a new PowerShell window.

---

## Method I: prebuilt .exe

### I-1. Install the runtime (one time)

```powershell
winget install --id Microsoft.VCRedist.2015+.x64 -e
winget install --id Gyan.FFmpeg -e        # only needed for transcribing audio/video files
```

### I-2. Download from GitHub and verify

Take the **full package** (server + client, Windows 10/11) from the official
[v2.6 release](https://github.com/HaujetZhao/CapsWriter-Offline/releases/tag/v2.6), not from a netdisk:

```powershell
$zip = "$env:USERPROFILE\Downloads\CapsWriter-Offline-20260914.zip"
curl.exe -L -o $zip https://github.com/HaujetZhao/CapsWriter-Offline/releases/download/v2.6/CapsWriter-Offline-20260914.zip
(Get-FileHash $zip -Algorithm SHA256).Hash
# must equal: 40A46100E2B221ED487D85AA923A38F8F722090BF1FA86975B701BACEAFBB6F4
Expand-Archive $zip -DestinationPath C:\ -Force      # the zip contains a CapsWriter-Offline\ folder
```

If you get "Access to the path ... is denied" (some managed PCs block writing to `C:\`), extract to
`$HOME` instead and use `$HOME\CapsWriter-Offline` as your install folder below.

If the hash doesn't match, delete the file and don't run anything from it.
If the release page shows a newer zip, use that zip's name and the sha256 shown next to it.

```powershell
cd C:\CapsWriter-Offline
Get-ChildItem start_*.exe
```

You should see `start_server.exe` and `start_client.exe`. The llama.cpp DLLs are already included.

### I-3. Security notes

- I checked this zip: the hash matches GitHub's, and its 30 llama.cpp DLLs are byte-identical to
  the official llama.cpp b10621 release.
- The exe is built by hand with PyInstaller. Two antivirus alerts were reported in the past
  (360, McAfee). They are probably false positives, but this is not proven.
- **Optional: test it first in Windows Sandbox**, a throwaway VM that is deleted when you close it.
  It needs Windows 11/10 **Pro**. Turn it on with
  `Enable-WindowsOptionalFeature -Online -FeatureName Containers-DisposableClientVM` in an
  Administrator PowerShell, then reboot. Copy the zip in and run it there.
- If SmartScreen shows "Windows protected your PC", click **More info → Run anyway** (only for the file you verified).
- In step B, set the server address to **127.0.0.1**.

Now continue with **A. Download a model**. Install folder = `C:\CapsWriter-Offline`.

---

## Method II: from source with uv

### II-1. Install the tools (one time)

```powershell
winget install --id Git.Git -e
winget install --id astral-sh.uv -e
winget install --id Microsoft.VCRedist.2015+.x64 -e
winget install --id Gyan.FFmpeg -e        # only needed for transcribing audio/video files
```

**Close PowerShell and open a new window**, then check:

```powershell
git --version
uv --version
```

If `winget` is unavailable, use uv's official installer:
`powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

### II-2. Get the source code

```powershell
cd $HOME
git clone https://github.com/HaujetZhao/CapsWriter-Offline.git
cd CapsWriter-Offline
git rev-parse --short HEAD      # note this version id, in case a later update breaks something
```

### II-3. Install Python and dependencies

The project needs **Python 3.14**. uv downloads it into the project automatically and doesn't touch
any other Python on the machine.

```powershell
uv sync --default-index https://pypi.org/simple
```

The author's lock file points to a Chinese PyPI mirror (Aliyun). `--default-index` downloads the
**same versions with the same checksums** from the official PyPI instead (verified). Plain `uv sync`
also works if the mirror is fast for you. The flag rewrites `uv.lock`, which matters for updates (section F).

### II-4. Add the llama.cpp engine (DLLs)

The repo pins llama.cpp **b10621, Vulkan, Windows x64**, from the official ggml-org release:

```powershell
$zip = "$env:TEMP\llama-b10621-vulkan.zip"
curl.exe -L -o $zip https://github.com/ggml-org/llama.cpp/releases/download/b10621/llama-b10621-bin-win-vulkan-x64.zip
(Get-FileHash $zip -Algorithm SHA256).Hash
# must equal: 2672D85BF87C8280D94DEE01EB6A86280046878F70A07D786A93637FA9081163
Expand-Archive $zip -DestinationPath .\core\server\engines\llama\bin -Force
Get-ChildItem .\core\server\engines\llama\bin\*.dll | Select-Object Name
```

The zip is flat, so the DLLs land directly in `bin\`. You need at least `ggml.dll`, `ggml-base.dll`,
`llama.dll` and `ggml-vulkan.dll`. Keep all the others too, such as `ggml-cpu-alderlake.dll`, which is the 1245U's CPU kernel.

Now continue with **A. Download a model**. Install folder = `$HOME\CapsWriter-Offline`.

---

## A. Download a model (both methods)

Run these **inside your install folder**. For the 1245U's integrated graphics the author
recommends **Qwen3-ASR-1.7B-q4_k** (1.31 GB):

```powershell
$url = "https://github.com/HaujetZhao/CapsWriter-Offline/releases/download/models/Qwen3-ASR-1.7B-q4_k.zip"
$zip = "$env:TEMP\Qwen3-ASR-1.7B-q4_k.zip"
curl.exe -L -o $zip $url
(Get-FileHash $zip -Algorithm SHA256).Hash
# must equal: 9B3D2A66A4A26A0404C32085EC838B7C482495A7827919A5AA674DE617C2757B
Expand-Archive $zip -DestinationPath .\models\Qwen3-ASR\Qwen3-ASR-1.7B -Force   # zip has no folder inside
Get-ChildItem .\models\Qwen3-ASR -Recurse -File | Select-Object FullName
```

The app expects exactly:
```
models\Qwen3-ASR\Qwen3-ASR-1.7B\qwen3_asr_encoder_frontend.onnx
models\Qwen3-ASR\Qwen3-ASR-1.7B\qwen3_asr_encoder_backend.onnx
models\Qwen3-ASR\Qwen3-ASR-1.7B\qwen3_asr_llm.gguf
```
The listing should show these three files (verified for q4_k), plus the folder's original `模型下载链接.txt`.

Other models from the [models release](https://github.com/HaujetZhao/CapsWriter-Offline/releases/tag/models):

| Zip | Size | Use | SHA256 (first 16 chars) |
|---|---|---|---|
| Qwen3-ASR-1.7B-q5_k.zip | 1.82 GB | a bit more accurate, slower | `F40040FE62A5EF0C` |
| Sensevoice-Small-ONNX.zip | 414 MB | fastest; zh/yue/en/ja/ko; into `models\SenseVoice-Small\` (expects `Sensevoice-Small-ONNX\`) | `3948B5761F12DB1C` |
| Qwen3-ForcedAligner-0.6B.zip | 597 MB | only for accurate .srt timestamps in file transcription | `8FA035DB150E1621` |

## B. Configure (both methods)

```powershell
notepad .\config_server.py
```
In `class ServerConfig` change:
```python
    addr = '127.0.0.1'          # was '0.0.0.0', which exposed the server to your whole network
    model_type = 'qwen_asr'     # or 'sensevoice'
```

```powershell
notepad .\config_client.py
```
```python
    addr = '127.0.0.1'          # already the default; just confirm it
    language = 'cantonese'      # or 'chinese', 'japanese', 'korean' ... ('auto' only works with SenseVoice)
    save_audio = False          # default True keeps every recording; turn off for privacy
```
Save both files.

## C. Start it

Start the **server first** and wait until the model has loaded, then start the client.

| | Method I (.exe) | Method II (source) |
|---|---|---|
| Server | double-click `start_server.exe` or run `.\start_server.exe` | `cd $HOME\CapsWriter-Offline; uv run python start_server.py` |
| Client | double-click `start_client.exe` or run `.\start_client.exe` | in a **second** PowerShell window: `cd $HOME\CapsWriter-Offline; uv run python start_client.py` |

Click into any text box. Hold **CapsLock**, speak, then release. A short tap still toggles CapsLock as usual.
Minimized windows hide to the tray. The server log is in `logs\server_latest.log`.

**To quit:** the windows' close (X) buttons are disabled on purpose. Right-click each tray icon and
choose **❌ 退出** (Exit), client first and then server. **🔄 重启** restarts it after config changes.

## D. Intel Iris Xe (iGPU) settings

**What runs where by default:** the Qwen3-ASR decoder (llama.cpp, GGUF) runs on the iGPU through
Vulkan (`llm_use_gpu = True`). The audio encoder (ONNX) runs on the CPU (`onnx_provider = 'CPU'`).
You can confirm this in `logs\server_latest.log`, which shows lines like `GGUF GPU offload: True` and a `Vulkan0` device.

**If you get garbage output, `!!!!!!`, or "解码有误，强制熔断"**, that is a known fp16 overflow on
integrated GPUs. Try these fixes in order:
1. In `ServerConfig` in `config_server.py`, remove the `# ` in front of
   `os.environ["GGML_VK_DISABLE_F16"] = "1"` and restart the server.
2. Or set `llm_use_gpu = False` in `class Qwen3ASRGGUFArgs` to run fully on the CPU.

The author says fix 1 runs at about CPU speed, so the two fixes perform similarly (issue #368).
First make sure it really is a GPU problem: "强制熔断" can also come from a blocked microphone
(Windows Settings → Privacy → Microphone → allow desktop apps; see issue #312).

**Is the iGPU faster than the CPU?** No one has published numbers for Iris Xe with CapsWriter.
Test it yourself: say the same 10-second sentence with `llm_use_gpu = True` and then `False`, and
compare the times in the server log. Do the same for `onnx_provider = 'DML'` vs `'CPU'` (the author
says DML is sometimes slower on integrated GPUs). Keep whichever is faster.

## E. Common problems

| Symptom | Fix |
|---|---|
| `uv`/`git` not recognized (II) | Open a new PowerShell window after installing; if needed, log out and back in |
| Missing `VCRUNTIME140.dll`/`MSVCP140.dll` | `winget install Microsoft.VCRedist.2015+.x64` |
| Can't find `llama.dll` (II) | Step II-4: DLLs must sit directly in `core\server\engines\llama\bin\` |
| Model file not found | Step A: folder and file names must match the expected paths |
| Client can't connect | Start the server first and wait for loading; both configs use `127.0.0.1`, port `6016` |
| Hotkey ignored in admin apps (e.g. Task Manager) | Run the client as Administrator |
| Mouse clicks stop working on taskbar/tray | Known X2 mouse-hook bug (issue #465); set `'enabled': False` for the `x2` shortcut in `config_client.py` |
| Defender deletes/quarantines `start_server.exe` (I) | Re-verify the zip hash; restore it from Protection history and allow **that file only**, and report a false positive to Microsoft. Don't exclude whole folders. |
| Too slow | Use q4_k rather than q5_k; try `onnx_provider='DML'`; or `model_type = 'sensevoice'` |

## F. Update or remove

- **Method I:** download the new zip, verify its hash, extract to a new folder, and copy over `models\`
  and your two config files (re-check new options). To uninstall, delete the folder.
- **Method II:** run `cd $HOME\CapsWriter-Offline; git checkout uv.lock; git pull; uv sync --default-index https://pypi.org/simple`.
  If `git pull` complains about your config edits, back up your settings and restore the originals first:
  `Copy-Item config_server.py, config_client.py $HOME\; git checkout -- config_server.py config_client.py; git pull`,
  then re-apply your changes by hand. Don't copy the old files back over the new ones, because they may lack new options.
  To uninstall, run
  `Remove-Item -Recurse -Force $HOME\CapsWriter-Offline` and then `uv cache clean`.
