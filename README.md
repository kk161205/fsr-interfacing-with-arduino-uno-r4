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
- ADC resolution depends on the core/board. On classic AVR Uno boards the range is 0–1023; for Uno R4 consult the board documentation (but the reading logic and calibration approach below are the same).
- Adjust `delay(300)` in the `loop()` to change sampling frequency.

PlatformIO usage
- Build: pio run -e uno_r4_wifi
- Upload: pio run -e uno_r4_wifi -t upload
- Monitor (auto-detect port): pio device monitor -b 9600

Note: the project contains an environment named `uno_r4_wifi`. If you have a non‑WiFi Uno R4, rename or add an environment for `uno_r4` (board name: `uno_r4`).

Quick calibration
1. With no force applied, record the unloaded raw value (min).
2. Press firmly (or apply a known weight), record the maximum raw value (max).
3. Map readings to 0–100% using linear scaling in code, e.g.:

  int mapped = map(reading, min, max, 0, 100);

4. Optionally smooth values by averaging multiple samples.

Troubleshooting
- Nothing in Serial Monitor: confirm `Serial.begin()` baud matches the monitor speed (9600), and select the correct COM port.
- Noisy values: add averaging (collect N samples and take the mean) and/or a small capacitor across the FSR if needed.
- Values stuck at min/max: check wiring and ensure the pull-down resistor is present and correctly connected.
- Wrong board selected: if upload fails, confirm `board` in `platformio.ini` matches your Uno R4 variant (`uno_r4` vs `uno_r4_wifi`).

Extras and next steps
- Add a mapping function to convert raw ADC values to force (N) if you have a calibration curve for your specific FSR.
- Add a simple moving average to reduce noise.

License
This repository contains example code and documentation; adapt freely for personal projects.
