# WaveSight
ESP32 Wi‑Fi CSI radar for human presence &amp; movement detection. Privacy‑first — no cameras, no sensors, just Wi-Fi signal jitter. Real‑time WEB UI dashboard with live RSSI/jitter charts, auto‑calibration, GPIO/LED outputs.

<img width="1147" height="640" alt="wavesight" src="https://github.com/user-attachments/assets/f3ab63c1-5609-4376-8413-d078138ca28c" />

# Features
## ✨ Full Feature List

### 🧠 Core Radar & Sensing
- **Wi‑Fi CSI‑based human detection** – uses channel state information jitter, no cameras or additional sensors.
- **Presence detection** – determines if someone is in the room (configurable timeout).
- **Movement detection** – real‑time motion sensing with moving‑window filtering.
- **Auto‑calibration** – learns the empty‑room threshold automatically; takes ~60 s (adjustable).
- **GPIO output** – dedicated pins for `someone` and `move` status to trigger external devices.

### 🖥️ Web Dashboard
- **Liquid‑glass UI** – modern, animated Apple‑inspired interface.
- **Live charts** – rolling RSSI and Jitter graphs with live numeric values.
- **Status tiles** – someone presence, movement, calibration state.
- **Full settings control** – Wi‑Fi connection, radar parameters, pin config, LED toggle.
- **Responsive design** – works on desktop, tablet, and mobile.

### 🔐 Security & Authentication
- **Session‑based login** – secure with password (default `admin/admin`).
- **Admin password change** – update from the UI, stored in NVS.
- **All endpoints protected** – HTTP 401 for unauthorised access.

### 📶 Wi‑Fi Management
- **STA mode** – connect to your home router with stored credentials.
- **Wi‑Fi scan** – scan and select networks from the dashboard.
- **Auto‑reconnect** – background reconnection loop with configurable interval.
- **SoftAP fallback** – automatically starts a configuration hotspot when no credentials are saved.
- **Button‑triggered SoftAP** – short button press toggles config mode.

### 💡 LED & Physical Feedback
- **WS2812 RGB LED** – visual feedback for different states:
  - Breathing blue – SoftAP/config mode.
  - Breathing purple – no Wi‑Fi credentials.
  - Breathing red – disconnected / trying to reconnect.
  - Yellow blink – calibration in progress.
  - Green – movement detected.
  - White – someone present.
- **LED on/off control** – enable/disable from dashboard (persisted in NVS).

### ⚙️ Device Management
- **Reboot** – from web UI.
- **Factory reset** – clears all settings (also accessible via long button press).
- **Wi‑Fi reset** – clears stored credentials only (medium‑long button press).
- **Pin configuration** – change WS2812, someone, and move GPIOs via UI.

### 📡 Backend & Connectivity
- **ESP‑IDF v5.4** – native framework, no Arduino dependencies.
- **Regular router ping** – keeps Wi‑Fi link active for radar data collection.
- **NVS storage** – all settings survive power cycle.
- **cJSON REST API** – clean JSON endpoints for status, config, calibration, etc.

### 🔩 Developer Friendly
- **Modular code** – separate handlers for radar, Wi‑Fi, HTTP, authentication.
- **SoftAP button handling** – ISR + queue‑based, debounced, with short/long press detection.
- **Clean HTML/CSS/JS** – self‑contained raw string for easy modification.
- **ESP32‑C3/S3 compatible** – pin mapping adapts automatically.
