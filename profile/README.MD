# 🖥️ Open-LinCast: Cross-Platform Extended Display for Linux

> **Open Source Linux display casting: Kernel-level extended monitor support for all your mobile and desktop devices via USB/Network.**

Open-LinCast is a fully open-source (**GPLv3**) project dedicated to providing a high-performance, low-latency solution for extending your Linux desktop onto various external devices, bypassing the limitations of proprietary drivers and standard network protocols.

## 🚀 The Core Technology Differentiator

Open-LinCast achieves native performance and stability by integrating directly with the Linux graphics stack, ensuring the extended display is treated as a first-class citizen by the operating system:

* **Kernel Modesetting (`vkms`):** We utilize the Virtual Kernel Modesetting driver to create a **genuine extended display device** at the kernel level.
* **Performance Streaming:** We leverage highly optimized open-source encoders (e.g., FFmpeg/H.264) to capture and stream the virtual screen contents efficiently.
* **Wired Reliability:** The primary connection method uses fast **USB/ADB tethering** to ensure a stable, low-latency stream, with plans for robust network support.

---

## 🧭 Project Architecture & Repositories

The Open-LinCast ecosystem is built across several components, each housed in its own repository within this organization:

### 1. `open-lincast-host-ctl` (Core C Program)

| Component | Language | Status | Focus |
| :--- | :--- | :--- | :--- |
| **Control Utility** | C | Initial Development | Manages the core system process: loading `vkms`, setting up the virtual display using `libdrm`, and launching/managing the streaming server process. |
| **Server Engine** | C | Planning | The optimized streaming server that captures the `vkms` framebuffer and encodes/streams the video data using high-performance protocols. |

### 2. `open-lincast-gnome-ext` (Desktop Integration)

| Component | Language | Status | Focus |
| :--- | :--- | :--- | :--- |
| **GNOME Extension** | GJS (JavaScript) | Initial Development | Provides the Quick Settings menu toggle for one-click **start/stop** functionality, executing the host control utility asynchronously. |

### 3. `open-lincast-android-client` (First Client)

| Component | Language | Status | Focus |
| :--- | :--- | :--- | :--- |
| **Android Application** | **Java (Native)** | Planning | The client application, developed in native Java, responsible for receiving the optimized video stream (H.264/WebRTC), hardware decoding it, and displaying it fullscreen on the tablet/phone. |

---

## 🗺️ Roadmap & Future Development

Our vision is to expand Open-LinCast into a versatile, cross-platform display platform. Key future goals include:

### Cross-Platform Clients
* `open-lincast-ios-client`: Client application for Apple devices.
* `open-lincast-win-client`: Client application for Windows devices.
* `open-lincast-mac-client`: Client application for macOS devices.

### Network & Deployment Enhancements
* **Microservice Deployment:** Developing a flexible server or **Docker** containerization strategy for the host streaming engine, allowing for easy deployment and advanced network configuration.
* **Wireless Streaming:** Implementing efficient network protocols for robust wireless casting functionality, complementing the core USB connection.

---

## 🤝 Contribution & Community

Open-LinCast is an entirely **GPLv3** project built by and for the community. We welcome contributions in all areas, including:

* C Development for the core host logic.
* GJS/Linux for desktop integration and configuration.
* Mobile Development (Java/Kotlin and Swift) for the client applications.
* Testing, documentation, and design.

Please check the individual repository READMEs for specific contribution guides.
