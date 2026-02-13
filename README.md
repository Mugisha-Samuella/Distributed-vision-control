# Distributed Vision-Control System (Phase 1)

**Course:** Intelligent Robotics  
**Phase:** Phase 1 (Open-Loop Actuation)  
**Team:** 355 (User355)

## Overview

This project implements a distributed vision-control system that combines computer vision with IoT hardware. The system tracks a specific person's face using advanced face recognition (ArcFace), detects facial actions (movement, blinks, smiles), and wirelessly controls a servo motor via MQTT communication.

### Key Features

- **Face Recognition**: Uses ArcFace ONNX model for accurate identity verification
- **Face Locking**: Tracks and locks onto a specific enrolled person
- **Action Detection**: Detects head movement, eye blinks, and smiles using MediaPipe Face Mesh
- **Real-time Control**: Publishes servo angles via MQTT based on face position
- **Distributed Architecture**: PC handles vision processing, ESP8266 handles actuation
- **Event Logging**: Records detected actions to history files

---

## System Architecture

```
┌─────────────────┐         MQTT          ┌──────────────┐
│   PC (Vision)   │ ────────────────────> │   ESP8266    │
│                 │   Servo Commands      │   (Servo)    │
│  - Face Detect  │                       │              │
│  - Recognition  │                       │  - MQTT Sub  │
│  - Action Det.  │                       │  - Servo Ctrl │
└─────────────────┘                       └──────────────┘
```

---

## Prerequisites

### Hardware Requirements
- **ESP8266 Board** (NodeMCU or similar)
- **Micro-USB Cable** for power and programming
- **Servo Motor** (SG90 or similar, 180° range)
- **Jumper Wires** for connections
- **PC with Webcam** (USB webcam recommended)

### Software Requirements
- **Python 3.11+** (with pip)
- **Arduino IDE** (latest version)
- **MQTT Broker Access** (IP: `157.173.101.159`)
- **Git** (for cloning the repository)

---

## Installation & Setup

### 1. PC Setup (Vision Engine)

#### Step 1: Clone Repository and Create Virtual Environment
```bash
# Navigate to project directory
cd Distributed-Vision-Control-main

# Create virtual environment
python -m venv .venv

# Activate virtual environment
# On Windows (PowerShell):
.venv\Scripts\activate
# On Windows (CMD):
.venv\Scripts\activate.bat
# On Linux/Mac:
source .venv/bin/activate
```

#### Step 2: Install Python Dependencies
```bash
pip install --upgrade pip
pip install opencv-python numpy onnxruntime mediapipe==0.10.21 paho-mqtt
```

#### Step 3: Download ArcFace Model
The system requires the ArcFace ONNX model for face recognition. Download it using:

```bash
# Create models directory if it doesn't exist
mkdir models

# Download the model (use curl or wget)
curl -L -o models/embedder_arcface.onnx "https://github.com/yakhyo/facial-analysis/releases/download/v0.0.1/w600k_r50.onnx"

# Alternative: Download manually from the URL above and place in models/
```

**Note:** If `curl` is not available, download the file manually from the GitHub releases page and place it in the `models/` directory.

#### Step 4: Personnel Enrollment
Before the system can track a face, you must enroll the target person:

1. **Run the enrollment script:**
   ```bash
   python src/enroll.py
   ```

2. **Enter the person's name** when prompted (e.g., `Samuella`).

3. **Capture face samples:**
   - **SPACE**: Capture a single sample (when face is detected)
   - **a**: Toggle auto-capture mode (captures periodically)
   - **s**: Save enrollment (requires at least 15 samples recommended)
   - **r**: Reset NEW samples (keeps existing crops)
   - **q**: Quit enrollment

4. **Tips for best results:**
   - Ensure stable, even lighting
   - Move slightly left/right for different angles
   - Try different facial expressions
   - Capture at least 15-20 samples

5. **Verify enrollment:**
   - Check that `data/db/face_db.npz` is created
   - Check that `data/db/face_db.json` contains metadata
   - Optionally check `data/enroll/<name>/` for saved face crops

---

### 2. ESP8266 Setup (Edge Controller)

#### Step 1: Hardware Wiring
Connect the servo motor to the ESP8266 board:

| Servo Wire | ESP8266 Pin | Notes |
|------------|-------------|-------|
| **Brown/Black** (GND) | `GND` | Ground connection |
| **Red** (VCC) | `VIN` or `5V` | Power supply (5V from USB) |
| **Orange/Yellow** (Signal) | `D5` (GPIO2) | PWM control signal |

**Important:** Ensure your ESP8266 board can supply enough current for the servo. If the servo doesn't move smoothly, consider using an external 5V power supply.

#### Step 2: Arduino IDE Configuration

1. **Install ESP8266 Board Support:**
   - Open Arduino IDE
   - Go to **File → Preferences**
   - In "Additional Boards Manager URLs", add:
     ```
     http://arduino.esp8266.com/stable/package_esp8266com_index.json
     ```
   - Go to **Tools → Board → Boards Manager**
   - Search for `esp8266` and install the package by ESP8266 Community

