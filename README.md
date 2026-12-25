# Grandhi Havish

Dual-degree student (**B.E. Electronics & Instrumentation Engineering + M.Sc. Mathematics**) at **BITS Pilani, Hyderabad Campus**.  
I design and test systems across **embedded firmware, bare-metal ARM Cortex-M, BLE protocol & hardware security, side-channel analysis, and post-quantum cryptography**.

### Current Projects
- **Integrated BLE Health Screening Solution (with Silicon Labs India Pvt. Ltd.)** — Developing and testing low-power, battery-operated BLE sensing devices for frontline health workers (smart MUAC band, BLE weighing-scale interface, non-invasive haemoglobin sensor peripheral, and maternal wearable). Focus areas include ultra-low-power BLE firmware, sensor interfacing, analog front-end/signal conditioning with high-precision ADC, temperature/humidity calibration, power management, and schematic/PCB design.
- **Lattice-Based Cryptography** — Ongoing research and implementation of post-quantum lattice-based cryptographic schemes and their performance trade-offs.
- **Gated Wireless Power Transfer Controller (ESP8266/ESP32)** — Embedded C/C++ firmware translated from MATLAB control logic to authenticate targets and enforce operating parameters before enabling power delivery. Pairs SPI-based MFRC522 RFID verification with I²C-interfaced MPR121 capacitive proximity/plate sensing so power transfer is selectively engaged only for authorized, properly positioned receivers.

### Technical Stack
- **Languages:** C, Embedded C, C++, Python 3.13, ARM Assembly (basics), MATLAB, LaTeX
- **Microcontrollers & Hardware:** Nordic nRF52840 DK (PCA10056), ESP32-S3 WROOM-1, ESP32-C3 Mini, ESP32 UWB (DW1000), ESP8266 (ESP-12E / NodeMCU), Raspberry Pi 5, ChipWhisperer
- **Sensors & Interfaces:** MFRC522 RFID (MIFARE 1KB), MPR121 Capacitive Touch Sensor, SPI, I²C, UART/RTT, High-Precision ADC
- **Embedded Toolchains & RTOS:** Bare-metal ARM Cortex-M3, Zephyr/NCS v3.4.0, `arm-none-eabi-gcc`, `gdb-multiarch`, QEMU (`lm3s6965evb`), CMSIS, Custom Linker Scripts, SEGGER J-Link, SWO/ITM, NimBLE-Arduino, Arduino IDE, MATLAB Coder
- **Security & Cryptography:** BLE Protocol Fuzzing (Coverage-Guided / HIL), Wireshark/`tshark`, Side-Channel Analysis, Penetration Testing, Post-Quantum & Lightweight Cryptography (NTRU, Lattice-Based, Ascon)
- **3D Geometry & Data:** Open3D, `laspy`, CloudCompare, NumPy, PyTorch, scikit-learn, pandas

### Featured Work
- **`BLEBreaker`** — Coverage-guided, hardware-in-the-loop (HIL) BLE fuzzer that derives code-coverage feedback from closed-source commercial SoCs via read-only SWO/ITM program-counter sampling. Features a repeat-confirm `CoverageMap` denoising algorithm, protocol-aware mutation, and Zephyr/nRF52840 validation (1,608/3,311 basic blocks reached; CWE-120/787 and CWE-284 defects triggered in 22.5 min).
- **`ble-automotive-ids`** — Passive, real-time BLE Intrusion Detection System for automotive keyless-entry security. Pairs an ESP32-C3 ECU and ESP32-S3 Central with an instrumented ESP32 UWB attacker, nRF52840 sniffer, TShark pipeline, and modular Python detectors (unknown device, RSSI anomaly, advertisement flood, replay attack).
- **`ntru-python`** — Python implementation of the NTRU post-quantum cryptosystem, alongside theoretical study of lightweight primitives such as Ascon.
- **`adaptive-pointcloud-surface-fitting`** — Two-phase Open3D pipeline for LiDAR/3D-scanned data: radius/statistical outlier removal, non-manifold mesh repair, connected-triangle clustering, Taubin smoothing, and Hybrid PCA surface normal estimation with analytical ground-truth error analysis.
- **`cortex-m3-bare-metal`** — Bare-metal ARM Cortex-M3 firmware lab on Raspberry Pi 5 using QEMU (`lm3s6965evb`), custom linker scripts (`lm3s6965.ld`), vector table/startup code, CMSIS structs, and GDB register-level debugging.
