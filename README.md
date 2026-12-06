# Traffic Light System ESP32

A beginner embedded systems project built using an ESP32 development board and three LEDs. The LEDs simulate a basic traffic signal by turning on in sequence.

![ESP32 traffic light circuit on a breadboard](circuit-top-view.jpg)

## Project Overview

This project demonstrates basic ESP32 GPIO output control, LED interfacing, timing with `delay()`, and uploading an Arduino sketch to a physical ESP32 board.

## Components Used

- ESP32-WROOM-32 Development Board
- 1 Red LED
- 1 Yellow LED
- 1 Green LED
- 3 × 1 kΩ Resistors
- Breadboard
- Jumper Wires
- USB Cable (for programming and power)

## Pin Connections

| Traffic Light | ESP32 GPIO |
|---|---|
| Red LED | GPIO 23 |
| Yellow LED | GPIO 22 |
| Green LED | GPIO 21 |

For each LED:
- Connect the GPIO pin through a series resistor to the LED's **long leg (anode, +)**.
- Connect the **short leg (cathode, −)** to GND.

![Side view of the breadboard wiring with red, yellow and green LEDs and series resistors](circuit-side-view.jpg)

## Working Sequence

The traffic light follows this continuous sequence:

1. 🔴 Red LED ON – 5 seconds
2. 🟡 Yellow LED ON – 2 seconds
3. 🟢 Green LED ON – 5 seconds
4. The sequence repeats continuously.

## Demo

<video src="demo.mp4" controls muted width="480"></video>

If the video does not play in your browser, [watch the demo here](demo.mp4).

## Software Requirements

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP32 Board Support Package
- USB drivers (if required by your ESP32 board)

## Setup & Installation

Follow these steps to run the project on your ESP32 board.

### 1. Download the Repository

Clone the repository using Git:

```bash
git clone https://github.com/ahmedali6255/traffic_light_system_esp32.git
```

Alternatively:
- Open this GitHub repository.
- Click the **Code** button.
- Select **Download ZIP**.
- Extract the downloaded ZIP file.

### 2. Open in Arduino IDE

- Launch Arduino IDE.
- Open the `traffic_led_esp32.ino` file.
- Make sure the sketch opens correctly.

### 3. Configure ESP32 Board Support

If you haven't installed ESP32 board support:

- Open Arduino IDE.
- Go to **File → Preferences**.
- Add the official ESP32 board package URL under Additional Boards Manager URLs:

```text
https://espressif.github.io/arduino-esp32/package_esp32_index.json
```

- Go to **Tools → Board → Boards Manager**.
- Search for `esp32`.
- Install **esp32 by Espressif Systems**.

### 4. Select Board

Navigate to:

**Tools → Board → esp32 → ESP32 Dev Module**

Select `ESP32 Dev Module` as your board.

### 5. Select Port

- Connect your ESP32 to your computer using a USB cable.
- Go to **Tools → Port**.
- Select the COM port associated with your ESP32.

### 6. Upload the Code

- Click the **Upload** button in Arduino IDE.
- Wait for the compilation and upload process to complete.
- If required, press and hold the BOOT button on your ESP32 during the connecting stage.

### 7. Run the Project

Once uploading is complete:

- The ESP32 will execute the program.
- The three LEDs will start following the traffic light sequence.
- The sequence will repeat automatically.

## What I Learned

- Selecting and configuring an ESP32 board in Arduino IDE.
- Uploading a sketch to a physical ESP32 over USB.
- Using GPIO pins as digital outputs.
- Controlling LEDs with `pinMode()` and `digitalWrite()`.
- Using `HIGH` and `LOW` to switch outputs on and off.
- Creating timed sequences with `delay()`.
- Identifying LED anode and cathode.
- Using series resistors to limit LED current.
- Basic hardware troubleshooting and checking wiring.

## Project Status

**Completed** 

The traffic-light LED sequence runs successfully on the physical ESP32 board.

## Author

**Ahmed Ali**

Electrical Engineering | NUST
