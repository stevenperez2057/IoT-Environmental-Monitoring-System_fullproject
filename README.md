# IoT Environmental Monitoring System
This real-time environmental monitoring system, based on the ESP32, is designed to measure and track temperature, humidity, CO, and NO2 levels. The project integrates embedded hardware, an on-device display interface, a backend for data storage, and a remote monitoring application. It is well-suited for use in laboratories, classrooms, small workshops, or any environment requiring localized air quality alerts.

The device can operate independently via an onboard touchscreen while simultaneously synchronizing data to a backend server whenever a WiFi connection is available. Users can view real-time measurements, adjust alert thresholds, toggle between automatic and manual control modes, and monitor the status of relays and the buzzer—either through the device’s own interface or via the remote application.

## Project Images

| Front View of the Device | Overall View |
| --- | --- |
| ![Front view of the IoT device](images/Picture1.png) | ![Completed IoT device with enclosure and ports](images/Picture2.png) |

| Automatic Mode Interface | Manual Mode Interface |
| --- | --- |
| ![Device screen in automatic mode](images/Picture3.png) | ![Device screen in manual mode](images/Picture4.png) |

## Key Features

- Measures temperature and humidity using an SHT31 sensor.
- Measures CO and NO2 gas concentrations via the ESP32’s ADC inputs.
- Displays data directly on a TFT touchscreen.
- Manages time using a DS3231 RTC, with support for NTP synchronization when connected to a network.
- Controls three relays and a buzzer through two operating modes:
- `Auto`: Automatically toggles relays based on predefined thresholds for temperature, humidity, CO, and NO2 levels. - `Manual`: Users can toggle the relay directly via the device screen or the application.
- Allows for the configuration of alert thresholds directly on the device.
- WiFi connectivity: transmits telemetry to the backend and receives control commands from the server.
- Backend supports REST API, MQTT, and real-time Socket.IO; utilizes JWT for authentication and SQLite for data storage.
- Flutter application: handles user login, device list management, metric monitoring, and remote control.
- Includes PCB design (created in KiCad) and mechanical modeling (developed in SolidWorks/STEP).

## System Architecture

```text
ESP32 + Sensors + Relay + Buzzer + TFT Display
| 
| HTTP / WiFi
v
Backend (Fastify + SQLite + MQTT + Socket.IO)
| 
| REST API / Real-time
v
Flutter Application (Monitoring & Control)
```

The ESP32 firmware is organized into modular components for sensors, WiFi, RTC, relays, the user interface, and a central coordinator. The `AppController` manages multiple FreeRTOS tasks—separating UI updates, sensor readings, relay control, and backend synchronization—ensuring stable device responsiveness during simultaneous display operations and data transmission.

The backend acts as an intermediary, storing device data, managing desired control states, receiving telemetry from the ESP32, and broadcasting real-time updates to the application. The Flutter frontend provides a user interface for login, device listing, detailed device views, data visualization (charts/metrics), and user management.

## Directory Structure

```text
.
``` ├── Code/
│   ├── backend/backend/          # Backend (Fastify, SQLite, MQTT, Socket.IO)
│   ├── firmware/IoT_ESP32_Local/ # ESP32 Firmware (Arduino/C++)
│   └── frontend/                 # Flutter Application
├── PCB/                          # KiCad PCB design files, BOM, and Gerber files
├── Solidwork/                    # Mechanical models and STEP files
├── images/                       # Images of the device and the actual user interface
├── LICENSE
└── README.md
```

## Technologies Used

- Hardware: ESP32, SHT31, CO/NO2 gas sensors, RTC DS3231, touchscreen TFT display, relay, buzzer.
- Firmware: Arduino/C++, FreeRTOS tasks, HTTPClient, WiFi, touchscreen interface.
- Backend: Node.js, Fastify, SQLite (`better-sqlite3`), JWT, MQTT.js, Socket.IO.
- Frontend: Flutter, Material 3, REST API.
- Hardware Design: KiCad, SolidWorks.

## Running the Backend

```bash
cd Code/backend/backend
npm install
npm run seed
npm run dev
```

The backend runs by default at:

```text
http://localhost:3000
```
Default credentials after seeding:

```text
Username: admin
Password: Admin@123
```
## ESP32 Firmware
The firmware is located at:

```text
Code/firmware/IoT_ESP32_Local
```
Open the `IoT_ESP32_Local.ino` file using the Arduino IDE or an ESP32-compatible development environment. Install the necessary libraries for the TFT display, touchscreen, WiFi, and sensors, then upload the program to the ESP32. Upon startup, the system will periodically read sensor data, update the display, manage relay/buzzer controls, and synchronize data with the backend (provided that WiFi and the Backend URL have been configured). ## Flutter Application
The application is located at:

```text
Code/frontend
```
To run the application:
```bash
cd Code/frontend
flutter pub get
flutter run
```
The application interacts with the backend API to handle user login, retrieve the list of devices, view real-time data, and send control commands.

## Notes
- Backend configuration details can be found in `Code/backend/backend/.env.example`.
- PCB design files, the Bill of Materials (BOM), and Gerber files are located in the `PCB` directory.
- Mechanical models of the device are located in the `Solidwork` directory.
- The device can operate locally via its touchscreen interface even without a backend connection; however, a WiFi connection and a valid Backend URL are required for remote data synchronization.
