# 🌹 3D Sparkling Flower Bouquet

An interactive 3D OpenGL renderer in Python (`PyOpenGL` + `GLFW`) that renders a crystal-sparkle rose bouquet in real time using custom GLSL shaders and automatically exports a 15-second MP4 video.

## ✨ Features
- **Live 3D Viewport:** Opens a large vertical window immediately on launch with depth occlusion and custom lighting.
- **Detailed 3D Elements:** Rhinestone-beaded rose petals, pleated V-flap wrapping paper, gold ribbon bow with swallowtail ends, filigree leaves, baby's breath sprigs, crystalline snowflakes, 4-point starburst glints, and a glowing 3D spiral-to-heart light trail.
- **Interactive Controls:**
  - **Left-click & drag:** Rotate the 3D scene
  - **Scroll wheel:** Zoom in/out
  - **`R`:** Replay the assembly animation
  - **`ESC`:** Close the window
- **Automatic MP4 Export:** Always records a 15-second `bouquet_3d.mp4` during the first animation cycle (overwriting the previous file on subsequent runs; video export is always enabled and cannot be turned off via a flag).

## 🛠️ Requirements & Installation
Install the required Python packages:

```bash
pip install numpy PyOpenGL glfw imageio imageio-ffmpeg
```

## 🚀 Usage
Run the script from your terminal:

```bash
python3 miraa.py
```

*Note: Keep the window open for at least **15 seconds** so the `bouquet_3d.mp4` export finishes cleanly.*

## ⚙️ Configuration
Adjust frame rate, recording length, reveal timing, or output filename at the top of `miraa.py`:

```python
FPS = 30
RECORD_DURATION_SEC = 15.0
REVEAL_DURATION_SEC = 9.5
OUTPUT_FILENAME = "bouquet_3d.mp4"
```
