# Virtual Multi-Instrument System using Phone Camera

Real-time computer vision project for playing virtual instruments using fingertip motion tracked from a phone camera stream (DroidCam over WiFi).

## Features
- Phone camera stream input using DroidCam URL.
- Two-hand tracking with MediaPipe.
- Multi-finger tracking (thumb + all fingertips) on each detected hand.
- Touch/collision mapping against instrument regions.
- Sound playback per region via `pygame.mixer`.
- Keyboard switching between instruments:
  - `1` Piano
  - `2` Drums
  - `3` Tabla
  - `4` Conga
  - `5` Guitar
- Resize current instrument hit areas with `+` / `-`.
- Manual layout edit mode: drag regions with mouse to reposition by hand.
- Persist custom region placement to `assets/layouts/custom_layouts.json`.
- Modular structure for adding new instruments.

## Folder Structure
```
virtual-instrument/
├── main.py
├── config.py
├── requirements.txt
├── README.md
├── camera/
├── tracking/
├── instruments/
├── sound/
├── ui/
├── utils/
└── assets/
```

## Installation
```bash
cd virtual-instrument
python -m venv .venv
.venv\\Scripts\\activate
pip install -r requirements.txt
```

## Configure DroidCam URL
Edit `config.py`:
```python
DROIDCAM_URL = "http://192.168.1.4:44444/video"
```

## Add Sound Files
Put `.wav` samples in:
- `assets/sounds/piano/` -> `C4.wav D4.wav E4.wav F4.wav G4.wav A4.wav B4.wav C5.wav`
- `assets/sounds/drums/` -> `kick.wav snare.wav hihat.wav tom.wav`
- `assets/sounds/tabla/` -> `dayan.wav bayan.wav`
- `assets/sounds/conga/` -> `low.wav mid.wav high.wav`
- `assets/sounds/guitar/` -> `E2.wav A2.wav D3.wav G3.wav B3.wav E4.wav`

If samples are missing, the app now generates fallback tones so you still get audio feedback.

## Run
```bash
python main.py
```

## Runtime Flow
1. Capture frame from DroidCam.
2. Detect up to two hands.
3. Extract multiple fingertip coordinates from each hand.
4. Check collisions against current instrument regions.
5. Trigger sound for new touches.
6. Highlight touched regions and render UI.

## Controls
- `1` `2` `3` `4` `5`: switch instrument
- `+` / `=`: increase current instrument size
- `-` / `_`: decrease current instrument size
- `E`: toggle layout edit mode
- In edit mode: left-click + drag a region to move it
- `S`: save current custom layouts to disk
- `R`: reset current instrument to default layout
- `Q` or `Esc`: quit

## Troubleshooting Sound
- If you see `Missing sample ... Using generated fallback tone`, audio files were not found; add `.wav` files under `assets/sounds/...` for realistic instrument sounds.
- If you see `Audio disabled. Mixer init failed`, check OS output device/volume and ensure no app has exclusive lock on the audio device.

## Extend with New Instrument
1. Create a new file in `instruments/`.
2. Subclass `InstrumentBase`.
3. Implement `build_regions(frame_w, frame_h)`.
4. Add to `create_instrument_registry()` in `instruments/__init__.py`.
5. Add sound samples to `assets/sounds/<new_instrument>/`.
