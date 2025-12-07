# Face Recognition System

A real-time face recognition system using OpenCV and MediaPipe that can capture, train, and recognize faces from webcam input.

## Features

- **Face Capture**: Capture face images from webcam with automatic face detection
- **Model Training**: Train LBPH (Local Binary Pattern Histogram) face recognition model
- **Real-time Recognition**: Recognize faces in real-time from webcam feed
- **Cross-platform**: Works on Windows and Linux systems

## Requirements

- Python 3.7+
- Webcam/Camera device
- Linux: User must be in the `video` group for camera access

## Installation

1. Clone or download this repository
2. Create a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Linux/Mac
   # or
   .venv\Scripts\activate     # On Windows
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### 1. Capture Face Images

Run the capture script to collect training images:

```bash
python capture.py
```

- Enter your name when prompted
- Look at the camera and move your head slightly for different angles
- The system will automatically capture up to 100 face images
- Press 'q' to quit early
- Images are saved in `dataset/[your_name]/`

### 2. Train the Model

After capturing images for one or more people, train the recognition model:

```bash
python train.py
```

- The script processes all images in the `dataset/` folder
- Creates an LBPH face recognition model
- Saves the model to `models/lbph_model.xml`
- Saves the label mapping to `models/label_map.json`

### 3. Run Face Recognition

Start real-time face recognition:

```bash
python predict.py
```

- The system will detect and recognize faces in real-time
- Recognized names and confidence scores are displayed
- Press 'q' to quit

## Project Structure

```
face-recogniser/
├── capture.py          # Face capture script
├── train.py           # Model training script
├── predict.py         # Real-time recognition script
├── requirements.txt   # Python dependencies
├── dataset/           # Training images (created automatically)
│   └── [person_name]/
│       ├── 0.jpg
│       ├── 1.jpg
│       └── ...
└── models/           # Trained models (created automatically)
    ├── lbph_model.xml
    └── label_map.json
```

## Troubleshooting

### Camera Issues

If you get "No working camera found" error:

1. **Check camera connection**: Ensure your webcam is properly connected
2. **Check permissions** (Linux): Make sure you're in the video group:
   ```bash
   groups $USER | grep video
   ```
   If not in video group, add yourself:
   ```bash
   sudo usermod -a -G video $USER
   ```
   Then log out and log back in.

3. **Check if camera is in use**: Close other applications that might be using the camera
4. **List available cameras** (Linux):
   ```bash
   ls /dev/video*
   ```

### Training Issues

- Ensure you have captured images before training
- Make sure the `dataset/` folder contains subdirectories with face images
- Each person should have their own subdirectory in `dataset/`

### Recognition Issues

- Make sure you have trained the model first (`train.py`)
- Ensure good lighting conditions
- The person should be in the training dataset

## Technical Details

- **Face Detection**: Uses MediaPipe Face Mesh for robust face detection
- **Face Recognition**: Uses OpenCV's LBPH (Local Binary Pattern Histogram) algorithm
- **Camera Backend**: 
  - Linux: V4L2 (Video4Linux2) backend
  - Windows: DirectShow backend
- **Image Processing**: Automatic face cropping and grayscale conversion

## Dependencies

- `opencv-contrib-python`: Computer vision library with face recognition modules
- `mediapipe`: Google's ML framework for face detection
- `numpy`: Numerical computing library

## License

This project is open source and available under the MIT License.