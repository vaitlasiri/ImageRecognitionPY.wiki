# Raspberry Pi Person Recognition System Setup

## Hardware Requirements
- Raspberry Pi 4 (recommended) or Pi 3B+
- USB Camera or Pi Camera Module
- MicroSD card (32GB+ recommended)
- Adequate power supply (3A for Pi 4)

## Software Installation

### 1. Update System
```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install System Dependencies
```bash
sudo apt install -y python3-pip python3-dev python3-venv
sudo apt install -y cmake build-essential pkg-config
sudo apt install -y libjpeg-dev libtiff5-dev libjasper-dev libpng-dev
sudo apt install -y libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
sudo apt install -y libxvidcore-dev libx264-dev
sudo apt install -y libfontconfig1-dev libcairo2-dev
sudo apt install -y libgdk-pixbuf2.0-dev libpango1.0-dev
sudo apt install -y libgtk2.0-dev libgtk-3-dev
sudo apt install -y libatlas-base-dev gfortran
sudo apt install -y libhdf5-dev libhdf5-serial-dev libhdf5-103
```

### 3. Create Virtual Environment
```bash
python3 -m venv face_recognition_env
source face_recognition_env/bin/activate
```

### 4. Install Python Dependencies
```bash
# Install numpy first
pip install numpy

# Install OpenCV
pip install opencv-python

# Install face recognition library
pip install face-recognition

# Install additional dependencies
pip install pillow
pip install imutils
```

### 5. Enable Camera (if using Pi Camera)
```bash
sudo raspi-config
# Navigate to Interfacing Options -> Camera -> Enable
sudo reboot
```

## Project Structure
```
person_recognition/
├── person_recognition.py      # Main script
├── known_faces/              # Directory for face encodings
├── logs/                     # Recognition logs
├── training_images/          # Captured training images
└── requirements.txt          # Python dependencies
```

## Requirements.txt
Create a `requirements.txt` file with:
```
opencv-python==4.8.1.78
face-recognition==1.3.0
numpy==1.24.3
Pillow==10.0.1
imutils==0.5.4
```

## Usage Instructions

### 1. Basic Usage
```bash
cd person_recognition
source face_recognition_env/bin/activate
python3 person_recognition.py
```

### 2. Adding Known Faces
You can add people to the system in two ways:

**Method 1: From existing image file**
1. Choose option 1 from the menu
2. Enter the person's name
3. Provide path to their image file

**Method 2: Capture training images**
1. Choose option 3 from the menu
2. Enter the person's name
3. Follow on-screen instructions to capture multiple images

### 3. Running Recognition
1. Choose option 2 from the menu
2. The system will start recognizing faces in real-time
3. Press 'q' to quit, 's' to save current frame

## Performance Optimization

### For Raspberry Pi 4:
- The system should run at 15-20 FPS
- Process every 3rd frame for better performance
- Use 640x480 resolution for optimal balance

### For Raspberry Pi 3:
- May need to reduce resolution to 320x240
- Process every 5th frame
- Consider using fewer known faces

## Configuration Options

### Adjust Recognition Tolerance
```python
# Lower values = stricter matching (fewer false positives)
# Higher values = looser matching (more false positives)
recognizer = PersonRecognitionSystem(tolerance=0.6)
```

### Camera Settings
```python
# Adjust camera resolution
self.camera.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
self.camera.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)

# Adjust frame rate
self.camera.set(cv2.CAP_PROP_FPS, 30)
```

## Troubleshooting

### Common Issues:

1. **Camera not detected**
   - Check camera connection
   - Enable camera interface: `sudo raspi-config`
   - Test with: `raspistill -o test.jpg`

2. **Low FPS performance**
   - Reduce frame resolution
   - Process fewer frames
   - Reduce number of known faces

3. **Face recognition accuracy issues**
   - Ensure good lighting during training
   - Capture multiple angles of each person
   - Adjust tolerance parameter

4. **Memory issues**
   - Increase swap space: `sudo dphys-swapfile swapoff && sudo nano /etc/dphys-swapfile`
   - Set CONF_SWAPSIZE=1024, then `sudo dphys-swapfile setup && sudo dphys-swapfile swapon`

### Log Files
- Recognition events are logged to `logs/recognition_log_YYYYMMDD.json`
- Check logs for system performance and recognition accuracy

## Security Considerations
- Store face encodings securely
- Consider encrypting the known_faces directory
- Implement access controls for the system
- Regular backup of face databases

## Extensions
- Add email/SMS notifications for specific people
- Integrate with home automation systems
- Add database storage for larger deployments
- Implement web interface for remote monitoring