# Welcome to the AAEON UP AI toolkit

## Overview
The AAEON UP AI Toolkit is a comprehensive software solution designed to accelerate AI development and deployment on AAEON edge computing platforms. It provides seamless integration of AI frameworks and advanced hardware accelerators, enabling real-time object detection, natural language processing and other functions. Whether you’re working with vision-based applications or chatbots, the toolkit delivers high-performance capabilities tailored for a wide range of use cases, from industrial automation to smart environments. It supports a variety of AI accelerators, such as Hailo-8/8L, Intel NPU, and Nvidia GPU, and is compatible with mainstream operating systems, providing a user-friendly interface for quick start and environment configuration.

## System Requirements
### Hardware Compatibility
* UP Squared
* UP Squared Pro
* UP Squared V2
* UP Xtreme i11
* UP Xtreme i12
* UP Xtreme i14
* UP Xtreme ARL
* UP Squared 6000
* UP 4000
* UP 7000
* UP 7100 Squared
* UP Squared Pro 7000
* UP Squared i12

### Supported AI Accelerators
- Hailo-8/8L
- Intel NPU
- Intel GPU
- Nvidia GPU

### Operating System Support
| AI Accelerator | Windows 10 21H2 LTSC | Windows 11 24H2 LTSC | Ubuntu 22.04 | Ubuntu 24.04 |
|:-------------:|:--------------------:|:-------------------:|:------------:|:------------:|
| Hailo-8/8L    | ✅                  | ✅                 | ✅           | ✅          |
| Intel NPU     | ❌                  | ✅                 | ✅           | ✅          |
| Intel  GPU    | ✅                  | ✅                 | ✅           | ✅          |
| Nvidia GPU    | ✅                  | ✅                 | ✅           | ✅          |

## Quick Start Guide
Download [latest](https://github.com/up-division/up-ai/archive/refs/heads/master.zip) release version and unzip it to up-ai folder


### Windows Installation
1. Navigate to installation directory: up-ai
2. Run `prepare.bat`
   - System reboot required after installation
   - Internet connection required
3. Launch application with `Start_app.bat`
   - Follow prompts to select demo type and hardware

### Linux Installation
1. Navigate to installation directory:
    ```bash
    cd up-ai
    ```
2. Give `prepare.sh` and `start_app.sh` execution permissions
    ```bash
    chmod +x prepare.sh start_app.sh
    ```
3. Run `prepare.sh`
    - Select option "2" for automatic installation
    - System reboot required after installation
    - Internet connection required
4. Launch application with `start_app.sh`
    - Follow prompts to select demo type and hardware
    ```bash
    ./start_app.sh
    ```

## AI Examples
### Edge-AI-Sizing-Tool
The Edge AI Sizing Tool showcases the scalability and performance of AI use cases on Intel-based edge devices. With zero-code configuration, users can effortlessly set up AI applications by selecting inputs, accelerators, performance modes, and AI models. The tool provides real-time monitoring of system performance metrics, such as CPU and GPU usage, memory consumption, and inference speed, enabling users to optimize AI workflows and make informed decisions.

- Path: `demos/edge-ai-sizing-tool`
- Start / Stop: `start.bat` / `stop.bat` (Windows), `start.sh` / `stop.sh` (Linux)
- Note: `start.bat`/`start.sh` launches the Next.js service in the background via PM2 and opens the browser almost immediately, while the backend service is usually not fully ready yet. Please wait a moment and reload the page before the UI shows up correctly.

![demo](https://github.com/up-division/up-ai/blob/master/docs/images/demo.gif)

### Chatbot
Our chatbot leverages advanced Natural Language Processing (NLP) technology to:
- Process and understand user text input
- Generate contextually relevant responses
- Enable natural conversational flow
- Handle complex semantic and grammatical structures

- Path: `demos/chatbot`
- Start: `run.bat`

![chatbot](https://github.com/up-division/up-ai/blob/master/docs/images/chatbot.PNG)

### Object Detection
Real-time object detection capabilities include:
- Live video and camera feed processing
- Multi-object detection and tracking
- Support for various object classes (people, vehicles, animals, etc.)
- Real-time performance optimization

- Path: `demos/obj-detect`
- Start: `run.bat`

Note: The default camera index is set to 0, which corresponds to the first camera device.

⭐ You can press 'C' to view CPU usage, press 'M' to view memory usage, or press 'A' to view both CPU and memory usage together.
<p align="left">
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/noHWM.PNG" width="45%" />
  <img src="https://github.com/up-division/up-ai/blob/master/docs/images/HWM.PNG" width="45%" />
</p>

### Benchmark tools
- [OpenVINO Benchmark](https://github.com/up-division/up-ai/wiki/OPENVINO-Benchmark)
- [Hailo Benchmark](https://github.com/up-division/up-ai/wiki/Hailo-Benchmark)
### Model converter
- [OpenVINO Model Preparation](https://docs.openvino.ai/2025/openvino-workflow/model-preparation.html#)
- [Hailo Model Conversion](https://github.com/up-division/up-ai/wiki/Hailo-Model-Conversion)

