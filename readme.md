# Smart Classroom Automation & Safety System (Arduino)

An integrated Arduino-based **Smart Classroom** prototype designed to improve hygiene, energy convenience, and student safety. It combines three independent subsystems—a touchless classroom dustbin, an autonomous fire-suppression system, and Bluetooth-controlled classroom lighting—using non-blocking `millis()` timing.

## Features

1. **Hygienic Touchless Classroom Dustbin**
   - Uses an ultrasonic sensor (HC-SR04) to detect hand proximity within **20 cm**.
   - Automatically opens the lid via a servo motor (90°) and resets the timer while a hand remains detected.
   - Auto-closes (0°) after **3 seconds** of inactivity to keep the classroom clean and germ-free.

2. **Automated Classroom Fire-Suppression System**
   - Continuously monitors the classroom for fire using an IR flame sensor.
   - Automatically activates a water pump (via a low-trigger relay) the moment a flame is detected.
   - Sweeps the ceiling/nozzle servo motor continuously between **45° and 135°** to cover a wider extinguishing area.

3. **Smart Bluetooth Lighting Control**
   - Lets teachers or students control classroom LED lights wirelessly via a Bluetooth module (HC-05 / HC-06) using `SoftwareSerial` at 9600 baud.
   - Sends `'1'` to turn the classroom LED **ON** and `'0'` to turn it **OFF**.

## Hardware Components

- Arduino Uno / Nano
- 2x Servo Motors (Dustbin Lid & Fire Nozzle)
- HC-SR04 Ultrasonic Distance Sensor
- IR Flame Sensor Module
- 5V/12V Water Pump + Relay Module (Low-Level Trigger)
- Bluetooth Module (HC-05 or HC-06)
- LED & Resistor
- Jumper Wires & External Power Supply (recommended for servos and pump)

## Pin Mapping

| Component | Arduino Pin | Notes |
| :--- | :--- | :--- |
| Bluetooth RX (to Module TX) | `2` | `SoftwareSerial` RX (9600 baud) |
| Bluetooth TX (to Module RX) | `3` | `SoftwareSerial` TX (9600 baud) |
| Ultrasonic `TRIG` | `4` | Output |
| Ultrasonic `ECHO` | `5` | Input |
| Dustbin Servo | `6` | 0° (Closed) / 90° (Open) |
| Fire Nozzle Servo | `7` | Sweeps 45°–135° (Default 90°) |
| Water Pump Relay | `8` | Low-Trigger (`LOW` = ON, `HIGH` = OFF) |
| Flame Sensor | `9` | Digital Input (`LOW` = Fire Detected) |
| Classroom LED | `10` | Output (`'1'` = ON, `'0'` = OFF) |

## Setup & Usage

1. Wire all components according to the pin mapping table above.
2. Open `smart_classroom_system.ino` in the **Arduino IDE**.
3. Select your board (e.g., **Arduino Uno**) and the correct COM port.
4. Upload the sketch to the board.
5. Pair your smartphone with the Bluetooth module and use a Bluetooth serial terminal app to send `'1'` (LED ON) or `'0'` (LED OFF).