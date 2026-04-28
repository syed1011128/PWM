# 💡 Arduino PWM LED Brightness Control

A beginner-friendly Arduino project that uses **Pulse Width Modulation (PWM)** to simulate analog output and control the brightness of an LED — without needing a DAC (Digital-to-Analog Converter).

---

## 📸 Circuit Preview

![Circuit Diagram](circuit.png)

---

## 📖 Table of Contents

- [Overview](#overview)
- [How PWM Works](#how-pwm-works)
- [Components Required](#components-required)
- [Circuit Diagram & Connections](#circuit-diagram--connections)
- [Arduino Code](#arduino-code)
- [How to Run](#how-to-run)
- [Expected Output](#expected-output)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Overview

This project demonstrates how an **Arduino UNO** can simulate an analog signal using **PWM (Pulse Width Modulation)** to vary the brightness of a green LED. Instead of simply turning the LED on or off, PWM rapidly switches the pin HIGH and LOW at varying duty cycles — making the LED appear to glow at different intensities.

This is one of the most fundamental techniques in embedded systems for:
- LED dimming
- Motor speed control
- Audio signal generation
- Power regulation

---

## How PWM Works

PWM works by switching a digital output pin ON and OFF very rapidly. The **duty cycle** determines how long the signal stays HIGH in each cycle:

```
Duty Cycle = (ON time / Total period) × 100%
```

| Duty Cycle | analogWrite() Value | LED Behavior     |
|------------|---------------------|------------------|
| 0%         | 0                   | LED OFF          |
| 25%        | 64                  | Dim              |
| 50%        | 128                 | Medium brightness|
| 75%        | 191                 | Bright           |
| 100%       | 255                 | Full brightness  |

The Arduino UNO operates PWM at approximately **490 Hz** on most pins (980 Hz on pin 5 and 6), which is fast enough that the human eye perceives a steady glow rather than flickering.

---

## Components Required

| Component         | Quantity | Notes                          |
|-------------------|----------|--------------------------------|
| Arduino UNO       | 1        | Any compatible board works     |
| Breadboard        | 1        | Half-size or full-size         |
| Green LED         | 1        | Any standard 5mm LED           |
| Resistor          | 1        | 220Ω (red-red-brown) recommended |
| Jumper Wires      | 2        | Male-to-male                   |
| USB Cable         | 1        | Type-B for Arduino UNO         |

> **Why a resistor?** LEDs have very low internal resistance. Without a current-limiting resistor, excess current will burn out the LED instantly. A **220Ω resistor** limits the current to a safe ~14mA at 5V.

---

## Circuit Diagram & Connections

### Wiring Table

| Arduino Pin | Breadboard / Component       | Wire Color |
|-------------|------------------------------|------------|
| Pin 9 (PWM) | LED Anode (+) via resistor   | Red        |
| GND         | LED Cathode (−) / negative rail | Purple  |

### Step-by-Step Wiring

1. **Place the LED** on the breadboard. The longer leg is the **anode (+)**, the shorter is the **cathode (−)**.
2. **Connect the resistor** in series with the anode leg of the LED (same column on breadboard).
3. **Red wire** — from Arduino **digital pin 9** → breadboard column connected to the resistor's other end.
4. **Purple wire** — from the LED's cathode column → breadboard **negative (−) rail**.
5. **Connect the negative rail** back to Arduino **GND**.

> ⚠️ **Important:** Pin 9 is a PWM-capable pin on the Arduino UNO (marked with `~` on the board). Always use PWM-capable pins (`3, 5, 6, 9, 10, 11`) when using `analogWrite()`.

---

## Arduino Code

### Fade Effect (Breathing LED)

```cpp
// PWM LED Brightness Control — Fade Effect
// Arduino UNO | Pin 9 (PWM)

const int ledPin = 9;  // PWM-capable pin

void setup() {
  pinMode(ledPin, OUTPUT);
}

void loop() {
  // Fade in: 0 → 255
  for (int brightness = 0; brightness <= 255; brightness++) {
    analogWrite(ledPin, brightness);
    delay(10);  // 10ms per step = ~2.5 seconds to full brightness
  }

  // Fade out: 255 → 0
  for (int brightness = 255; brightness >= 0; brightness--) {
    analogWrite(ledPin, brightness);
    delay(10);
  }
}
```

### Fixed Brightness (50% Duty Cycle)

```cpp
const int ledPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
  analogWrite(ledPin, 128);  // ~50% duty cycle
}

void loop() {
  // Nothing needed — PWM runs in hardware
}
```

### Serial-Controlled Brightness

```cpp
// Control brightness by sending a value (0-255) via Serial Monitor

const int ledPin = 9;

void setup() {
  pinMode(ledPin, OUTPUT);
  Serial.begin(9600);
  Serial.println("Enter brightness (0-255):");
}

void loop() {
  if (Serial.available() > 0) {
    int brightness = Serial.parseInt();
    brightness = constrain(brightness, 0, 255);
    analogWrite(ledPin, brightness);
    Serial.print("Brightness set to: ");
    Serial.println(brightness);
  }
}
```

---

## How to Run

1. **Wire the circuit** as described in the [Circuit Diagram](#circuit-diagram--connections) section.
2. **Open the Arduino IDE** (download from [arduino.cc](https://www.arduino.cc/en/software) if needed).
3. **Copy the code** of your choice into a new sketch.
4. **Select your board:** `Tools → Board → Arduino UNO`
5. **Select the port:** `Tools → Port → COMx` (Windows) or `/dev/ttyUSBx` (Linux/Mac)
6. **Upload** by clicking the → arrow or pressing `Ctrl+U`.
7. **Observe** the LED fading in and out on the breadboard.

---

## Expected Output

- **Fade sketch:** The LED smoothly brightens and dims in a continuous breathing cycle (~5 seconds per full cycle).
- **Fixed brightness:** LED glows steadily at half intensity.
- **Serial sketch:** LED brightness changes in real time as you type values into the Serial Monitor (`Tools → Serial Monitor`, baud rate: 9600).

---

## Troubleshooting

| Problem                        | Possible Cause                          | Solution                                          |
|--------------------------------|-----------------------------------------|---------------------------------------------------|
| LED doesn't light up           | Reversed LED polarity                   | Flip the LED — long leg to resistor/power         |
| LED always full brightness     | Using a non-PWM pin                     | Use pins 3, 5, 6, **9**, 10, or 11                |
| LED very dim or flickering     | Missing or wrong resistor value         | Use 220Ω; check resistor color bands              |
| Upload fails                   | Wrong COM port selected                 | Check `Tools → Port` and select the correct one   |
| LED burns out immediately      | No resistor in circuit                  | Always use a current-limiting resistor            |

---

## License

This project is open source and available under the [MIT License](LICENSE).

---

> Made with ❤️ using Arduino UNO. Feel free to fork, modify, and share!