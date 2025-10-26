# Overview

This page provides an overview of **Marwan SMOUNI**’s contribution to the **AESD Final Project — Environmental Monitoring System using Raspberry Pi 4 and Buildroot**.

The project implements a complete embedded system for environmental data acquisition and visualization.
It includes:

- Integration of **HTU21D** and **BMP280** sensors via the I²C interface.
- Development of user-space applications for **data acquisition** and **storage in SQLite**.
- A **Flask-based web server** with **Bootstrap**, **JavaScript**, and **Google Charts** to visualize real-time and historical sensor data.
- Deployment of the entire system as a **custom Buildroot image** running on the Raspberry Pi 4.

---

# Video Outline

See [**Demonstration Video**](https://www.dropbox.com/scl/fi/22d3aty4wtooce8j3ulom/demo.mp4?rlkey=rvvpuupl3xvvj1m8r2gymanms&e=1&st=gdndqcq7&dl=0)

The video demonstrates:

- The hardware setup — HTU21D and BMP280 sensors connected to the Raspberry Pi 4 via the I²C bus.
- The boot process of the custom Buildroot image on the Raspberry Pi 4.
- Verification that the applications (`rpi_sensors` and `rpi_web_app`) are running using:

  ```bash
  ps aux | grep rpi_
  ```

- The Raspberry Pi’s Ethernet connection to the local router.
- Accessing the Flask web interface from another device, showing live and historical sensor data visualized through Bootstrap and Google Charts.

---

## Challenges

The most difficult challenges encountered during this project were:

- **Configuring the I²C interface** — enabling the `/dev/i2c-1` device required careful setup of the Linux kernel modules (`i2c-dev`, `i2c-bcm2835`) and correct device tree overlays.
- **Ensuring module and API compatibility** — during integration, some Buildroot and Python package versions introduced API changes that caused temporary incompatibilities, requiring manual adjustments in configuration and code.

These challenges provided valuable experience in debugging low-level hardware interfaces and managing dependency consistency in embedded Linux environments.

---

## Lessons Learned

The most important topics learned from this project were:

- **Hardware support in Buildroot** — understanding how to enable hardware interfaces (like I²C) in Buildroot by adding kernel modules, configuring Linux options, and integrating them through external packages.
- **Device configuration via `config.txt`** — discovering how the Raspberry Pi’s `/boot/config.txt` file controls hardware overlays and how enabling `dtoverlay=i2c1` ensures the I²C interface is available at boot.
- **End-to-end system integration** — from low-level driver configuration to high-level web visualization, seeing how all layers of an embedded Linux system work together.
