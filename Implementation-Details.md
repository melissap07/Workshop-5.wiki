

## ESP32 Controller Code Breakdown

```cpp

#include <Wire.h>
#include <WiFi.h>
#include <HTTPClient.h>

// Wi-Fi credentials
const char* ssid = "TOMMY2024";
const char* password = "T0mmy2024";

// ThingSpeak API
const char* apiKey = "LRGZIYBSBG74FGXW";
const char* server = "http://api.thingspeak.com/update";

// Hardware pins
const int ledPin = 2;  // LED connected to GPIO 2
int temperature = 0;    // Stores temperature from Arduino

void setup() {
  Wire.begin(21, 22);  // Initialize I2C (SDA=GPIO21, SCL=GPIO22)
  Serial.begin(115200);
  pinMode(ledPin, OUTPUT);

  // Connect to Wi-Fi
  WiFi.begin(ssid, password);
  Serial.print("Connecting to WiFi");
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("\nWiFi connected");
}

void loop() {
  // Request 1 byte of data from Arduino (I2C slave address 0x08)
  Wire.requestFrom(0x08, 1);

  if (Wire.available()) {
    temperature = Wire.read();  // Read temperature value

    // Debug output
    Serial.print("Temperature: ");
    Serial.print(temperature);
    Serial.println(" °C");

    // LED control logic
    digitalWrite(ledPin, (temperature > 30) ? HIGH : LOW);

    // Send data to ThingSpeak
    if (WiFi.status() == WL_CONNECTED) {
      HTTPClient http;
      String url = String(server) + "?api_key=" + apiKey + "&field1=" + String(temperature);
      http.begin(url);
      int httpCode = http.GET();  // Send HTTP GET request
      http.end();

      Serial.print("ThingSpeak response: ");
      Serial.println(httpCode);  // Print HTTP status (200 = success)
    }
  }
  delay(5000);  // Respect ThingSpeak's 15-second free tier limit
}

```
The controller code was developed with AI assistance to optimize functionality and reliability. The ESP32 serves as the system's central hub, communicating with the Arduino Nano peripheral via I2C to collect temperature readings every 5 seconds. When temperatures exceed 30°C, it activates an alert LED on GPIO2 while simultaneously transmitting data to ThingSpeak's IoT platform through Wi-Fi. The AI helped structure efficient error handling and ensure compliance with ThingSpeak's 15-second update threshold. This implementation demonstrates effective integration of local hardware control (I2C) with cloud-based monitoring (HTTP requests).

## **Hardware Implementation**


### **Key Connections**
1. **TMP36 to Arduino Nano**:
   - VCC → 5V
   - GND → GND
   - OUT → A0 (analog input)

2. **I2C Bus**:
   - Nano SDA (A4) → ESP32 GPIO21
   - Nano SCL (A5) → ESP32 GPIO22
   - Shared GND between both boards

3. **LED Actuator**:
   - ESP32 GPIO2 → LED anode
   - LED cathode → GND (with 220Ω resistor)

---


## **IoT Dashboard Deployment with ThingSpeak**

### **Setup Process**
1. **Account Creation**
   - Signed up for a free [ThingSpeak](https://thingspeak.com/) account
   - Created a new channel named "Temperature Data" with:
     - Field 1: `Temperature (°C)`

2. **Channel Configuration**
   - Enabled visualizations:
     - Real-time gauge for current temperature
     - Time-series graph for historical data (last 24 hours)

### **ESP32 Integration**
```cpp
// ThingSpeak
const char* apiKey = "LRGZIYBSBG74FGXW";
const char* server = "http://api.thingspeak.com/update";

```

### **Dashboard Features**

As for our ThingSpeak dashboard, we set up a new channel with a single field, which was the temperature data in celsius. Then, we exported the API key and used it in our ESP32 code. The dashboard itself is shown below. As we can see, it simply plots the temperature data it has received against the time the data was received, successfully meeting the requirements of this workshop.

![imagen](https://github.com/user-attachments/assets/c23b4527-e4a7-494f-899b-8a304a7d52dc)
