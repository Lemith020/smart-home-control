<div align="center">
 
# 🏠 NestPulse
 
### *Your home, always listening, always protecting.*
 
Voice-enabled smart home automation and safety system built with **ESP32**, **Firebase** and a **Kotlin Jetpack Compose** Android app.
 
<br>
 
![ESP32](https://img.shields.io/badge/ESP32-Embedded-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime_DB-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack_Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-App-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C++-00979D?style=for-the-badge&logo=arduino&logoColor=white)
 
<br>
 
[![Features](https://img.shields.io/badge/FEATURES-0D1117?style=for-the-badge&labelColor=1F6FEB&label=%E2%9C%A8)](#-features)
[![Voice](https://img.shields.io/badge/VOICE_CONTROL-0D1117?style=for-the-badge&labelColor=8957E5&label=%F0%9F%8E%99)](#-talk-to-your-home)
[![How it works](https://img.shields.io/badge/HOW_IT_WORKS-0D1117?style=for-the-badge&labelColor=D29922&label=%F0%9F%A7%A0)](#-how-it-works)
[![Hardware](https://img.shields.io/badge/HARDWARE-0D1117?style=for-the-badge&labelColor=DA3633&label=%F0%9F%94%A7)](#-hardware)
[![Get started](https://img.shields.io/badge/GET_STARTED-0D1117?style=for-the-badge&labelColor=238636&label=%F0%9F%9A%80)](#-getting-started)
[![Team](https://img.shields.io/badge/TEAM-0D1117?style=for-the-badge&labelColor=BF4B8A&label=%F0%9F%91%A5)](#-team)
 
<br>
 
`SENG 22253 · Embedded Systems Development · University of Kelaniya`
 
</div>
 
---
 
## 💡 What is NestPulse?
 
Most homes still depend on people to do small but important jobs: switching off lights, pulling the laundry in when it rains, opening the gate, noticing smoke. **NestPulse gives the house a pulse.** Sensors watch, ESP32 brains decide in milliseconds, and your phone (or your voice) stays in control.
 
> Lights that know when you are in the room. A clothes line that runs from the rain. A door that only opens for you. A sprinkler that fights a fire before you even know about it.
 
<div align="center">
 
| 10 | 2 | 2 | 1 |
|:---:|:---:|:---:|:---:|
| **smart features** | **ESP32 nodes** | **languages for voice** | **app to rule them all** |
 
</div>
 
---
 
## ✨ Features
 
<details open>
<summary><b>🏡 Comfort and automation</b> (click to expand or collapse)</summary>
 
<br>
 
| | Feature | What it does |
|---|---------|--------------|
| 💡 | **Auto Room Lighting** | Detects a person entering a room and turns the light on. Turns it off when the room is empty. |
| 🌡 | **Adaptive Fan** | Fan speed follows the room temperature (Off / Low / Medium / High), only when someone is in the room. |
| 🌧 | **Rain-Smart Clothes Line** | Rain detected? The line retracts under cover by itself and comes back out when it is dry. |
| 🌙 | **Dusk-to-Dawn Lighting** | Outdoor lights come on automatically when it gets dark. |
 
</details>
 
<details open>
<summary><b>🛡 Safety and security</b></summary>
 
<br>
 
| | Feature | What it does |
|---|---------|--------------|
| 🔥 | **Fire Guardian** | Flame and smoke confirmation triggers a loud alarm and an automatic water spray, with a push alert to your phone. |
| 🔐 | **Dual-Auth Main Door** | Opens only with a registered **fingerprint** or the correct **PIN**. Three wrong tries lock it out. |
| 🚗 | **Smart Gate** | Opens for a registered family vehicle, closes after it passes, and logs who came home. Unknown tags are rejected. |
 
</details>
 
<details open>
<summary><b>📱 Control and awareness</b></summary>
 
<br>
 
| | Feature | What it does |
|---|---------|--------------|
| 🎙 | **Voice Control** | Speak in English or Sinhala to control lights, fan and the clothes line. |
| 📱 | **Mobile Dashboard** | Live status, manual switches, Auto/Manual mode per device, event history. |
| 🔔 | **Instant Notifications** | Fire, rain, door, gate and security alerts straight to your phone. |
 
</details>
 
---
 
## 🎙 Talk to your home
 
| You say | NestPulse does |
|---------|----------------|
| "Turn on the light" | Room light ON |
| "Fan off" | Fan OFF |
| "Bring the clothes line in" | Clothes line retracts |
| "ලයිට් එක දාන්න" | Room light ON |
| "ෆෑන් එක නවත්තන්න" | Fan OFF |
 
> 🔒 **Safety by design:** voice commands never unlock the door or open the gate. Nobody can walk into your house just by shouting at your phone.
 
---
 
## 🧠 How it works
 
```mermaid
flowchart LR
    S1[Entrance sensors<br/>Fingerprint, Keypad, RFID,<br/>Ultrasonic, LDR] --> N1[ESP32 Node 1<br/>Entrance]
    S2[Interior sensors<br/>PIR, DHT22, Flame,<br/>MQ-2, Rain] --> N2[ESP32 Node 2<br/>Interior]
    N1 <-->|Wi-Fi| F[(Firebase<br/>Realtime Database)]
    N2 <-->|Wi-Fi| F
    F <-->|Internet| A[Android App<br/>Jetpack Compose]
    A --> V[Voice commands]
    A --> P[Push notifications]
    N1 --> O1[Door lock, Gate,<br/>Outdoor light]
    N2 --> O2[Lights, Fan, Pump,<br/>Clothes line, Alarm]
```
 
**Offline-safe:** fire response, door control and auto lighting run locally on the ESP32 boards. If the Wi-Fi drops, your home stays protected. The cloud is only used for remote control, status and notifications.
 
<details>
<summary><b>⚙️ The two nodes explained</b></summary>
 
<br>
 
| Node | Responsibility | Main parts |
|------|----------------|-----------|
| **Node 1: Entrance** | Main door, gate, outdoor light | Fingerprint, keypad, RFID, ultrasonic, LDR, OLED |
| **Node 2: Interior** | Room lights, fan, fire safety, clothes line | PIR, DHT22, flame, MQ-2, rain sensor |
 
</details>
 
---
 
## 🔧 Hardware
 
<details>
<summary><b>🧩 Click to see the full parts list</b></summary>
 
<br>
 
| Area | Components |
|------|------------|
| **Brains** | 2 × ESP32 DevKit V1 |
| **Sensing** | PIR HC-SR501, DHT22, YL-83 rain sensor, IR flame sensor, MQ-2 smoke/gas sensor, LDR, HC-SR04 ultrasonic |
| **Access** | AS608 fingerprint module, 4x4 keypad (via PCF8574), RFID RC522 + tags |
| **Action** | 5V relay modules, 12V solenoid lock, MG996R servo (gate), mini water pump, DC gear motor + L298N (clothes line), 12V DC fan + MOSFET (PWM), buzzer + LEDs |
| **Feedback** | SSD1306 OLED display |
| **Power** | 12V 5A adapter + LM2596 buck converter |
 
</details>
 
## 🧰 Tech Stack
 
| Layer | Technology |
|-------|-----------|
| Firmware | C/C++ (Arduino framework / PlatformIO) |
| Mobile app | Kotlin, Jetpack Compose, Android Speech Recognition |
| Cloud | Firebase Realtime Database, Authentication, Cloud Messaging |
| Design and simulation | Wokwi / Tinkercad, Fritzing, draw.io |
 
---
 
## 📁 Project Structure
 
```
nestpulse/
├── app/                Android app (Kotlin, Jetpack Compose)
├── firmware/
│   ├── node1-entrance/ Door, gate, outdoor light
│   └── node2-interior/ Rooms, fan, fire safety, clothes line
├── docs/               Proposal and circuit diagrams
└── README.md
```
 
---
 
## 🚀 Getting Started
 
<details open>
<summary><b>1️⃣ Clone the repository</b></summary>
 
<br>
 
```
git clone https://github.com/Lemith020/nestpulse.git
cd nestpulse
```
 
</details>
 
<details>
<summary><b>2️⃣ Set up Firebase</b></summary>
 
<br>
 
- Create a Firebase project and enable **Realtime Database**, **Authentication** and **Cloud Messaging**
- Download `google-services.json` and place it in `app/`
- Copy the database URL and API key into the firmware config file
 
</details>
 
<details>
<summary><b>3️⃣ Flash the ESP32 boards</b></summary>
 
<br>
 
- Open `firmware/node1-entrance` and `firmware/node2-interior` in Arduino IDE or PlatformIO
- Install the required libraries: Adafruit Fingerprint, MFRC522, DHT sensor library, ESP32Servo, Keypad_I2C, Firebase ESP Client
- Set your Wi-Fi name and password, then upload to each board
 
</details>
 
<details>
<summary><b>4️⃣ Run the Android app</b></summary>
 
<br>
 
- Open `app/` in Android Studio
- Sync Gradle, connect a phone and press **Run**
- Sign in, register your fingerprint and vehicle tags, and you are live
 
</details>
 
---
 
## 🔔 Notifications
 
| Event | Message |
|-------|---------|
| 🔥 Fire detected | Fire detected in the kitchen. Sprinkler activated. |
| 🌧 Rain detected | Rain detected. Clothes line retracted. |
| 🔓 Door opened | Main door opened using fingerprint. |
| ⚠️ 3 failed attempts | Multiple failed attempts. Door locked for 60 seconds. |
| 🚗 Gate opened | Gate opened for a registered vehicle. |
| 🚫 Unknown tag | Unregistered vehicle tag rejected at the gate. |
 
---
 
## 🛡 Safety Notes
 
- The prototype runs on low voltage (5V and 12V) only. Mains wiring in a real home must be done by a qualified electrician.
- The door lock is designed to be openable from inside during a power failure.
- Voice control is limited to non-critical devices on purpose.
 
---
 
## 🗺 Roadmap
 
- [x] Project proposal and system design
- [ ] ESP32 firmware for both nodes
- [ ] Android app with manual control and live dashboard
- [ ] Voice control (English and Sinhala)
- [ ] Push notifications and event log
- [ ] Multi-room and multi-storey support
- [ ] ESP32-CAM for visitor photos and number-plate recognition
- [ ] Energy monitoring with a current sensor
- [ ] AI assistant for natural-language commands
 
---
 
## 👥 Team
 
| Index No. | Name |
|-----------|------|
| SE/2023/003 | Pasindu Chinthaka |
| SE/2023/011 | Pasindu Sandeepa |
| SE/2023/013 | Sasun Manthuka |
| SE/2023/016 | Thamosha Dilhara |
| SE/2023/020 | Lemith Nanditha |
 
Bachelor of Science Honours in Software Engineering · Faculty of Science · University of Kelaniya
 
---
 
<div align="center">
 
[![Star](https://img.shields.io/badge/STAR_THIS_REPO-FFCA28?style=for-the-badge&logo=github&logoColor=black)](https://github.com/Lemith020/nestpulse)
[![Back to top](https://img.shields.io/badge/BACK_TO_TOP-30363D?style=for-the-badge)](#-nestpulse)
 
**Built with ☕, solder fumes and a lot of jumper wires.**
 
</div>
 
