# Touchless Navigation

Control a kiosk or desktop with your hand and a webcam. The app tracks 21 hand landmarks in real time, moves the cursor with your finger, and clicks when you hold still.

It runs on **Raspberry Pi / Linux** and **Windows 10/11**.

## Contents

- [Features](#features)
- [How it works](#how-it-works)
- [Quick start](#quick-start)
- [Project structure](#project-structure)
- [Documentation](#documentation)
- [Related repositories](#related-repositories)

## Features

- **Hand tracking:** 21 landmarks through the MediaPipe Tasks API (`HandLandmarker`).
- **Dwell-to-click:** hold the cursor over a target to click, with a cooldown and ghost-click protection.
- **Smooth cursor:** One Euro filtering reduces hand tremor and tracking jitter.
- **Visual feedback:** a transparent, click-through PyQt5 overlay shows the hand skeleton and dwell progress.
- **WebSocket stream:** gesture data is broadcast as JSON on `ws://localhost:8765`, so other apps can use it.

## How it works

```mermaid
graph LR
    A[Webcam] --> B[gesture_engine.py]
    B --> C[Cursor and clicks]
    B -- "JSON over WebSocket" --> D[overlay.py]
    D --> E[On-screen hand skeleton]
```

On Raspberry Pi, the engine and overlay run as two processes. On Windows, `gesture_engine.py` runs both.

## Quick start

You need Python 3.8 or newer and a webcam. The Raspberry Pi version downloads the hand model (about 6 MB) on first run.

### Raspberry Pi / Linux

```bash
cd Raspberrypi
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python gesture_engine.py
```

Then start the overlay in a second terminal, from the same folder:

```bash
source .venv/bin/activate
python overlay.py
```

### Windows

```powershell
cd Windows_Version
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
python gesture_engine.py
```

## Project structure

```text
.
├── Raspberrypi/                       # Raspberry Pi and Linux version
│   ├── gesture_engine.py              # Hand tracking and WebSocket server
│   ├── overlay.py                     # Transparent PyQt5 overlay
│   ├── setup_pi.sh                    # System and environment setup
│   ├── install.sh                     # Dependency installer
│   ├── install_services.sh            # systemd services for kiosk use
│   ├── restart.sh                     # Restarts the kiosk services
│   └── system_architecture_report.md  # Design and parameter reference
└── Windows_Version/                   # Windows 10/11 version
    ├── gesture_engine.py              # Tracking engine and app runner
    ├── overlay.py                     # Transparent PyQt5 overlay
    └── hand_landmarker.task           # MediaPipe hand model
```

## Documentation

| Document | What it covers |
|---|---|
| [Raspberry Pi guide](Raspberrypi/README.md) | Requirements, installation and configuration |
| [Windows guide](Windows_Version/README.md) | High-DPI support, mouse input and tuning |
| [Architecture report](Raspberrypi/system_architecture_report.md) | Algorithms, design and default values |

## Related repositories

- [Hand-Gesture-Recognition](https://github.com/kito-sql/Hand-Gesture-Recognition) and [Exp_Py](https://github.com/kito-sql/Exp_Py): earlier versions, kept for reference.
