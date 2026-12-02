# Face-Tracking Turret

A pan/tilt turret that finds a face with computer vision and keeps it centered using PID control with latency compensation.

[![Turret showcase](media/turret_demo.gif)](https://github.com/user-attachments/assets/9e57f100-1843-4048-a85a-4286756b9067)

▶ **[Watch the 30-second showcase](https://github.com/user-attachments/assets/9e57f100-1843-4048-a85a-4286756b9067)**: tracking, range of motion, and the snap-fit teardown, rendered in Blender.  

**Status:** 🚧 In progress. The ESP32-S3 camera streams to the laptop over WiFi and face tracking runs live on it. The 3D-printed mount is designed and the first test print is underway. Servo wiring is next.

## How it works
1. **ESP32-S3** captures video and streams it over WiFi
2. The laptop runs the **YuNet** neural-network face detector (OpenCV)
3. Converts the face position into the **angle of the target** in the room
4. **Predicts** where the target is now, compensating for camera and WiFi delay
5. **PID controller** turns the remaining error into pan/tilt turning speed
6. A **state machine** decides what to do: SCANNING → TRACKING → LOCKED

## Features
- **Robust detection:** YuNet handles head tilts and angles that a classic Haar cascade misses
- **Sticky targeting:** keeps following the same person, even if someone else steps in
- **Smoothing + deadband:** filters detection jitter so the turret holds still when the target does (no servo buzz)
- **Lock-on with hysteresis:** the lock zone scales with face size and gets bigger once locked
- **Zigzag scan mode:** sweeps row by row when nobody is visible, starting in the direction the target was last heading
- **Latency compensation:** a Smith-predictor-style correction (accounts for how far the turret moved since the frame was taken) plus velocity lead (aims where the target is heading)
- **Hardware-independent design:** `Tracker` (the brain) is separate from the turret, so the simulator and real hardware are swappable with one line
- **Virtual turret simulator:** tune the control with simulated delay before touching hardware, with live PID sliders and a `p` key to toggle prediction

## Results so far
| Metric | Value |
|---|---|
| Tracking speed (laptop webcam) | ~40–50 FPS |
| Tracking speed (ESP32-S3 camera over WiFi) | ~15–20 FPS |
| Tuned gains (in simulation) | KP = 3.0, KI = 0, KD = 0.06 |
| Simulated latency | 200 ms |

### Engineering notes
- **Overshoot from delay:** with latency, a high KP alone oscillates. KD damps it.
- **Freezing while locked hurt tracking:** the turret lost fast-moving targets, so it now keeps correcting at all times and "locked" is only a status.
- **KI stays at 0:** the turret's angle already builds up over time, which removes steady-state error on its own.
- **Prediction:** at 350 ms of delay, tracking without prediction trails behind and overshoots, while prediction keeps the aim ahead of the target and settles faster.
- **Jitter at rest:** detector noise of a few pixels caused constant small corrections, so a deadband on both error and target speed fixed it.
- **Camera sensor surprise:** the board shipped with a **GC0308** sensor (PID 0x9b), which has no hardware JPEG. Switched the camera to RGB565 and let the ESP32 encode JPEG in software.
- **Stream lag:** frames were queuing up, so the stream showed old frames. Fixed with `CAMERA_GRAB_LATEST` and a lower JPEG quality (80 → 50), which roughly doubled the FPS from ~9 to 15–20.

## Mechanical design (CAD)

![Exploded view of the snap-fit mount](media/turret_exploded.jpg)

A custom pan/tilt mount, modeled in **Blender** and built around the real parts. It's designed to **snap together**: the only screws are the 2 horn screws that come with the servos.

| Part | File | How it attaches |
|---|---|---|
| Base + breadboard bay | `cad/turret_base.stl` | Pan servo drops into the tower and snaps under two flexible hooks; a 400-point breadboard sits in the bay behind it |
| Pan yoke | `cad/turret_pan_yoke.stl` | Rides on the pan servo horn; holds the tilt servo and the pivot peg |
| Camera cradle | `cad/turret_camera_cradle.stl` | Drops onto the tilt horn and clicks onto the pivot peg with a C-clip; the board slides in from the top and clicks past two bumps |
| Shoulder pods (print 2) | `cad/turret_shoulder_cover_PRINT_2.stl` | Snap-fit hooks; the left pod clamps the tilt servo against the arm |

**Design decisions**
- **No load on the servo bearings:** an anti-tip ring on the tower sits 0.8 mm under the yoke and catches any wobble, so the pan servo only has to turn the top, not hold it level.
- **Balanced:** the tilt cradle pivots through its center of mass and is supported on both sides (servo horn + C-clip pivot).
- **Fitted to the real board:** the cradle holds the Freenove ESP32-S3 by its edges, rests on the header plastic, leaves room for the antenna overhang and the SD slot, and lets the pins poke through the back so jumper wires plug in behind it.
- **Symmetric shoulder pods:** they hide the tilt servo and pivot, and make the turret look balanced.
- **Verified in software before printing:** every part was collision-checked, both seated and through a full tilt (±90°) and pan sweep. The assembly and teardown paths were checked frame by frame for parts passing through each other.

**Print settings:** PLA · 0.2 mm layers · 3 walls · 20–25% infill · **no supports** (files are already oriented for printing). Fits a 200 × 200 mm bed.

**Assembly order**
1. Snap the pan servo into the tower, add its horn + horn screw, then set the yoke on top
2. Push the tilt servo through the left arm, then snap on both shoulder pods
3. Add the tilt horn + horn screw (pointing straight up), then press the cradle down until it clicks
4. Slide the board in from the top until it clicks

The `.blend` files in `cad/` include an interactive rig (pan/tilt sliders on `TURRET_CONTROLS`) and the showcase animation.

## Files
| File | What it does |
|---|---|
| `main.py` | Runs the loop: picks a turret (sim or real) and connects it to the tracker |
| `tracker.py` | The brain: detection, PID, scan mode, prediction (hardware-independent) |
| `sim_turret.py` | Virtual turret: webcam crop with simulated delay |
| `face_track.py` | Simple tracker; works with the laptop webcam or the ESP32 stream |
| `esp32_camera/` | ESP32-S3 firmware: camera + WiFi video stream (Arduino) |
| `face_detection_yunet_2023mar.onnx` | YuNet face detection model (from OpenCV Zoo) |
| `cad/` | 3D-printable STLs, Bambu Studio project, and Blender files (mount + showcase) |
| `media/` | Showcase videos, demo GIF, and renders |

## Run it
**Simulator (laptop webcam only):**
```
pip install "opencv-python<5"
python main.py
```
Two windows open: **World** (the full scene, with the turret's aim shown as a box) and **Turret view** (what the turret sees, plus PID sliders). Press `p` to toggle prediction and `q` to quit.

**ESP32 camera:**
1. Copy `esp32_camera/secrets.example.h` to `secrets.h` and add your WiFi details (must be 2.4 GHz)
2. In the Arduino IDE, use board **ESP32S3 Dev Module**, PSRAM **OPI PSRAM**, Flash **8MB**, Partition **8M with spiffs**, USB CDC On Boot **Disabled**
3. Upload, open the Serial Monitor (115200), and copy the IP it prints
4. Put that IP in `face_track.py`, then run `python face_track.py`

## Hardware
- Freenove ESP32-S3 camera board (GC0308 sensor)
- 2× MG90S metal-gear servos (pan + tilt)
- Active buzzer module + red 5 mm LED with a 220 Ω resistor for lock-on
- 680 µF capacitor across the servo power rail (prevents brownout resets)
- 400-point breadboard + jumper wires
- Custom 3D-printed snap-fit mount (4 parts, see [Mechanical design](#mechanical-design-cad))

## Roadmap
- [x] Face detection + tracking on webcam
- [x] PID control with smoothing and sticky targeting
- [x] Virtual turret simulator with latency + live tuning
- [x] Zigzag scan mode
- [x] Latency compensation (prediction) + deadband
- [x] Refactor into hardware-independent tracker
- [x] Stream ESP32-S3 camera to laptop over WiFi
- [x] Design a 3D-printable snap-fit pan/tilt mount (Blender)
- [x] Rendered showcase video
- [ ] Print and fit-check the mount
- [ ] Wire servos, LED and buzzer; drive real servos from the tracking output
- [ ] Re-tune PID on real hardware and measure real latency
- [ ] Real-world demo video

## Built with
Python · OpenCV · YuNet · PID control · ESP32-S3 · Arduino C++ · Blender (CAD + rendering)
