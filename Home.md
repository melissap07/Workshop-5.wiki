Welcome to the Workshop-5 wiki. Here you will find all the documentation of the workshop #5.

## Workshop: 2-Layer Controller Design and Implementation and IoT Ecosystem Integration

### Context:

You are part of the control and automation engineering team at a smart home technology company. The company aims to develop systems that monitor and control home environments in real-time. As part of an upcoming product, your team is tasked with creating a temperature monitoring and alert system that integrates with the Internet of Things (IoT) ecosystem for remote monitoring and data analysis.

In this workshop, you will design and implement a 2-layer controller prototype for temperature monitoring and actuator control. You will also deploy a real-time dashboard to display current and historical data, ensuring remote supervision of the system through ThingSpeak. Additionally, you will engage in creating a video demonstration and submitting a technical Wiki report to strengthen your communication skills.

### Instructions:

1.  2-Layer Controller design and implementation (prototype):
   - Design and implement a controller-peripheral configuration using I2C communication.
   - The peripheral device must periodically (every 1 second) capture temperature data using the TMP36 or LM35 sensor o similar.
   - The peripheral will send the temperature data to the controller via I2C.
   - The controller will trigger an LED actuator when the temperature exceeds 30°C.

2. IoT Dashboard Deployment (prototype):
   -  Sign Up for ThingSpeak (link attached below).
   -  Use ThingSpeak to publish the real-time temperature data and any temperature alerts (temperature > 30°C).
   - Ensure that the dashboard includes:
   Current temperature display.
   Temperature alerts for values above 30°C.
   A graph of historical temperature data over time to allow for analysis and tracking.


# Table of Contents

## Table of Contents

1. [Introduction](#introduction)
2. [System Design](#system-design)
3. [Activity Diagram](#activity-diagram)
4. [Controller-Peripheral Architecture](#controller-peripheral-architecture)
5. [Implementation](#implementation)
6. [Hardware Setup](#hardware-setup)
7. [Software Implementation](#software-implementation)
8. [IoT Dashboard Deployment](#iot-dashboard-deployment)
9. [Testing and Results](#testing-and-results)
10. [Team Contributions](#team-contributions)
11. [Conclusion](#conclusion)
12. [References](#references)