✨ Features
🏡 Comfort and automation (click to expand or collapse)

	Feature	What it does
💡	Auto Room Lighting	Detects a person entering a room and turns the light on. Turns it off when the room is empty.
🌡	Adaptive Fan	Fan speed follows the room temperature (Off / Low / Medium / High), only when someone is in the room.
🌧	Rain-Smart Clothes Line	Rain detected? The line retracts under cover by itself and comes back out when it is dry.
🌙	Dusk-to-Dawn Lighting	Outdoor lights come on automatically when it gets dark.


🛡 Safety and security

	Feature	What it does
🔥	Fire Guardian	Flame and smoke confirmation triggers a loud alarm and an automatic water spray, with a push alert to your phone.
🔐	Dual-Auth Main Door	Opens only with a registered fingerprint or the correct PIN. Three wrong tries lock it out.
🚗	Smart Gate	Opens for a registered family vehicle, closes after it passes, and logs who came home. Unknown tags are rejected.

📱 Control and awareness

	Feature	What it does
🎙	Voice Control	Speak in English or Sinhala to control lights, fan and the clothes line.
📱	Mobile Dashboard	Live status, manual switches, Auto/Manual mode per device, event history.
🔔	Instant Notifications	Fire, rain, door, gate and security alerts straight to your phone.

🎙 Talk to your home

You say	NestPulse does

"Turn on the light"	Room light ON
"Fan off"	Fan OFF
"Bring the clothes line in"	Clothes line retracts


🔧 Hardware
🧩 Click to see the full parts list
🧰 Tech Stack
Layer	Technology
Firmware	C/C++ (Arduino framework / PlatformIO)
Mobile app	Kotlin, Jetpack Compose, Android Speech Recognition
Cloud	Firebase Realtime Database, Authentication, Cloud Messaging
Design and simulation	Wokwi / Tinkercad, Fritzing, draw.io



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











