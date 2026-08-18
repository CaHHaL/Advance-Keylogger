# Network Telemetry & Monitoring Lab (PoC)

A lightweight, Python-based client-server PoC designed for network socket streaming, modular packet framing, and adaptive bandwidth control. This lab project demonstrates real-time network transmission of multi-stream data—including desktop captures, webcam frames, and keystroke logs—between an endpoint client and a central receiving server over a local TCP connection.

---

## Features

* **Custom Binary Protocol Framing:** Custom socket communication using standard `struct` packing to prevent TCP packet fragmentation or merging.
* **Adaptive Network Throttling:** Automatically calculates socket transmission duration and dynamically adjusts JPEG image quality and sleep intervals based on latency.
* **In-Memory Image Processing:** Captures and encodes screenshots and webcam frames directly in RAM (`io.BytesIO` / OpenCV memory buffers) without temporary local file storage.
* **Automated Dependency Handling:** Checks for missing Python libraries (`pillow`, `pynput`, `opencv-python`) on startup and automatically installs them via `pip`.
* **Multi-Stream Receiver:** Organizes incoming data streams into separate directories (`screenshots/`, `webcam/`, and `logs/`) with millisecond-precision timestamps.

---

## Architecture & Communication Protocol

The system utilizes a custom application-layer protocol built on top of standard TCP sockets:

```text
+-----------------------+---------------------+------------------------+------------------+
| Header Length (4B)    | Header Type (N B)   | Payload Length (4B/8B) | Payload (Data)   |
| Big-Endian uint32     | UTF-8 Encoded String| uint32 (Key) / uint64  | Binary / Bytes   |
+-----------------------+---------------------+------------------------+------------------+


Packet Types
KEY: ASCII key string sequence. Length header: uint32 (!I).

SCREENSHOT: JPEG encoded desktop image. Length header: uint64 (!Q).

WEBCAM: JPEG encoded webcam frame. Length header: uint64 (!Q).

Prerequisites
Python 3.8+ installed on both the target system and the server machine.

Network Connectivity: Unrestricted TCP connection on the designated port (Default: 5000) between client and server.

Dependencies
The server and client rely on the following Python packages:

pillow (Image handling)

pynput (Input monitoring)

opencv-python (Webcam capture and matrix processing)

Installation & Setup
1. Server Setup (Kali Linux / Receiver)
Clone the repository and run the receiver server:


git clone [https://github.com/your-username/network-telemetry-lab.git](https://github.com/your-username/network-telemetry-lab.git)
cd network-telemetry-lab
python3 receiver.py

The server automatically initializes a received_data/ directory structure upon launch:


received_data/
├── logs/
│   └── keystrokes.txt
├── screenshots/
│   └── screenshot_YYYYMMDD_HHMMSS_mmm.jpg
└── webcam/
    └── webcam_YYYYMMDD_HHMMSS_mmm.jpg



2. Client Setup (Target Machine)
Open client.py in a text editor and modify KALI_IP and PORT to point to your receiver host:

Python
KALI_IP = "192.168.x.x"  # Replace with receiver IP address
PORT = 5000
Execute the client script:

Bash
python client.py
Note: On Linux systems, execution may require root permissions or display server access (DISPLAY=:0) to capture screen inputs.

Usage Example
Upon running receiver.py, the server binds to 0.0.0.0:5000 and waits for incoming connections:



============================================================
 Educational Monitoring Lab - Kali Receiver Server
============================================================
[*] Listening on TCP port 5000...
[*] Saving files to: ./received_data/

[+] Incoming connection from 192.168.233.130:52104
[2026-08-17 23:40:00] KEYSTROKES: c,a,h,a,l
[2026-08-17 23:40:01] Saved Desktop SS: received_data/screenshots/screenshot_20260817_234001_123.jpg (124 KB)
[2026-08-17 23:40:02] Saved Webcam SS:  received_data/webcam/webcam_20260817_234002_456.jpg (45 KB)




Technical Remarks & Operational Considerations
Threading & Queues: Uses Python's thread-safe queue.Queue to prevent race conditions when reading user input across background threads.

Socket Blocking Behavior: The client calculates sendall() delays using time.perf_counter(). If network backpressure occurs, the client dynamically lowers JPEG quality to reduce payload sizes down to MIN_QUALITY.

Hardware Resource Locking: OpenCV resources are managed using try...finally structures to ensure video capture devices (cv2.VideoCapture) release properly upon execution interrupts.

Disclaimer
IMPORTANT: This repository is developed strictly for educational research, network protocol analysis, and authorized laboratory testing. Running telemetry or input monitoring tools on endpoints without explicit, prior written authorization from the system owner is strictly prohibited and violates local and international cyber laws. The authors assume no responsibility or liability for misuse or unauthorized deployment of this codebase.