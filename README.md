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






## ESP32-CAM Wi-Fi Access Point Project

### Purpose
The purpose of this lab was to configure my ESP32-CAM as a Wi-Fi access point and access its camera through a web browser.

### Equipment
- ESP32-CAM
- USB data cable
- MacBook Pro
- Arduino IDE 2.3.10

### Steps Completed
1. Connected my ESP32-CAM to my MacBook using a USB cable.
2. Opened Arduino IDE and selected the AI Thinker ESP32-CAM board.
3. Created a separate copy of the CameraWebServer project.
4. Changed the Wi-Fi network name to ESP32-Rosa.
5. Configured a password for the new Wi-Fi network.
6. Changed WiFi.begin() to WiFi.softAP().
7. Updated the code to display the access point IP address.
8. Verified the code and uploaded it to the ESP32-CAM.
9. Opened the Serial Monitor at 115200 baud.
10. Confirmed that the access point started with IP address 192.168.4.1.
11. Connected my MacBook to the ESP32-Rosa Wi-Fi network.
12. Opened 192.168.4.1 in Google Chrome.
13. Started the camera stream and confirmed that it worked.
14. Saved screenshots of the process and results.

### Problems and Solutions
**Problem:** The Arduino code did not compile because I typed WiFi.softAp() incorrectly.

**Solution:** I corrected it to WiFi.softAP(), using uppercase A and P. After that, the code compiled successfully.

### Results
My ESP32-CAM successfully created its own Wi-Fi network called ESP32-Rosa. I connected my MacBook to this network and accessed the camera using the IP address 192.168.4.1. The camera displayed images in Google Chrome.

### Final Report
In this project, I learned how to configure an ESP32-CAM as a wireless access point. I also learned how to modify Arduino code, fix a compilation error, and access the camera without connecting to my home Wi-Fi network. The project worked successfully.
## CSN150 Final Project: ESP32-CAM Secure Local Wi-Fi Camera

### Project Overview
For my CSN150 final project, I chose to create a local Wi-Fi camera using an ESP32-CAM. The goal is to connect to the camera through a password-protected Wi-Fi network without using my home Wi-Fi network.

### Equipment and Resources
- ESP32-CAM (AI Thinker)
- ESP32-CAM-MB USB adapter
- USB data cable
- MacBook Pro
- Arduino IDE
- Google Chrome

Tutorial: https://randomnerdtutorials.com/esp32-cam-access-point-ap-web-server/

### Installation and Configuration
1. Connected the ESP32-CAM to my MacBook using the USB adapter and data cable.
2. Opened Arduino IDE and the CameraWebServer example.
3. Saved a separate copy of the project.
4. Configured the ESP32-CAM to create its own Wi-Fi network named ESP32-Rosa.
5. Added a password to protect the Wi-Fi network.
6. Changed the Wi-Fi connection code to use WiFi.softAP().
7. Updated the code to display the access point IP address.
8. Verified and uploaded the code to the ESP32-CAM.
9. Opened the Serial Monitor and confirmed the IP address was 192.168.4.1.
10. Connected my MacBook to the ESP32-Rosa Wi-Fi network.
11. Opened http://192.168.4.1 in Google Chrome.
12. Started the camera stream and verified that the video worked.

### Troubleshooting
The code initially failed to compile because I typed WiFi.softAP() incorrectly. After correcting the capitalization, the code compiled and uploaded successfully.

### Results
The ESP32-CAM successfully created a password-protected local Wi-Fi network. I connected my MacBook and viewed the live camera stream in Google Chrome.

### Security Considerations
The Wi-Fi password restricts access to the camera's wireless network. However, this project does not provide encrypted video streaming or complete camera security. It is intended as a local educational demonstration.

### Screenshots and Evidence
The project screenshots document:
- Successful Arduino IDE upload.
- Serial Monitor showing the access point IP address.
- MacBook connected to ESP32-Rosa.
- Camera web interface displaying the live stream.

### Conclusion
This project helped me learn how to configure a wireless access point, modify Arduino code, troubleshoot a compilation error, and test a local network camera. The ESP32-CAM worked successfully during my testing.
