# Air Draw Canvas — hand-gesture drawing

Turn a webcam into an invisible paintbrush. Point your index finger and draw in the air; the stroke appears in real time on a digital canvas beside the camera feed.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-video-5C3EE8?logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Hands-0097A7)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- Real-time hand landmark detection with a finger-skeleton overlay.
- Gesture-driven drawing: point to draw, fist to pause, open palm to clear.
- Smoothed, anti-aliased strokes with a live cursor marker.
- Two windows: the augmented camera feed and a clean canvas you can keep drawing on.
- Graceful handling of a missing camera and `Ctrl+C` exits.

## Gesture map

| Gesture | How | Action |
| --- | --- | --- |
| **Draw** | Index finger extended, others folded | Paint continuous strokes |
| **Pause** | Closed fist | Lift the pen without clearing |
| **Clear** | Open palm, all fingers extended | Reset the canvas |

## Requirements

- Python 3.10+
- Webcam
- `opencv-python`, `mediapipe`, `numpy` (see `requirements.txt`)

## Install and run

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
python main.py
```

Press `q` in the canvas window to exit.

## How it works

```text
webcam frame → MediaPipe Hands → landmark list
                               → gesture classifier (index extended? fist? palm?)
                               → Canvas.add_point() when the pen is down
                               → composite camera + canvas + cursor → windows
```

- `gesture_detector.py` wraps MediaPipe and converts landmarks into draw / pause / clear states.
- `canvas.py` keeps the stroke buffer and blends it over the feed.
- `utils.py` holds overlay helpers (HUD text, cursor, landmark drawing).

## Project structure

```text
main.py              Entry point and UI loop
gesture_detector.py  MediaPipe wrapper + gesture logic
canvas.py            Persistent canvas and stroke rendering
utils.py             Drawing helpers
requirements.txt
```

## Tips and troubleshooting

- Use even lighting; MediaPipe struggles in backlight or very dark rooms.
- Keep your whole hand in frame and move the hand, not just the finger, for smoother curves.
- If the wrong gesture fires, slow down between poses — the classifier needs a clear extension state.
- If the camera cannot open, close other apps that use it and retry.
- On very low-end machines, lower the capture resolution in `main.py`.

## License

MIT — see [LICENSE](LICENSE).
