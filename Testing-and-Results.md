## Functionality: 
The system was expected to capture temperature data, trigger the LED when temperatures exceeded 30°C, and update the ThingSpeak dashboard in real-time. For this purpose, the I2C communication between the microcontrollers and the Wi-Fi connection from the ESP32 had to also be succesful.

Once the system was built, it successfully read the data from the TMP36 sensor, turned on the LED light when the condition was met, and continuously updated the ThingSpeak channel's dashboard. Although it met every requirement, it must be noted that the sensor itself seemed to be faulty, and when disconnected and reconnected during a test run, temperature readings could vary tremendously.

## Reliability: 
The system demonstrated inconsistent performance over extended period of time, as previously stated. Not only did the temperature sensor often give innacurate readings, sometimes it was even unresponsive to temperature changes, or at the very least unreasonably unsensible.  

## Challenges: 
The main challenges we encountered while developing our solution were:
* The TMP36 sensor gave unaccurate readings sometimes.
* The EMP32 has a very weak Wi-Fi receptor, so we were forced to work in uncomfortable spaces for it to connect to our home router.
* The initial LM35 temperature sensor did not work at all and had to be replaced.
* The Arduino Nano needed us to configure a specific programmer and could not be programmed otherwise.
* The ESP32 was not detected by any port through any USB cable to one of our computers, so we had to switch laptops halfway through the development of our solution.