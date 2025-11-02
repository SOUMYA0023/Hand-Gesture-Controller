# Hand Gesture Controller - Mechanical HUD Overlay

A real-time hand tracking application that renders a futuristic mechanical Heads-Up Display (HUD) overlay on detected hands using webcam input. The system visualizes finger bones, rotation angles, kinematic data, and includes animated 3D elements like cubes and gears.

![Hand HUD Demo](demo.png)

## 🌟 Features

- **Real-time Hand Tracking**: Utilizes MediaPipe for accurate hand landmark detection
- **Mechanical HUD Overlay**: Displays a palm-centered futuristic interface with:
  - Skeletal finger joint visualization
  - Animated rotating gears on fingertips
  - Palm rotation readouts (0-360°)
  - Hand openness percentage calculation
  - 3D cube and grid visualization
  - Smooth animations and transitions
- **Performance Optimized**: Built-in FPS counter and smoothing algorithms
- **Customizable**: Easily adjustable drawing styles, colors, and smoothing parameters

## 📋 Prerequisites

- Python 3.7 or higher
- Webcam/camera device
- Operating System: Windows, macOS, or Linux

## 🚀 Installation

### 1. Clone or Download the Repository

```bash
git clone <repository-url>
cd hand-gesture-controller-main
```

### 2. Create a Virtual Environment (Recommended)

**On macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**On Windows:**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

## 🎮 Usage

### Basic Usage

Simply run the main script:

```bash
python main.py
```

### Controls

- **ESC**: Quit the application
- Position your hand in front of the webcam to see the HUD overlay

### Tips for Best Results

- Ensure good lighting conditions
- Keep your hand clearly visible to the camera
- Maintain a distance of 30-60 cm from the webcam
- Use a plain background for better detection

## 📁 Project Structure

```
hand-gesture-controller-main/
├── main.py              # Main entry point and webcam processing loop
├── hand_overlay.py      # HUD rendering and visualization functions
├── utils.py             # Helper functions (smoothing, geometry)
├── requirements.txt     # Python dependencies
├── README.md           # This file
└── LICENSE             # License information
```

## 🔧 Configuration

### Adjust Hand Detection Sensitivity

In `main.py`, modify the MediaPipe Hands parameters:

```python
mp_hands.Hands(
    static_image_mode=False,
    max_num_hands=1,  # Change to 2 for multi-hand tracking
    min_detection_confidence=0.6,  # Adjust detection threshold
    min_tracking_confidence=0.6    # Adjust tracking threshold
)
```

### Modify Smoothing Parameters

In `main.py`, adjust the smoothing alpha values:

```python
palm_smoother = Smoother(alpha=0.6)      # Palm position smoothing
rot_smoother = Smoother(alpha=0.6)       # Rotation smoothing
openess_smoother = Smoother(alpha=0.4)   # Hand openness smoothing
```

Higher alpha = more responsive but jittery  
Lower alpha = smoother but more lag

### Customize Visual Appearance

Edit `hand_overlay.py` to customize colors and styles:

```python
LINE_COLOR = (255, 255, 255)  # White - change RGB values
LINE_WIDTH = 1                 # Line thickness
DOT_RADIUS = 3                 # Joint marker size
```

## 🛠️ Technical Details

### Core Technologies

- **MediaPipe**: Google's ML solution for hand landmark detection (21 points per hand)
- **OpenCV**: Real-time computer vision and image processing
- **NumPy**: Numerical computations for kinematic calculations

### Key Components

1. **Hand Detection** (`main.py`): Captures webcam frames and processes them through MediaPipe
2. **HUD Rendering** (`hand_overlay.py`): Draws all visual elements including skeleton, gears, and data displays
3. **Smoothing & Utilities** (`utils.py`): Exponential smoothing and geometric helper functions

### Performance

- Typical FPS: 30-60 on modern hardware
- Latency: <50ms with proper smoothing settings
- CPU Usage: Low to moderate (depends on webcam resolution)

## 🐛 Troubleshooting

### Camera Not Working

- Check if another application is using the webcam
- Try changing the camera index in `main.py`: `cv2.VideoCapture(1)` or `cv2.VideoCapture(2)`

### Hand Not Detected

- Improve lighting conditions
- Move closer/farther from the camera
- Ensure hand is fully visible within frame
- Reduce `min_detection_confidence` value

### Low FPS

- Lower webcam resolution
- Close other resource-intensive applications
- Reduce smoothing complexity

## 📝 How It Works

1. **Capture**: Webcam frames are captured using OpenCV
2. **Detection**: MediaPipe processes each frame to detect hand landmarks (21 3D points)
3. **Computation**: Calculate palm center, rotation angle, and hand openness
4. **Smoothing**: Apply exponential smoothing to reduce jitter
5. **Rendering**: Draw the mechanical HUD overlay with:
   - Skeletal structure connecting finger joints
   - Rotating gears on fingertips
   - Radial UI elements at palm center
   - Data displays showing rotation and openness metrics
   - Animated 3D cube and grid
6. **Display**: Show the augmented frame with FPS counter

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## 📄 License

This project is created by **Soumya Suman Kar**.

See the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Soumya Suman Kar**

## 🙏 Acknowledgments

- MediaPipe by Google for the hand tracking solution
- OpenCV community for computer vision tools
- All contributors and users of this project

## 📧 Contact

For questions, suggestions, or issues, please open an issue on the project repository.

---

**Enjoy your mechanical hand HUD experience!** 🚀✨
