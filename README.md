# 🎓 SFRA — Smart Face Recognition Attendance System

An IoT-based automated attendance system that combines **face detection** (Python + OpenCV) with an **ESP32/Arduino microcontroller** to detect student presence, log attendance, and provide real-time audio-visual feedback.

---

## 📸 How It Works

1. A **webcam** captures live video and runs face detection using OpenCV's Haar Cascade classifier.
2. When a face is detected, the Python script sends a signal (`'1'`) to the Arduino/ESP32 via **Serial (USB)**.
3. The microcontroller reacts with **LED indicators**, **buzzer beeps**, and **OLED display messages**.
4. An **ultrasonic sensor** monitors proximity — triggering a DANGER alert if someone is too close.
5. Attendance is saved to a local **`attendance.txt`** file with a timestamp.

---

## 🛠️ Hardware Requirements

| Component | Details |
|---|---|
| Microcontroller | ESP32 or Arduino (with `tone()` support) |
| OLED Display | SSD1306 128×64, I2C (address `0x3C`) |
| Ultrasonic Sensor | HC-SR04 |
| LED | Any standard LED |
| Buzzer | Active or passive buzzer |
| Webcam | USB or built-in camera |
| USB Cable | For Serial communication between PC and MCU |

### Pin Connections

| Component | Pin |
|---|---|
| LED | GPIO 2 |
| Buzzer | GPIO 4 |
| HC-SR04 TRIG | GPIO 12 |
| HC-SR04 ECHO | GPIO 14 |
| OLED SDA | Default I2C SDA |
| OLED SCL | Default I2C SCL |

---

## 💻 Software Requirements

### Arduino Libraries
Install these via the Arduino Library Manager:
- [`Adafruit GFX Library`](https://github.com/adafruit/Adafruit-GFX-Library)
- [`Adafruit SSD1306`](https://github.com/adafruit/Adafruit_SSD1306)
- `Wire` (built-in)

### Python Dependencies
```bash
pip install opencv-python pyserial
```

> Python 3.7+ recommended.

---

## 🚀 Setup & Usage

### 1. Upload Arduino Code
- Open `sfra.ino` in the Arduino IDE.
- Select your board (e.g., **ESP32 Dev Module** or **Arduino Uno**).
- Upload the sketch.

### 2. Find Your Serial Port
- **Linux/macOS:** `/dev/ttyACM0` or `/dev/ttyUSB0`
- **Windows:** `COM3`, `COM4`, etc.

Update this line in the Python script if needed:
```python
arduino = serial.Serial('/dev/ttyACM0', 9600)
```

### 3. Run the Python Script
```bash
python attendance.py
```

- A live camera window titled **"SMART ATTENDANCE ROBOT"** will open.
- Press **`q`** to quit.

---

## 📋 OLED Display States

| Display Message | Meaning |
|---|---|
| `SFRA` | Boot screen (startup) |
| `DANGER` | Object detected closer than 15 cm |
| `PRESENT` | Face detected within 15–60 cm range |
| `NO FACE` | In range but no face detected |
| `COME CLOSER` | Object/person is beyond 60 cm |

---

## 🔊 Buzzer Behavior

| Event | Frequency | Duration |
|---|---|---|
| Object too close (DANGER) | 2000 Hz | 120 ms |
| New face detected (PRESENT) | 1500 Hz | 150 ms |

---

## 📁 Attendance Log

Attendance is saved to **`attendance.txt`** in the same directory as the Python script.

**Example entry:**
```
STUDENT PRESENT - 2025-04-21 09:15:32.481203
```

- Each student is logged **once per session** (`present_marked` flag resets when the face leaves frame for more than 2 seconds).
- To support multiple named students, extend the `mark_attendance()` function with a face recognition library (e.g., `face_recognition`).

---

## 📂 Project Structure

```
sfra/
├── sfra.ino          # Arduino/ESP32 firmware
├── attendance.py     # Python face detection + serial script
├── attendance.txt    # Auto-generated attendance log
└── README.md
```

---

## ⚠️ Troubleshooting

| Problem | Solution |
|---|---|
| Serial port not found | Check device manager / `ls /dev/tty*` and update the port in `attendance.py` |
| OLED not displaying | Verify I2C address is `0x3C`; try `0x3D` if needed |
| Camera not opening | Change `cv2.VideoCapture(0)` index to `1` or `2` |
| `tone()` not working on ESP32 | Use `ledc` PWM methods or the `ESP32Tone` library |
| Buzzer always on | Confirm `digitalWrite(BUZZER, LOW)` runs in `setup()`; check active vs passive buzzer wiring |

---

## 🔮 Future Improvements

- [ ] Named student recognition using the `face_recognition` library
- [ ] Export attendance to CSV or Google Sheets
- [ ] Wi-Fi log upload (ESP32 only)
- [ ] Multiple face tracking in a single frame
- [ ] Admin dashboard / web UI

---

## 📄 License

This project is open-source and free to use for educational purposes.
