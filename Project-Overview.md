# Smart Home Environmental Monitoring System

## Overview

This project aims to create a **smart home environmental monitoring system** using a **Raspberry Pi 4**, designed to collect and display real-time data from key environmental sensors, including temperature, humidity, and pressure. This data will be accessible remotely through a web-based interface, allowing users to monitor current conditions and review historical data to observe trends over time.

The primary objective is to build a **practical, real-life system** that can monitor environmental conditions in a home setting while providing an extensible framework that can be expanded with additional sensors and functionality. Since this project is part of the Linux Embedded Systems course, it offers an excellent opportunity to apply the technical skills learned so far in an integrated, hands-on environment. The design combines **kernel-level programming** (developing drivers and modules for interacting with sensors) with **user-space applications** (for data processing and web-based visualization), providing a comprehensive experience in embedded systems development on Linux.

![image](overview.png)

## Target Build System
Buildroot will be used for this project.

## Hardware Platform
A personal **Raspberry Pi 4 Model B** will be used for this project.

## Open Source Projects Used
- [Flask](https://flask.palletsprojects.com/en/stable/): For developing the web server interface, which will serve sensor data to users.
- [SQLite](https://www.sqlite.org/index.html): Lightweight, file-based, and ideal for embedded systems like the Raspberry Pi. SQLite does not require a server, making it a straightforward choice for storing time-series data (sensor readings over time).
- [Google Charts API](https://developers.google.com/chart/): Free and widely used with excellent documentation, this API will be used for visualizing data on a webpage.

## Previously Discussed Content
The [Buildroot base setup](https://github.com/cu-ecen-aeld/buildroot-assignments-base/) will be used to initiate the base build system. Content developed during previous assignments, such as [aesdsocket](https://github.com/cu-ecen-aeld/assignments-3-and-later-msmouni/tree/main/server) and [aesd-char-dev](https://github.com/cu-ecen-aeld/assignment-9-msmouni/tree/main/base_external/package/aesd-char-dev), will serve as a foundation for testing the image on hardware and as a reference for developing new modules and drivers.

## New Content
New device drivers will be developed to communicate with hardware sensors using I2C or SPI protocols, creating an abstraction layer for user-space applications.

## Shared Material
Not applicable.

## Source Code Organization
- [Buildroot repository](https://github.com/msmouni/ecen-5713-final-project-buildroot)
- [Drivers repository](https://github.com/msmouni/ecen-5713-final-project-drivers)
- [Server Application](https://github.com/msmouni/ecen-5713-final-project-server-app)

## Schedule Page
[Project schedule](https://github.com/users/msmouni/projects/4)