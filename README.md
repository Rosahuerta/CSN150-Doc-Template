# Cybersecurity : CSN150
Project: ESP32-CAM Set and Arduino Installation

## Purpose
The purpose of this project is to set up Arduino IDE and learn how to use the ESP32-CAM. 

## Equipment
* [ESP32Cam](https://www.amazon.com/Aideepen-ESP32-CAM-Bluetooth-ESP32-CAM-MB-Arduino/dp/B08P2578LV/ref=sr_1_3?crid=4FY0ECFW0ZX7&keywords=ESP32+Cam&qid=1678902050&sprefix=esp32+cam%2Caps%2C240&sr=8-3)

* [USB Micro Data Cable](https://www.amazon.com/AmazonBasics-Male-Micro-Cable-Black/dp/B0711PVX6Z/ref=sr_1_1_sspa?keywords=micro+usb+data+cable&qid=1678902214&sprefix=Micro+USB+data+%2Caps%2C89&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFaU0NaUVZHU1RFUlAmZW5jcnlwdGVkSWQ9QTA3NTA4MDVFVERCS01HVlgxM1YmZW5jcnlwdGVkQWRJZD1BMDE4NTE1NTIwWUdONkdWSzU1M1Amd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl)

## Links to documentation and tools

##### Video 1: 

##### Other Links: 

##### AI GPTs used

## Steps I followed
1. I created a fork of my professor's GitHub repository.
2. I downloaded Arduino IDE 2.3.10 for macOS Intel.
3. I installed Arduino IDE on my MacBook Pro.
4. I opened Arduino IDE to check that it was working.
5. I took a screenshot of the installed program.

## Problems and Solutions
I did not have any problems installing Arduino IDE.

**Problem:** 

**Solution:**

### Example Problem
**Problem:** Arduino code will not load on ESP32 Cam.
**Solution:** Camera drivers were incorrect I needed to install the driver: [https://www.wch-ic.com/downloads/CH341SER_ZIP.html](https://github.com/martin-ger/esp32_nat_router).  I used file, "CH341SER.ZIP" and it worked.

## Final Report

## ESP32-CAM Camera Firmware Setup

### Purpose
The purpose of this lab was to configure the ESP32-CAM and test its camera using Arduino IDE.

### Steps Completed
1. Connected my ESP32-CAM to my MacBook using a USB data cable.
2. Opened Arduino IDE and selected the AI Thinker ESP32-CAM board.
3. Opened the CameraWebServer example.
4. Selected CAMERA_MODEL_AI_THINKER in the board_config.h file.
5. Entered my Wi-Fi network name and password in the Arduino sketch.
6. Verified the code and uploaded it successfully to the ESP32-CAM.
7. Opened the Serial Monitor at 115200 baud.
8. Confirmed that the camera connected to Wi-Fi and displayed the Camera Ready message.
9. Opened the camera's IP address in Google Chrome.
10. Tested the camera and changed the resolution to VGA (640 × 480).

### Results
The ESP32-CAM successfully connected to Wi-Fi and displayed images in the web browser. I tested the camera and saved a screenshot showing that it was working.

### Conclusion
This lab helped me understand how to configure an ESP32-CAM, upload camera firmware, and access the camera through a web browser.






