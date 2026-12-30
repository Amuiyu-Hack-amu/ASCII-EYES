# 👁️ ASCII EYES | ASCII ART

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-Video%20Processing-green?style=for-the-badge&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/Pygame-Rendering-yellow?style=for-the-badge" />
  <img src="https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy" />
</p>

<h3 align="center">
  Turning Pixels Into Characters. Transforming Frames Into Art.
</h3>

<p align="center">
  A creative Python project that transforms ordinary video frames into animated ASCII art in real time.
</p>

---

## ✨ About The Project

**ASCII Eyes** is a Python-based visual experiment that converts video frames into animated ASCII characters.

Instead of displaying traditional pixels, this project recreates every frame using text characters according to pixel brightness.

It offers both monochrome and colour rendering, producing a unique visual experience where characters replace pixels and text becomes animation.

## 🎬 Project Preview

<p align="center">
  <img src="assets/preview.gif" width="85%" alt="ASCII Eyes Preview" />
</p>

<p align="center">
  <i>Every pixel has a character. Every frame has a story.</i>
</p>

> Add your own GIF or screenshot inside the `assets` folder to display your project preview.

## 🚀 Features

- 👁️ **Real-Time ASCII Rendering** – Converts video frames into ASCII characters.
- 🎨 **Colour ASCII Mode** – Preserves original video colours.
- ⚫ **Monochrome Mode** – Classic white-on-black ASCII visuals.
- 💡 **Brightness Mapping** – Maps pixel intensity to character density.
- 🎞️ **Video Animation** – Processes consecutive frames for smooth animation.
- 📐 **Aspect Ratio Adjustment** – Maintains the source video's proportions.
- ⚡ **Fast Processing** – Uses OpenCV and NumPy for image processing.

## 📂 Project Structure

```text
ASCII-EYES/
│
├── eye.py
├── colour_eye.py
├── eye.mp4
│
├── assets/
│   └── preview.gif
│
├── README.md
└── requirements.txt
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming |
| OpenCV | Video processing |
| Pygame CE | Rendering and display |
| NumPy | Numerical operations |

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Amuiyu-Hack-amu/ASCII-EYES.git
```

### 2. Navigate to the Project

```bash
cd ASCII-EYES
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

### 4. Run the Project

**Monochrome Version**

```bash
python eye.py
```

**Colour Version**

```bash
python colour_eye.py
```

> Make sure `eye.mp4` is available in the project root directory.

## 🧠 How It Works

1. **Video Capture:** OpenCV captures video frames.
2. **Frame Resizing:** Frames are resized to the required ASCII dimensions.
3. **Grayscale Conversion:** Pixel brightness is calculated.
4. **Character Mapping:** Brightness values are converted into ASCII characters.
5. **Colour Processing:** Original colour information is retained in colour mode.
6. **Rendering:** Pygame displays the generated ASCII characters.
7. **Animation:** The process repeats for every frame.

## 🔤 ASCII Character Mapping

```python
ASCII_CHARS = " .:-=+*#%@"
```

Characters are selected according to pixel brightness, creating different visual densities.

## 🎮 Controls

| Key | Action |
|---|---|
| ESC | Exit application |
| Window Close | Close application |

## 🔧 Customization

```python
VIDEO_PATH = "eye.mp4"
COLS = 140
ASCII_CHARS = " .:-=+*#%@"
```

- `VIDEO_PATH` – Source video location.
- `COLS` – Horizontal ASCII resolution.
- `ASCII_CHARS` – Character mapping sequence.

## 📦 Requirements

```text
opencv-python
pygame-ce
numpy
```

## 🎯 Project Objective

The objective of this project is to explore the creative possibilities of Python, computer vision, image processing and real-time rendering.

It demonstrates how traditional video can be transformed into an artistic composition using nothing but characters.

**No traditional pixels. Just characters, code and creativity.**

## 👨‍💻 Author

<p align="center">
  <b>Amrit</b>
  <br/>
  Python Developer | Creative Programmer
  <br/><br/>
  <a href="https://github.com/Amuiyu-Hack-amu">
    <img src="https://img.shields.io/badge/GitHub-Amuiyu--Hack--amu-black?style=for-the-badge&logo=github" />
  </a>
</p>

- GitHub Profile: https://github.com/Amuiyu-Hack-amu
- Project Repository: https://github.com/Amuiyu-Hack-amu/ASCII-EYES

---

<p align="center">
  <b>⭐ If you like this project, consider giving it a star!</b>
</p>

<p align="center">
  Made with ❤️ and Python by Amrit.
</p>