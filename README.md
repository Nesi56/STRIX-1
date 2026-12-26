# STRIX-1

**A drone camera that understands what it sees, and remembers what it can't see anymore.**

STRIX-1 is an AI co-pilot that runs on a Raspberry Pi 5 carried by a small drone. It spots objects, aims its
own camera, and answers questions like *"where is the ball?"* in plain English. The AI runs on the Pi
itself, with no cloud. You use it from a web browser on the same Wi-Fi.

## Watch the video

[![The STRIX-1 drone hovering indoors. Click to watch the video on YouTube](https://i.ytimg.com/vi/W0sJGwK9Wwg/maxresdefault.jpg)](https://www.youtube.com/watch?v=W0sJGwK9Wwg)

**[▶ Watch on YouTube](https://www.youtube.com/watch?v=W0sJGwK9Wwg)**

## See it in action

![The ball goes under a cup, the cups are shuffled, and STRIX-1 still knows where it is](docs/img/shell-game.gif)

*Demo mode, using a simulated camera and sensors. The ball goes under a cup, the cups are shuffled, and
STRIX-1 still knows which cup it is under. The language model was not installed for this recording, so the
built-in rule-based fallback wrote the replies.*

**[Try it without a drone](#try-it-on-your-laptop)** · **[Build it](#build-it-on-a-raspberry-pi-5)** · **[How it works](#how-it-works)** · **[All docs](#documentation)**

## What it can do

- **See:** finds objects in the live video and estimates how far away they are.
- **Remember:** keeps track of things that leave the picture or get hidden under a cup.
- **Aim:** tilts its own camera to find, follow or look back at something.
- **Talk:** ask questions or give camera commands in normal sentences.
- **Advise:** tells the pilot which way to turn and how far to move.
- **Record:** saves the video and all sensor data together.

> **The AI never flies the drone.** It only tilts the camera, and only within safe limits. A human pilot does
> all the flying. EMERGENCY STOP (or the Space key) turns the camera motor off until you turn it back on.

## Try it on your laptop

You don't need a drone or any hardware. You need Git, Python 3 and [Node.js](https://nodejs.org) 20.19 or newer.
On Windows, use WSL.

```bash
git clone https://github.com/Nesi56/STRIX-1.git && cd STRIX-1
cd frontend && npm ci && npm run build && cd ..
scripts/run_mock.sh
```

1. Open <http://localhost:8000> and sign in with the access token printed in the terminal.
2. Watch the ball go under a cup and the cups get shuffled.
3. Type **"where is the ball?"** in the chat.
4. Switch the demo to **Outdoor** and try **"Find the person and keep them centered"**.

## A look at the screen

![The STRIX-1 console, with a ball hidden under a cup](docs/img/shell-game.png)

| Where | What you see |
|---|---|
| **Left** | Health of each part, camera tilt controls, and the list of remembered objects |
| **Middle** | Live video. White boxes are objects it sees now; the dashed box is the hidden ball |
| **Right** | A 3D view of what it remembers, with the chat below |

**Have several drones?** The optional hub shows them all on one page ([guide](docs/HUB.md)):

![Two simulated drones side by side in the hub](docs/img/hub-fleet.png)

## How it works

```mermaid
flowchart LR
    C[Camera] --> Y[YOLO<br/>finds objects]
    S[Motion sensor] --> M[Memory<br/>where things are]
    Y --> M
    M --> Q[Qwen<br/>understands you and plans]
    T[Temperature sensor] --> Q
    U[You, in a browser] <--> Q
    Q --> V[Servo<br/>tilts the camera]
```

1. **YOLO**, a fast object detector, finds things in the camera image.
2. **The memory** combines each one with the drone's tilt and turn to work out where it is. If a ball
   disappears under a cup, the memory moves the ball along with that cup.
3. **Qwen**, a small AI language model, turns your request into simple camera moves and explains the result.
   If Qwen isn't running, simple built-in rules take over.

<details>
<summary><b>Detailed system diagram</b></summary>

```
                 ┌──────────────── Raspberry Pi 5 ────────────────────────────────────────┐
 Camera Module 3 ─▶ Picamera2 ─┬─▶ MJPEG stream ─────────────────────────────────────────┐ │
                               └─▶ YOLO (ONNX) ─▶ objects + distance + bearing ─┐       │ │
 MPU6050 ─▶ complementary filter ─▶ roll / pitch / yaw ──────────────────────────┤       │ │
 DHT11   ─▶ kernel IIO driver ────▶ temperature / humidity ──────────────────────┤       │ │
                                                                                  ▼       │ │
          Qwen (llama.cpp, local)  GENERATOR ─plan─▶ OBSERVER → PILOT → UNTIL ─▶ REPORT  │ │
                                                       │ (camera servo only)              │ │
 SG90 tilt servo ◀──────── ServoService (limits, slew, enable, e-stop) ◀──────┘          │ │
                 └────────────────────── FastAPI :8000 (REST + WebSocket) ───────────────┘─┘
                                                │ Wi-Fi
                                   Browser console (laptop / phone)
```

</details>

<details>
<summary><b>Every feature in detail</b></summary>

| Feature | Details |
|---|---|
| **Qwen co-pilot** | Turns your request into camera actions (`look`, `tilt`, `center`, `scan`, `find`, `track`, `goto`, `wait`) using schema-constrained JSON, so even a 2–3 B model always returns valid commands. It answers in short, plain sentences. If Qwen isn't running, a keyword planner and rule-based answers stand in. → [docs/AI.md](docs/AI.md) |
| **Qwen vision** | With the Qwen2.5-VL model (`scripts/setup_ai.sh`), "what do you see?" or IDENTIFY sends the current camera frame to Qwen, which describes it. It is not limited to YOLO's 80 classes. |
| **Object memory** | Every object is kept as a direction from the drone (IMU yaw/pitch/roll + servo tilt + image position) with an estimated range: **SEEN**, **REMEMBERED** (out of view / occluded, with an out-of-sight timer) or **HIDDEN** inside a cup or bowl, moving with it when the cups are shuffled. It re-identifies objects and corrects itself on reveal. → [docs/AI.md](docs/AI.md#object-memory-seen-vs-remembered-vs-hidden) |
| **Live 3D memory world** | The drone (driven by the MPU6050) with its camera view cone and every remembered object. Hidden objects glow *inside* see-through cups. Dashed boxes on the video show remembered objects behind or under things. |
| **Send to a remembered target** | "Where is the ball?" / AIM → the camera tilts back to the remembered object and Qwen tells the pilot which way to turn. The aircraft is never moved. |
| **Speaks up by itself** | Qwen comments when YOLO sees something new or an object goes under / comes out from a cup. |
| **YOLO stream** | YOLOX-Tiny by default: fast and light, 80 everyday objects incl. phones, cups and bottles. The optional **everyday model** (`--everyday`, YOLOv8n Open Images, 600 objects) adds pens, mugs and more. Green boxes show `cup 0.90 · ~0.7 m`. The row above the Qwen chat chooses what to look for. |
| **Distance & direction** | Pinhole model with typical object heights (HFOV 102°), labeled as estimates (±30 %). Bearing comes from image position; the radar shows a top-down view. |
| **Suggestions** | Computed from geometry and sensors, e.g. "Yaw right ~15°", "Advance ~3.9 m to a 1.5 m standoff", "Level the airframe first". |
| **Sensors** | MPU6050 at 100 Hz with a complementary filter (roll/pitch, *relative* yaw: no magnetometer), calibration and health checks. DHT11 through the Pi 5 kernel driver. |
| **Camera servo** | The original servo panel: **Enable control**, Center, −5°/+5° and an angle slider (keys: E enable, W/S tilt, C center, Space emergency stop). A task for Qwen turns control on by itself. SG90 signal on GPIO18 (pin 12), powered from the 52Pi board's 5 V. |
| **One-screen console** | Left: status (incl. CPU temperature), camera servo, memory list · center: live video · right: live 3D (world or drone close-up) above the Qwen chat with the YOLO targets, plus a recordings tab. **Start recording** saves the camera video and all sensor data together. |
| **Runs cool** | 720p camera stream, light detector, small Qwen model by default. YOLO slows down while Qwen thinks or the CPU passes 75 °C, and automatic comments skip the camera image. |
| **Demo mode** | `STRIX_MOCK=true` gives a synthetic camera (a **shell game** with three cups and a ball, or an outdoor scene), IMU and DHT with ground-truth detections, all labeled **SYNTHETIC**. A missing real device shows *disconnected*, never fake data. |

</details>

## Build it on a Raspberry Pi 5

### Parts

| Part | Job |
|---|---|
| Raspberry Pi 5 | Runs everything |
| Camera Module 3 Wide | Video |
| SG90 servo | Tilts the camera |
| MPU6050 | Senses tilt and turning |
| DHT11 | Temperature and humidity |
| 52Pi PD power board | Powers the servo with 5 V |
| 250 mm quadcopter (SpeedyFPV ZMR250) | Carries it all |

### Wiring

![Wiring diagram: MPU6050, DHT11, SG90 servo and camera connected to the Raspberry Pi 5](docs/img/wiring.png)

**Never power the servo from a GPIO pin.** Use a regulated 5 V supply that shares ground with the Pi, and check
the 52Pi board's 5 V rating first. More detail: [docs/HARDWARE.md](docs/HARDWARE.md).

### Install

Run these on the Pi. The second step reboots it.

```bash
git clone https://github.com/Nesi56/STRIX-1.git ~/STRIX-1 && cd ~/STRIX-1
scripts/install_pi.sh                 # software, access token, web page
scripts/install_pi.sh --skip-apt --skip-frontend --configure-boot --groups && sudo reboot
```

After the reboot:

```bash
cd ~/STRIX-1
scripts/setup_ai.sh                   # download the AI models (once)
scripts/verify_all.sh                 # check the sensors, camera and power
scripts/install_pi.sh --skip-apt --skip-frontend --systemd   # start automatically
```

Then open `http://<hostname>.local:8000` on your laptop. Step-by-step guide: [docs/SETUP_PI.md](docs/SETUP_PI.md).
Something not working? See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

## Project status

The drone flies ([video](https://www.youtube.com/watch?v=W0sJGwK9Wwg)), and the full app works in demo mode with automated tests.
**The app still needs to be validated on the real hardware**,
including the sensors, the servo, AI speed on the Pi, and the memory with real cups.

<details>
<summary><b>What is verified and what isn't</b></summary>

Built and tested without the physical drone (x86-64 Linux, demo mode, headless browser). Verified:
- the full console
- the agent (keyword planner, plus Qwen protocol against a simulated llama-server)
- tracking in the synthetic scene
- **the YOLOX-S and YOLOX-Tiny models on real photos** (person 0.93 / bus 0.94, person 0.88)
- auth and recording

**Needs validation on the Pi** ([docs/HARDWARE_VERIFICATION.md](docs/HARDWARE_VERIFICATION.md)):
- real sensor/servo/camera I/O
- detector FPS on the Pi 5 CPU
- Qwen speed and plan quality
- the YOLO11n export path
- `scripts/setup_ai.sh` end to end, and Qwen-VL image latency on the Pi 5 CPU
- the servo tilt direction (`STRIX_SERVO_UP_IS_POSITIVE`)
- the object memory with real cups, a real ball and real YOLO on the Pi (verified here only with the synthetic shell game)
- the 52Pi board's servo power capacity

</details>

## For developers

```bash
scripts/run_tests.sh      # backend pytest + frontend typecheck, vitest, production build
```

<details>
<summary><b>What the tests cover</b></summary>

The tests cover:
- agent planning, validation, servo skills, tracking, emergency stop and the offline fallback (simulated llama-server)
- object memory: hide/carry/reveal, out of view vs. occluded, re-identification, the synthetic shell game at 2–4 detector FPS, `goto`
- YOLOv8/YOLOX decoding, NMS, distance geometry and prompts
- sensor parsing, orientation filter, calibration and servo limits
- auth, WebSocket and REST validation
- recording/export, the MJPEG parser and clock sync

</details>

<details>
<summary><b>Project structure</b></summary>

```
backend/app/services/  agent_service (Qwen agent) · ai_context (grounding, suggestions, prompts) · ai_qwen_service
                       memory_service (object memory: seen / remembered / hidden, containment)
                       detector_service + detector (YOLO/YOLOX/HOG, distance) · camera_service · imu_service
                       dht_service · servo_service · telemetry_service · recording_service · system_monitor
                       mapping_service (localization status, experimental VO) · container
backend/app/api/       api.py (REST) · websocket.py · auth.py · network_guard.py
backend/tests/         pytest suite (demo mode, simulated llama-server)
frontend/src/          console UI: components/console/* (TopBar, StatusCorner, ManualControls, PromptsPanel,
                       VideoFeed (+ servo buttons), DronePanel, MemoryPanel, ChatPanel (Qwen + YOLO, Recordings tab)),
                       components/memory/WorldScene (live 3D memory), React Three Fiber, Recharts
scripts/               install, run, verification, detector model, llama.cpp/Qwen helpers
config/ docs/          systemd units, boot overlay block · setup, hardware, AI, API, judge guide
```

</details>

## Documentation

| I want to… | Read |
|---|---|
| Set up the Raspberry Pi | [SETUP_PI](docs/SETUP_PI.md) |
| Wire the parts | [HARDWARE](docs/HARDWARE.md) |
| Check my build | [HARDWARE_VERIFICATION](docs/HARDWARE_VERIFICATION.md) |
| Fix a problem | [TROUBLESHOOTING](docs/TROUBLESHOOTING.md) |
| Understand the AI and memory | [AI](docs/AI.md) |
| Detect my own objects | [CUSTOM_MODEL](docs/CUSTOM_MODEL.md) |
| Run several drones | [HUB](docs/HUB.md) |
| Simulate drones with PX4 + Gazebo | [SIMULATION](docs/SIMULATION.md) |
| Add more sensors | [SENSORS](docs/SENSORS.md) |
| Dig into the code | [ARCHITECTURE](docs/ARCHITECTURE.md) · [API](docs/API.md) · [STREAMING](docs/STREAMING.md) |
| Read the project story | [DEVPOST](docs/DEVPOST.md) |

## License

MIT — see [LICENSE](LICENSE). Optional models have their own licenses: YOLOX-Tiny/YOLOX-S (Apache-2.0), YOLOv8n Open Images (AGPL-3.0),
Ultralytics YOLO11 (AGPL-3.0), Qwen2.5-1.5B (Apache-2.0), Qwen2.5-3B (Qwen Research License — check its terms
for your use). Always confirm on the model card.