2. **Install Required Libraries:**
   - Go to **Tools → Manage Libraries**
   - Search and install:
     - `PubSubClient` by Nick O'Leary (for MQTT)
     - `ArduinoJson` by Benoit Blanchon (for JSON parsing)

#### Step 3: Flash Firmware

1. **Open the firmware file:**
   - Navigate to `src/esp8266_servo/esp8266_servo.ino` in Arduino IDE

2. **Update WiFi credentials:**
   ```cpp
   const char* ssid = "YOUR_WIFI_NAME";
   const char* password = "YOUR_WIFI_PASSWORD";
   ```

3. **Configure board settings:**
   - **Board**: Select your ESP8266 board (e.g., "NodeMCU 1.0 (ESP-12E Module)")
   - **Port**: Select the COM port where your ESP8266 is connected
   - **Upload Speed**: 115200 (or as appropriate for your board)

4. **Upload the firmware:**
   - Click the **Upload** button (or press `Ctrl+U`)
   - Wait for compilation and upload to complete

5. **Verify connection:**
   - Open **Tools → Serial Monitor** (set baud rate to 115200)
   - You should see "WiFi connected" and "IP address: ..." messages

---

## Running the System

### Step 1: Start the Vision Engine

1. **Ensure prerequisites are met:**
   - Webcam is connected and working
   - ESP8266 is powered on and connected to WiFi
   - Face database contains the target person (e.g., `Samuella`)

2. **Activate virtual environment** (if not already active):
   ```bash
   .venv\Scripts\activate  # Windows
   # or
   source .venv/bin/activate  # Linux/Mac
   ```

3. **Run the face locking system:**
   ```bash
   python src/face_locking.py
   ```

4. **System behavior:**
   - The system will detect faces in the camera feed
   - When the target face (e.g., `Samuella`) is recognized, it will **LOCK** onto it
   - Once locked, the system will:
     - Track head movement and publish servo angles
     - Detect eye blinks
     - Detect smiles
     - Log all actions to `data/history/<name>_history_<timestamp>.txt`

5. **Controls:**
   - **q**: Quit the application
   - **r**: Reload the face database (useful after enrolling new faces)

### Step 2: Monitor Output

**PC Console Output:**
- Should display: `Connected to MQTT Broker at 157.173.101.159`
- Shows recognition status and lock confirmation
- Displays detected actions (MOVE LEFT/RIGHT, BLINK, SMILE)

**Arduino Serial Monitor:**
- Should show: `WiFi connected`
- Should show: `IP address: ...`
- Should show: `connected` (MQTT connection)
- Should display: `Moving servo to: [Angle]` when receiving commands

**Visual Feedback:**
- Green rectangle: Recognized face (not locked)
- Red rectangle: Locked target face
- Yellow text: Active actions being detected
- FPS counter: Performance indicator

---

## Project Structure

```
Distributed-Vision-Control-main/
├── README.md                    # This file
├── models/                      # Model files
│   ├── embedder_arcface.onnx   # ArcFace recognition model
│   └── haarcascade_frontalface_default.xml
├── src/                         # Source code
│   ├── enroll.py               # Face enrollment tool
│   ├── face_locking.py         # Main face tracking and control system
│   ├── recognize.py            # Face recognition module
│   ├── detect.py               # Face detection utilities
│   ├── embed.py                # ArcFace embedding module
│   ├── align.py                # Face alignment utilities
│   ├── landmarks.py            # Landmark detection
│   ├── haar_5pt.py             # Haar cascade + 5-point detection
│   ├── camera.py               # Camera utilities
│   ├── evaluate.py             # Evaluation tools
│   └── esp8266_servo/          # ESP8266 firmware
│       └── esp8266_servo.ino   # Servo control firmware
└── data/                        # Data directory (created at runtime)
    ├── db/                      # Face database
    │   ├── face_db.npz         # Face embeddings (binary)
    │   └── face_db.json        # Database metadata
    ├── enroll/                  # Enrollment face crops
    │   └── <name>/              # Per-person crops
    └── history/                 # Action history logs
        └── <name>_history_*.txt # Timestamped action logs
```

---

## Technical Details

### MQTT Communication

**Topic Isolation:**
To avoid interference with other teams, this project uses dedicated topic prefixes:
- **Command Topic**: `robotics/team355/servo` - Servo angle commands
- **Event Topic**: `robotics/team355/events` - Action events (smiles, etc.)

**Data Format:**
The PC sends JSON payloads over MQTT:

**Servo Command:**
```json
{
  "angle": 90,
  "nose_x": 320.5
}
```
- `angle`: Servo angle (0-180 degrees)
- `nose_x`: X-coordinate of nose position (for debugging)

**Event Messages:**
```json
{
  "event": "smile",
  "reason": "MAR:0.35"
}
```

