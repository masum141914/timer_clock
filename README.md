#  Digital Timer

A minimal, always-on-top desktop timer for Linux with a sleek dark UI built with Python and Tkinter.

---

##  Features

- **HH : MM : SS spinner inputs** — click the arrows or scroll your mouse wheel to set the time
- **Compact mode** — once you hit START, the spinners disappear and only the clock + PAUSE button remain
- **Freely resizable** — drag the grip at the bottom-right corner to any size; the clock scales to fit
- **Always on top** — floats above all other windows so you never lose it
- **Color feedback** — clock turns orange when under 25% remaining, red when time's up
- **Blinking colons** — pulses while the timer is running
- **Audio alert** — plays a beep when the timer finishes (requires a `beep.mp3` in `~/Downloads/`)
- **Draggable frameless window** — drag by the title bar to move it anywhere

---

##  Requirements

- Python 3.7+
- Tkinter (usually bundled with Python)
- One of the following for audio (optional):
  - `mpg123`
  - `ffplay` (part of ffmpeg)
  - `paplay`
  - `aplay`

### Install dependencies on Ubuntu / Debian

```bash
sudo apt update
sudo apt install python3 python3-tk mpg123
```

---

##  Usage

```bash
python3 timer.py
```

### Controls

| Action | How |
|---|---|
| Set time | Click ▲ / ▼ arrows or scroll mouse wheel on HH / MM / SS |
| Start | Click **START** |
| Pause / Resume | Click **PAUSE** / **RESUME** |
| Reset | Click **RESET** (setup mode only) |
| Move window | Drag the title bar |
| Resize | Drag the ◢ grip at the bottom-right |
| Close | Click **✕** in the top-right corner |

---

##  Audio Setup

Place an MP3 file named `beep.mp3` in your `~/Downloads/` folder. The timer will try each available player automatically. If none are found, it falls back to a terminal bell (`\a`).

To use a different file path, edit this line in `timer.py`:

```python
BEEP_FILE = os.path.expanduser("~/Downloads/beep.mp3")
```

---

##  Customisation

All colors are defined as constants at the top of `timer.py`:

```python
BG           = "#0a0a0f"   # Window background
TEXT_PRIMARY = "#00e5ff"   # Clock color (normal)
WARN_COLOR   = "#ff6b35"   # Clock color (< 25% remaining)
DONE_COLOR   = "#ff2d55"   # Clock color (time's up)
BTN_PAUSE    = "#7c4dff"   # START / PAUSE button
BTN_RESET    = "#ff2d55"   # RESET button / close hover
```

---
