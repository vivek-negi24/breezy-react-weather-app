# Weather App — TSX + ESP8266 + Firebase

A full‑stack weather dashboard that combines **global weather** (via OpenWeatherMap) with **real‑time room temperature & humidity** from an **ESP8266** microcontroller. Live readings are stored in **Firebase** and displayed on both the web app and the device. The app also shows the **previous 5 days** of global weather data.

> ✨ Tech highlights: React/TypeScript (TSX), ESP8266 (C++), Firebase, OpenWeatherMap API.

---

## Table of Contents

* [Features](#features)
* [Architecture](#architecture)
* [Tech Stack](#tech-stack)
* [Demo](#demo)
* [Screenshots](#screenshots)
* [Project Structure](#project-structure)
* [Getting Started](#getting-started)

  * [1) Prerequisites](#1-prerequisites)
  * [2) Clone & Install](#2-clone--install)
  * [3) Configure Environment](#3-configure-environment)
  * [4) Run the Web App](#4-run-the-web-app)
  * [5) Flash the ESP8266](#5-flash-the-esp8266)
* [Data Flow](#data-flow)
* [Firebase Data Model](#firebase-data-model)
* [ESP8266 Firmware Notes](#esp8266-firmware-notes)
* [Security Notes](#security-notes)
* [Roadmap](#roadmap)
* [Troubleshooting](#troubleshooting)
* [License](#license)
* [Acknowledgements](#acknowledgements)

---

## Features

* 🌍 **Global Weather**: Current conditions + last 5 days for any city using OpenWeatherMap.
* 🏠 **Room Sensor**: Live temperature & humidity from ESP8266 (e.g., DHT11/DHT22/AM2302).
* 🔁 **Realtime Updates**: Sensor data is streamed to Firebase and auto-updates the UI.
* 💾 **Persistence**: Sensor readings stored in Firebase for history and analytics.
* 🖥️ **Responsive UI**: TSX/React UI with clean charts and cards.
* 🔐 **Config via .env**: API keys and Firebase config are kept out of source.

> 💡 Tip: Replace placeholder values in `.env` and firmware with your real keys.

---

## Architecture

```
[ESP8266] --(Wi‑Fi)--> [Firebase (Firestore or Realtime DB)] <--> [React/TSX Web App]
                                   |                                |
                                   └----> [OpenWeatherMap API] <-----┘
```

* The **ESP8266** reads temperature/humidity and pushes it to **Firebase**.
* The **Web App** subscribes to Firebase for **live** sensor updates.
* For a selected location/city, the Web App calls **OpenWeatherMap** for current and **5-day** historical data.\*

> \*OpenWeatherMap’s historical access may require the **One Call API** (time machine) depending on your plan. See their docs.

---

## Tech Stack

* **Frontend**: React + TypeScript (TSX), Vite/CRA (update if different)
* **Microcontroller**: ESP8266 (NodeMCU/WeMos D1 mini) — C++ with Arduino core
* **Backend/DB**: Firebase (choose one) — Firestore **or** Realtime Database
* **Auth/Secrets**: .env for keys, Firebase SDK client config
* **APIs**: OpenWeatherMap (Current + Historical/One Call)




## Project Structure

```
weather-app/
├─ web/                         # React + TSX frontend
│  ├─ src/
│  │  ├─ components/
│  │  ├─ pages/
│  │  ├─ hooks/
│  │  ├─ lib/                   # Firebase client, API helpers
│  │  ├─ types/
│  │  └─ main.tsx
│  ├─ public/
│  ├─ .env.example              # Copy to .env and fill values
│  └─ package.json
│
├─ firmware/                    # ESP8266 code (C++/Arduino)
│  ├─ src/
│  │  └─ main.ino               # or .cpp if using PlatformIO
│  ├─ platformio.ini            # if using PlatformIO (optional)
│  └─ README.md
│
├─ docs/
│  └─ screenshots/
│
└─ README.md
```

---

## Getting Started

### 1) Prerequisites

* **Node.js** ≥ 18, npm or pnpm/yarn
* **OpenWeatherMap** API key — [https://openweathermap.org/](https://openweathermap.org/)
* **Firebase** project — [https://console.firebase.google.com/](https://console.firebase.google.com/)
* **ESP8266 toolchain**:

  * Arduino IDE + **ESP8266 board support**, or
  * **PlatformIO** (VS Code extension)
  * Sensor library (e.g., `DHT sensor library` by Adafruit) if using DHTxx

### 2) Clone & Install

```bash
# Clone
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

# Web app deps
cd web
npm install
# or pnpm install / yarn
```

### 3) Configure Environment

Create `web/.env` from `web/.env.example` and fill in values:

```
VITE_OWM_API_KEY=your_openweather_api_key
VITE_FIREBASE_API_KEY=...
VITE_FIREBASE_AUTH_DOMAIN=...
VITE_FIREBASE_PROJECT_ID=...
VITE_FIREBASE_STORAGE_BUCKET=...
VITE_FIREBASE_MESSAGING_SENDER_ID=...
VITE_FIREBASE_APP_ID=...
# If using Realtime Database
VITE_FIREBASE_DATABASE_URL=...
```

> For Firebase, add your app in the console (Web) and copy the config.

### 4) Run the Web App

```bash
cd web
npm run dev
# open the printed localhost URL
```

### 5) Flash the ESP8266

* Open `firmware/src/main.ino` (or `.cpp`) in Arduino IDE or VS Code/PlatformIO.
* Set your Wi‑Fi SSID/PASSWORD, Firebase project details, and any sensor pins.
* Select **Board**: `NodeMCU 1.0 (ESP-12E)` or your model.
* Connect the board via USB and **Upload**.

> **Firebase Choice**: You can use **Firestore** or **Realtime Database**. Realtime DB is simplest for streaming values; Firestore works too with snapshot listeners. Update both firmware and web app accordingly.

---

## Data Flow

1. The ESP8266 reads **temperature** and **humidity** at an interval (e.g., every 5–10 seconds).
2. It pushes the reading to Firebase: `temperature`, `humidity`, `timestamp` (and optional device id).
3. The web app subscribes to the Firebase collection/path and renders live cards/charts.
4. The user searches/selects a **city**; the web app calls OpenWeatherMap for **current** and **last 5 days** data and displays it.

---

## Firebase Data Model

> Example for **Realtime Database** (recommended for streaming):

```
/rooms/<deviceId>/latest {
  temperature: number,
  humidity: number,
  timestamp: number
}

/rooms/<deviceId>/history/<autoId> {
  temperature: number,
  humidity: number,
  timestamp: number
}
```

> Example for **Firestore**:

```
collections:
  rooms (doc: <deviceId>)
    fields: { name, createdAt }
    subcollections:
      latest (doc: current)
        fields: { temperature, humidity, timestamp }
      history (doc: auto)
        fields: { temperature, humidity, timestamp }
```

Make sure the **firmware** and **web** use the same path.

---

## ESP8266 Firmware Notes

* Suggested libraries:

  * `ESP8266WiFi.h`
  * `Firebase_ESP_Client` **or** `ESP8266Firebase` (depending on DB choice)
  * Sensor library (e.g., `DHT.h`)
* Minimal payload example (pseudo‑code):

```cpp
// PSEUDO-CODE — adapt to your libraries
float t = readTemperature();
float h = readHumidity();
unsigned long ts = millis(); // or epoch seconds

// Realtime DB path: /rooms/<deviceId>/latest
push("/rooms/" + deviceId + "/latest", {
  temperature: t,
  humidity: h,
  timestamp: now()
});

// Append to history
push("/rooms/" + deviceId + "/history", { t, h, timestamp: now() });
```

* Use **NTP** or Firebase server timestamp for consistent time.

---

## Security Notes

* **Never commit** real API keys; use `.env` and `.gitignore`.
* Restrict Firebase rules to your needs (read‑only for public, write‑only for device):

```jsonc
// Realtime Database rules (example: device writes, public reads)
{
  "rules": {
    "rooms": {
      ".read": true,
      "$deviceId": {
        "latest": { ".write": "auth != null && auth.token.deviceId == $deviceId" },
        "history": { ".write": "auth != null && auth.token.deviceId == $deviceId" }
      }
    }
  }
}
```

> Adjust rules if you don’t use authentication; for public projects, prefer read‑only or lock down writes.

---

## Roadmap

* [ ] Device management (name, location, last‑seen)
* [ ] Alerts (high/low temperature notifications)
* [ ] Export CSV of history
* [ ] Offline caching in web app
* [ ] Multi‑device dashboards

---

## Troubleshooting

* **No data in UI**: Check Firebase config in `.env`, verify rules and paths.
* **ESP8266 not writing**: Confirm Wi‑Fi credentials, Firebase creds, and that the clock/time is correct.
* **OpenWeather errors**: Verify API key, plan limits, and endpoint (One Call for history).
* **CORS issues**: Use serverless proxy or ensure you call from the client correctly with HTTPS.

---



## Acknowledgements

* OpenWeatherMap for global weather data
* Firebase team & community libraries
* Adafruit & Arduino community for sensor libs

---

### How to Contribute

1. Fork the repo
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Commit changes: `git commit -m "feat: add ..."`
4. Push: `git push origin feat/my-feature`
5. Open a Pull Request

---

