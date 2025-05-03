# Activity Diagram
The activity diagram below outlines the system’s functionality:

1. Peripheral Device: Captures temperature data every 1 second and sends it to the controller via I2C.
2. Controller: Receives the data, checks if the temperature exceeds 30°C, and triggers an LED actuator if necessary. It also publishes the data to ThingSpeak.
3. ThingSpeak Dashboard: Displays real-time temperature, alerts, and historical data.

![ws5 drawio](https://github.com/user-attachments/assets/673dcb69-8764-46f9-9eb1-db6b74c90b66)

[ws5.drawio.pdf](https://github.com/user-attachments/files/20019124/ws5.drawio.pdf)

***

# **Controller-Peripheral Architecture**  

## **Overview**  
This project implements a **2-layer controller architecture** consisting of:  
- **Peripheral Device** (Arduino Nano + TMP36) – Captures temperature data and transmits it to the controller.  
- **Controller Device** (ESP32) – Processes data, controls actuators, and manages IoT communication.  

---

## **Roles and Responsibilities**  

### **1. Peripheral Device (Arduino Nano)**  
| **Role**            | **Key Responsibilities**                          | **Communication**       |  
|----------------------|--------------------------------------------------|-------------------------|  
| **Data Acquisition** | - Reads temperature from TMP36 sensor.           | **I2C (Slave Mode)**    |  
|                      | - Sends data to ESP32 via I2C.                   |                         |  

### **2. Controller Device (ESP32)**  
| **Role**                     | **Key Responsibilities**                          | **Communication**       |  
|-------------------------------|--------------------------------------------------|-------------------------|  
| **Data Processing & IoT**     | - Receives temperature data via I2C (Master).    | **I2C (Master) + Wi-Fi**|  
|                              | - Triggers LED if temperature > 30°C.            |                         |  
|                              | - Publishes data to ThingSpeak via Wi-Fi.        |                         |  

---

## **Hardware Connections**  

### **Peripheral Setup (Arduino Nano + TMP36)**  
| **Component**       | **Connection**               |  
|----------------------|------------------------------|  
| **TMP36 Sensor**    | - `VCC` → `5V`               |  
|                     | - `GND` → `GND`              |  
|                     | - `Output (Vout)` → `A0`     |  
| **I2C to ESP32**    | - `SDA (A4)` → `ESP32 GPIO 21` |  
|                     | - `SCL (A5)` → `ESP32 GPIO 22` |  
|                     | - `GND` → Common Ground      |  

### **Controller Setup (ESP32)**  
| **Component**       | **Connection**               |  
|----------------------|------------------------------|  
| **LED Actuator**    | - `LED (+)` → `GPIO 2` (with 220ohm resistor) |  
|                     | - `LED (-)` → `GND` |  
| **Wi-Fi**          | - ESP32 connects to local network |  


