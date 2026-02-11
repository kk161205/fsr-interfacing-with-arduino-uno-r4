# FSR (Force Sensing Resistor) with Arduino Uno R4

A minimal example that reads an FSR on analog pin A0 and prints the raw ADC values to the serial monitor.

Files
- `src/main.cpp` — example sketch that reads the FSR and prints values every 300 ms.
- `platformio.ini` — PlatformIO project configuration (board, framework, serial monitor speed).

Hardware required
- Arduino Uno R4 (or Uno R4 WiFi)
- Force Sensing Resistor (FSR)
- 10 kΩ resistor (recommended as pull-down)
- Breadboard and jumper wires
- 

Wiring (recommended voltage-divider / pull-down configuration)

  5V --- FSR --- A0
                 |
                10kΩ
                 |
                GND

Explanation:
- Connect one end of the FSR to 5V and the other end to the analog pin `A0`.
- Place a 10 kΩ resistor between `A0` and GND as a pull-down. This creates a simple voltage divider so `analogRead(A0)` will change with force on the FSR.

Code notes (`src/main.cpp`)
- The example sets `fsrPin = A0` and repeatedly calls `analogRead(fsrPin)`.
- The sketch prints raw ADC values to the serial port at 9600 baud (see `Serial.begin(9600)`).
- The Arduino Uno R4's ADC defaults to 10-bit resolution (0–1023) for compatibility with classic Uno examples. [1, 6] However, it supports up to 14-bit resolution (0–16383) for much higher precision. [2, 5] To get the best results, you can add `analogReadResolution(14);` to your `setup()` function.
- Adjust `delay(300)` in the `loop()` to change sampling frequency.

PlatformIO usage
This project is configured for both the Uno R4 WiFi and the non-WiFi (Minima) boards.

Choose the correct environment for your board:
- For **Uno R4 WiFi**: `pio run -e uno_r4_wifi`
- For **Uno R4 Minima**: `pio run -e uno_r4`

To upload the code, add the `-t upload` flag:
- `pio run -e uno_r4_wifi -t upload`

- Monitor (auto-detect port): pio device monitor -b 9600

Quick calibration
1. With no force applied, record the unloaded raw value (min).
2. Press firmly (or apply a known weight), record the maximum raw value (max).
3. Optionally smooth values by averaging multiple samples.

Troubleshooting
- Nothing in Serial Monitor: confirm `Serial.begin()` baud matches the monitor speed (9600), and select the correct COM port.
- Noisy values: add averaging (collect N samples and take the mean) and/or a small capacitor across the FSR if needed.
- Values stuck at min/max: check wiring and ensure the pull-down resistor is present and correctly connected.
- Upload fails: ensure you are using the correct PlatformIO environment (`-e uno_r4_wifi` or `-e uno_r4`) for your specific board.

Extras and next steps
- Add a mapping function to convert raw ADC values to force (N) if you have a calibration curve for your specific FSR.
- Add a simple moving average to reduce noise.

License
This repository contains example code and documentation; adapt freely for personal projects.