### Face Recognition Pipeline

1. **Detection**: Haar Cascade + MediaPipe Face Mesh for 5-point landmarks
2. **Alignment**: 5-point face alignment to 112x112 pixels
3. **Embedding**: ArcFace ONNX model generates 512-dimensional feature vector
4. **Matching**: Cosine similarity matching against enrolled database
5. **Locking**: Stable tracking with timeout mechanism

### Action Detection

- **Head Movement**: Tracks nose X-position delta (threshold: 20 pixels)
- **Eye Blink**: Eye Aspect Ratio (EAR) threshold: 0.2
- **Smile Detection**: Multi-metric approach:
  - Mouth Aspect Ratio (MAR) threshold: 0.30
  - Mouth width ratio (relative to eye distance) threshold: 1.15
  - Mouth corner elevation (curvature) threshold: 5.0 pixels

### Servo Control Logic

- Face position is mapped to servo angle (0-180°)
- Relative X-position in face bounding box determines angle
- Angle is inverted for natural left/right movement
- Updates published only when movement exceeds threshold

---

## Troubleshooting

### Common Issues

**1. Camera not detected:**
- Check camera index in code (default is `1`, try `0` if needed)
- Ensure no other application is using the camera
- Verify camera permissions on your system

**2. Face not recognized:**
- Ensure person is enrolled with sufficient samples (15+)
- Check lighting conditions (should be even and stable)
- Verify `data/db/face_db.npz` exists and contains the target name
- Try re-enrolling with better lighting and more angles

**3. ESP8266 not connecting to WiFi:**
- Verify WiFi credentials in `esp8266_servo.ino`
- Check WiFi signal strength
- Ensure 2.4GHz WiFi (ESP8266 doesn't support 5GHz)
- Check Serial Monitor for error messages

**4. MQTT connection failed:**
- Verify broker IP address: `157.173.101.159`
- Check network connectivity (ping the broker)
- Ensure firewall isn't blocking port 1883
- Check Serial Monitor for MQTT error codes

**5. Servo not moving:**
- Verify wiring connections (especially ground)
- Check power supply (servo may need external 5V)
- Verify servo pin in code matches wiring (`D5`)
- Test servo directly with Arduino Servo library example

**6. Model download failed:**
- Download manually from: https://github.com/yakhyo/facial-analysis/releases/download/v0.0.1/w600k_r50.onnx
- Place file in `models/embedder_arcface.onnx`
- Verify file size (~95MB)

**7. Import errors:**
- Ensure virtual environment is activated
- Reinstall dependencies: `pip install -r requirements.txt` (if available)
- Check Python version: `python --version` (should be 3.11+)

**8. Low FPS or lag:**
- Close other applications using CPU/GPU
- Reduce camera resolution in code if needed
- Ensure good lighting (reduces processing time)

---

## Configuration

### Changing Target Person

To change the target person the system tracks:

1. **Edit `src/face_locking.py`:**
   ```python
   TARGET_IDENTITY = "Samuella"  # Change to your enrolled name
   ```

2. **Or enroll a new person** and update the constant accordingly

### Adjusting Detection Thresholds

In `src/face_locking.py`, you can adjust:

```python
LOCK_TIMEOUT_FRAMES = 10          # Frames before lock release
MOVE_THRESHOLD_PIX = 20           # Minimum movement to trigger
EAR_BLINK_THRESHOLD = 0.2         # Eye blink sensitivity
MAR_SMILE_THRESHOLD = 0.30        # Smile detection sensitivity
SMILE_WIDTH_THRESHOLD = 1.15      # Mouth width ratio
```

### Changing Servo Pin

In `src/esp8266_servo/esp8266_servo.ino`:

```cpp
const int servoPin = D5;  // Change to your desired pin
```

---

## Performance Notes

- **Face Recognition**: ~30-60ms per frame (depends on hardware)
- **Action Detection**: Adds ~10-20ms overhead
- **MQTT Latency**: Typically <50ms on local network
- **Servo Response**: Depends on servo model (~100-200ms for SG90)

---

## Future Improvements (Phase 2+)

- Closed-loop control with feedback
- Multiple face tracking
- Gesture recognition
- Web dashboard for monitoring
- Improved action detection algorithms
- Calibration tools for servo mapping

---

## License & Credits

**Course:** Intelligent Robotics  
**Team:** 355 (User355)  
**Assignment:** Phase 1 - Distributed Vision-Control

**Technologies Used:**
- OpenCV for computer vision
- MediaPipe for face mesh detection
- ArcFace for face recognition
- MQTT for distributed communication
- ESP8266 for edge computing

---

## Support

For issues or questions:
1. Check the Troubleshooting section above
2. Review Serial Monitor output for ESP8266 errors
3. Check console output for Python errors
4. Verify all prerequisites are installed correctly

---

*Last Updated: Phase 1 - Distributed Vision-Control System*
