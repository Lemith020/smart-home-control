🏠 Smart   Home
Your home, always listening, always protecting.

Voice-enabled smart home automation and safety system built with ESP32, Firebase and a Kotlin Jetpack Compose Android app.

SENG 22253 · Embedded Systems Development · University of Kelaniya

Most homes still depend on people to do small but important jobs: switching off lights, pulling the laundry in when it rains, opening the gate, noticing smoke. NestPulse gives the house a pulse. Sensors watch, ESP32 brains decide in milliseconds, and your phone (or your voice) stays in control.

Lights that know when you are in the room. A clothes line that runs from the rain. A door that only opens for you. A sprinkler that fights a fire before you even know about it.

	Feature	What it does
💡	Auto Room Lighting	Detects a person entering a room and turns the light on. Turns it off when the room is empty.

🌧	Rain-Smart Clothes Line	Rain detected? The line retracts under cover by itself and comes back out when it is dry.

🌡	Adaptive Fan	Fan speed follows the room temperature (Off / Low / Medium / High), only when someone is in the room.

🔥	Fire Guardian	Flame + smoke confirmation triggers a loud alarm and an automatic water spray, with a push alert to your phone.

🔐	Dual-Auth Main Door	Opens only with a registered fingerprint or the correct PIN. Three wrong tries lock it out.

🚗	Smart Gate	Opens for a registered family vehicle, closes after it passes, and logs who came home. Unknown tags are rejected.
🌙	Dusk-to-Dawn Lighting	Outdoor lights come on automatically when it gets dark.

🎙	Voice Control	Speak in English or Sinhala to control lights, fan and the clothes line.

📱	Mobile Dashboard	Live status, manual switches, Auto/Manual mode per device, event history.

🔔	Instant Notifications	Fire, rain, door, gate and security alerts straight to your phone.

🎙 Talk to your home
You say	NestPulse does
"Turn on the light"	Room light ON
"Fan off"	Fan OFF
"Bring the clothes line in"	Clothes line retracts
"ලයිට් එක දාන්න"	Room light ON
"ෆෑන් එක නවත්තන්න"	Fan OFF

🔒 Safety by design: voice commands never unlock the door or open the gate. Nobody can walk into your house just by shouting at your phone.


🔧 Hardware
Area	Components
Brains ->	2 × ESP32 DevKit V1

Sensing ->	PIR HC-SR501, DHT22, YL-83 rain sensor, IR flame sensor, MQ-2 smoke/gas sensor, LDR, HC-SR04 ultrasonic

Access ->	AS608 fingerprint module, 4x4 keypad (via PCF8574), RFID RC522 + tags

🚀 Getting Started

2. Set up Firebase

Create a Firebase project and enable Realtime Database, Authentication and Cloud Messaging
Download google-services.json and place it in app/
Copy the database URL and API key into the firmware config file

3. Flash the ESP32 boards

Open firmware/node1-entrance and firmware/node2-interior in Arduino IDE or PlatformIO
Install the required libraries: Adafruit Fingerprint, MFRC522, DHT sensor library, ESP32Servo, Keypad_I2C, Firebase ESP Client
Set your Wi-Fi name and password, then upload to each board

4. Run the Android app

Open app/ in Android Studio
Sync Gradle, connect a phone and press Run
Sign in, register your fingerprint and vehicle tags, and you are live

Action	->5V relay modules, 12V solenoid lock, MG996R servo (gate), mini water pump, DC gear motor + L298N (clothes line), 12V DC fan + MOSFET (PWM), buzzer + LEDs

Feedback -> SSD1306 OLED display

Power -> 12V 5A adapter + LM2596 buck converter

🔔 Notifications
Event	Message
🔥 Fire detected	Fire detected in the kitchen. Sprinkler activated.

🌧 Rain detected	Rain detected. Clothes line retracted.

🔓 Door opened	Main door opened using fingerprint.

⚠️ 3 failed attempts	Multiple failed attempts. Door locked for 60 seconds.

🚗 Gate opened	Gate opened for a registered vehicle.

🚫 Unknown tag	Unregistered vehicle tag rejected at the gate.

🛡 Safety Notes

The prototype runs on low voltage (5V and 12V) only. Mains wiring in a real home must be done by a qualified electrician.
The door lock is designed to be openable from inside during a power failure.
Voice control is limited to non-critical devices on purpose.
