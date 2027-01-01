# Video Compressor GUI

A user-friendly desktop application for compressing video files with customizable settings, built with Python, Tkinter, and FFmpeg.

**Portfolio Case Study:** [Video Compressor GUI](https://acoggins2022.github.io/project-compressor.html) | **Portfolio:** [https://acoggins2022.github.io](https://acoggins2022.github.io)

![Screenshot of the application GUI](./assets/screenshot.png)

---

## Key Features

* **Easy to Use:** A clean Tkinter graphical interface for selecting input files and output locations.
* **H.264 / AAC Compression Controls:** Re-encodes video with `libx264` and audio with `aac`, exposing CRF video quality, target resolution, FFmpeg speed presets, and audio bitrate.
* **FFprobe Inspection & Upscale Prevention:** Inspects source duration and native height with FFprobe before encoding and preserves the original resolution if a higher target height is selected.
* **Multithreaded Progress Reporting:** Runs FFmpeg in a background thread with queue-based UI polling to keep the window responsive and display live completion percentage and final file size.
* **Standalone Windows Executable:** Packaged with PyInstaller into a single `.exe` bundling FFmpeg and FFprobe so no separate Python or FFmpeg installation is required.

## Technologies Used

* **Python:** Core application logic, threading, and subprocess management.
* **Tkinter:** Graphical user interface (GUI).
* **FFmpeg & FFprobe:** Video/audio encoding and media stream inspection.
* **PyInstaller:** Single-file Windows executable packaging.

## Quick Start (Prebuilt Windows Executable)

1. Go to the [**Latest Release**](https://github.com/acoggins2022/Python-Video-Compressor/releases/latest) page of this repository.
2. Download `VideoCompressor.exe`.
3. Run the executable—no installation is needed.

## Running from Source (Windows)

> **Platform Note:** [`VideoCompressor/compressor_logic.py`](./VideoCompressor/compressor_logic.py) looks for Windows binaries named `ffmpeg.exe` and `ffprobe.exe` inside the `VideoCompressor/` directory when running from source (or inside `sys._MEIPASS` when packaged with PyInstaller). Running from source as-is requires Windows.

1. Ensure **Python 3.8+** (with Tkinter included) is installed.
2. Clone the repository:
   ```bash
   git clone https://github.com/acoggins2022/Python-Video-Compressor.git
   cd Python-Video-Compressor
   ```
3. Download Windows builds of `ffmpeg.exe` and `ffprobe.exe` (e.g., from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) or [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds/releases)) and place both executables inside `VideoCompressor/`.
4. Launch the application:
   ```bash
   python VideoCompressor/gui_app.py
   ```

## Building the Standalone Executable (PyInstaller)

With `ffmpeg.exe` and `ffprobe.exe` placed inside `VideoCompressor/`:

```bash
pip install pyinstaller
pyinstaller --onefile --windowed --name VideoCompressor ^
  --add-binary "VideoCompressor/ffmpeg.exe;." ^
  --add-binary "VideoCompressor/ffprobe.exe;." ^
  VideoCompressor/gui_app.py
```

The standalone executable will be generated at `dist/VideoCompressor.exe`.

---

*This is a personal project created to learn more about GUI development with Python and integrating command-line tools.*
