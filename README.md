Intended Use: An active/passive capacitive stylus for tablets, phones, and e-ink pads that draws, captures telemetry (pressure, orientation, motion), encrypts and stores note metadata locally with biometric gating, and syncs via encrypted BLE/USB.
​Design & Materials:
​Dimensions: 145 mm length, 10.5 mm diameter, and 20–24 g mass.
​Construction: 6061-T6 aluminum housing with a replaceable TPU 80A grip sleeve, CuZn alloy tip electrode, and internal PA12 nylon or ABS chassis.
​Electronics:
​Core: ESP32-S3 MCU, Microchip ATECC608B secure element, and Bosch BMI270 IMU.
​Authentication/Haptics: Capacitive fingerprint button, optional ECG pads for liveness, and an optional LRA for haptic feedback.
​Security & Firmware:
​Storage: Chunked binary logs with CBOR headers and AEAD (AES-GCM 256) encryption.
​Anti-Tamper: Case-open events invalidate session keys, requiring re-authentication.# -Stylus-Encrypted-Notelogger-with-Biometric-Authentication