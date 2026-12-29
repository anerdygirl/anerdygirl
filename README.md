# Farah Boukadi

**Embedded systems engineering student** · STM32/ESP32 firmware · FPGA/VHDL · edge AI & computer vision

I build systems that run close to the hardware — from low-level C firmware to RTL pipelines and quantized vision models on microcontrollers.

I'm currently looking for an internship where I can ship real embedded / edge-AI systems.

## Toolbox

| | |
|---|---|
| **Languages** | C, Python, VHDL, C++ (Arduino), Bash |
| **Embedded** | STM32 (HAL, UART/DMA, SPI, ADC), ESP32 / Arduino, X-CUBE-AI, MQTT |
| **Edge AI & computer vision** | TensorFlow / Keras, TensorFlow Lite (int8 PTQ), OpenCV, DepthAI, scikit-learn, NumPy |
| **FPGA** | VHDL, Xilinx ISE / Spartan-6, testbenches |
| **Tools** | Linux, STM32CubeIDE, Git / GitHub, CMake |

## Selected projects

### [STM32L475 — on-device person detection](https://github.com/anerdygirl/stm32l475-vww-person-detection)

End-to-end Visual Wake Words demo on a **B-L475E-IOT01A** board. A PC streams raw 96×96 RGB frames over USB serial; the MCU runs a full-int8 CNN in **~168 ms/frame** (4.65 M MACC, 42.6 KB linked weights), drives LD2, and publishes each decision over Wi-Fi/MQTT to a web dashboard.

- Fine-tuned the MLPerf Tiny VWW model on my own webcam frames and quantized it to full int8 (88 % accuracy on a 50-frame test set, 50/50 agreement with the TFLite reference).
- Implemented the UART RX-DMA frame protocol, hand-built MQTT 3.1.1 client, host tooling and web dashboard.

`C` · `STM32 HAL` · `X-CUBE-AI` · `TensorFlow Lite` · `MQTT` · `Python`

### [FPGA image-processing pipeline](https://github.com/anerdygirl/image_processing_spartan6)

Summer-internship project: a pure-VHDL, four-mode image processor (grayscale, Sobel edge detection, 3×3 median filter, passthrough) on a **Digilent Nexys 3 / Xilinx Spartan-6**.

- Six VHDL modules orchestrated by a Moore-machine controller, plus testbenches, Xilinx Block Memory IP and 115200-baud UART streaming to a Python host visualizer.
- Verified on hardware across all four processing modes.

`VHDL` · `Xilinx ISE` · `Spartan-6` · `Python`

### [Stereo-vision mobility aid](https://github.com/anerdygirl/stereo-navigation)

Prototype for low-vision navigation using a **Luxonis OAK-D S2** stereo camera. Builds a 3×3 spatial depth grid with DepthAI and flags cells closer than 1 m as obstacles in real time.

`Python` · `DepthAI` · `OpenCV`

## More projects

| Project | What it does | Stack |
|---|---|---|
| [Automated hydroponics controller](https://github.com/anerdygirl/hydroponic_main) | ESP32 controller with custom pH, TDS and DHT22 sensor drivers, pump scheduling and grow-light control | C++ · ESP32 |
| [C shell from scratch](https://github.com/anerdygirl/codecrafters-shell) | Bash-like shell with built-ins, external commands, stdout redirection and quoting | C · CMake |
| [EcoChef — Hack-E hackathon](https://github.com/anerdygirl/hack-E-EcoChef) | Anomaly detection on digester sensor data and methane-yield prediction | Python · TensorFlow |
| [Computer-vision exercises](https://github.com/anerdygirl/cv-learning) | Stereo SGBM matching, disparity maps and depth calculation on Middlebury scenes | Python · OpenCV |
| [ESP32 sensor drivers](https://github.com/anerdygirl/DHT22_driver_esp32) | DHT22, [pH](https://github.com/anerdygirl/PH_driver_esp32) and [TDS](https://github.com/anerdygirl/TDS_driver_esp32) drivers for Arduino / ESP32 | C++ · Arduino |

## Let's connect

- **Open to internships** in embedded systems, firmware and edge AI.
- **Email:** [farah.boukadi@gmail.com](mailto:farah.boukadi@gmail.com)
- **GitHub:** [@anerdygirl](https://github.com/anerdygirl)
