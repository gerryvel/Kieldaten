# BD Kiel Sensor Modul

![ESP32](https://img.shields.io/badge/ESP32-grey?logo=Espressif)
![KiCad](https://img.shields.io/badge/KiCad-darkblue?logo=KiCad)
![Relaise](https://img.shields.io/github/release-date/gerryvel/Kieldaten?)
![lastcommit](https://img.shields.io/github/last-commit/gerryvel/Kieldaten)
[![OBP](https://img.shields.io/badge/Sailing_with-OpenBoatsProjects-blue)](https://open-boat-projects.org/de/)

## Description

With the ESP32 and 1 Sensors distance (ToF) it's possible monitoring the varaible keel (Kiel).
The ESP32 in this project is an Adafruit Huzzah! ESP32. This is a small module without USB connector. 
All data is available in the web interface. 
Kiel-data are available as NMEA0183 UDP-Stream over Wlan.
NMEA2000 are Linear Actor available with PGN 128780.

This Waveshare TOF (time of flight) is a mini laser ranging sensor with embedded MCU and ranging algorithm, which the measuring range is up to 7.8m and the accuracy is up to ±4cm.
The TOF has a "Field of View (FOV)" from 2°-3°. This is very small and good for the "Kielschacht".
It's a Hardware Assistant avaliable [Link](https://www.waveshare.com/wiki/TOF_Laser_Range_Sensor_Mini?srsltid=AY6E9636LqBOvCsdonxcy6JOcJHQ8IlEtctg774AnhcbrSqLkWIAvJib) for Test and Firmware-Update.

The 12 Volt is reduced to 5 Volt with a DC Step-Down_Converter. 12V DC comes from the N2k Bus Connector with the M12 Connector.

The Website use LittleFS Filesystem. You must use Partition Schemes "Minimal SPIFFS with APPS and OTA".
The HTML Data upload separately with 
- Arduino IDE > "ESP 32 Sketch Data upload" or 
- VS-Code > Build Filesystem and Upload Filesystem Image (PlatformIO) 
from /data directory.

## Physik

The TOF Laser Range Sensor series is a laser ranging sensor based on TOF (Time of Flight) technology. With a built-in controller and ranging algorithm, the ranging range can reach 7.8m and the accuracy is up to ±4cm. It supports UART, I2C and I/O complementary level output communication, with an ultra-small FOV angle, enabling stronger resistance to light interference for longer distance, suitable for both indoor and outdoor environments, with the highest light intensity resistance of approximately 100K LUX, which can be used as a distance measurement tool for distance detection, can also be used as a robot obstacle avoidance/route planning, and can also be used for ceiling detection and material level measurement and other fields. 

## Partlist

- TOF Mini Laser Range Sensor [Link](https://www.waveshare.com/tof-laser-range-sensor-mini.htm?srsltid=AY6E962-6egqFULffjXEt2RjNRnC6zmp45wjj5hk0bU73lOjESGbb7W7)
- Resistor 200Ohm , 10kOhm
- Adafruit Huzzah! ESP32 (for programming need USB-Adapter)[Link](https://www.exp-tech.de/plattformen/internet-of-things-iot/9350/adafruit-huzzah32-esp32-breakout-board)
- SN65HVD230 [Link](https://www.reichelt.de/high-speed-can-transceiver-1-mbit-s-3-3-v-so-8-sn-65hvd230d-p58427.html?&trstct=pos_0&nbc=1)
- Traco-Power TSR 1-2450 for 12V / 5V [Link](https://www.reichelt.de/dc-dc-wandler-tsr-1-1-w-5-v-1000-ma-sil-to-220-tsr-1-2450-p116850.html?search=tsr+1-24)
- Case Wago 789 [Link](https://www.conrad.de/de/p/wago-789-905-hutschienen-gehaeuse-90-x-17-5-x-55-polyamid-6-6-grau-1-set-530120.html)
- Resistor 200Ohm , 10kOhm


## Wiring diagram



## PCB and Housing assembly



PCB by Aisler [Link](https://aisler.net/p/NZFHAMAJ)

## Webinterface



## Plotter




## Versions

- 1.1 change to Waveshare TOF
- 1.0 working Version
