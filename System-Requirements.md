# **System Requirements Specification (SRS) for Home Security System**

## **1. Introduction**
### **1.1 Purpose**
This document defines the functional and non-functional requirements for the home security system using two ESP32 microcontrollers. The system aims to provide secure access control, motion detection, alarm activation, and real-time monitoring.

### **1.2 Scope**
The system includes:
- Motion detection using a **PIR sensor**.
- Theft detection using an **accelerometer**.
- Locking/unlocking of doors and windows using a **strike lock and servo motor**.
- Alarm activation through a **buzzer**.
- User authentication via a **keypad**.
- System status display on an **OLED or LCD screen**.
- Secure **Wi-Fi-based communication** between two ESP32 boards.
- Remote access for unlocking and security alerts.

### **1.3 Definitions, Acronyms, and Abbreviations**
- **ESP32** – A Wi-Fi and Bluetooth-enabled microcontroller used for processing and control.
- **PIR Sensor** – Passive Infrared sensor for motion detection.
- **Accelerometer** – Sensor detecting movement of important items.
- **Strike Lock** – An electronically controlled door locking mechanism.
- **Servo Motor** – A motor used for window locking/unlocking.
- **I2C** – Communication protocol used for displays and accelerometer.
- **UART** – Serial communication used between ESP32 boards (alternative to Wi-Fi).

### **1.4 References**
- ESP32 Official Documentation: [https://docs.espressif.com/](https://docs.espressif.com/)
- Arduino Libraries for ESP32: [https://github.com/espressif/arduino-esp32](https://github.com/espressif/arduino-esp32)

---

## **2. Overall Description**
### **2.1 Product Perspective**
The home security system is an embedded system designed for **real-time monitoring and control** of access points in a home. It integrates multiple sensors and actuators with **secure password-based access control** and **alarm notifications**.

### **2.2 Product Functions**
1. **Motion Detection** – Detects unauthorized movement using a PIR sensor.
2. **Theft Detection** – Detects unauthorized movement of valuables using an accelerometer.
3. **Door & Window Control** – Locks and unlocks doors/windows using a strike lock and servo motor.
4. **Alarm System** – Activates buzzer on unauthorized access attempts.
5. **User Authentication** – Allows authorized access using a keypad-based password system.
6. **System Status Display** – Provides real-time status updates on an OLED/LCD screen.
7. **Remote Access Control** – Allows authorized users to unlock doors remotely via Wi-Fi.

### **2.3 User Characteristics**
- **Homeowners** – Primary users who activate/deactivate the system.
- **Remote Users** – Secondary users with authorization for remote unlocking.
- **Intruders** – Unauthorized individuals whose access should be prevented.

### **2.4 Constraints**
- **Power Dependency** – Requires a **12V adapter** for the strike lock and **5V step-down module** for ESP32.
- **Wi-Fi Connection Required** – Two ESP32 boards communicate via Wi-Fi (fallback to UART if Wi-Fi fails).
- **Limited Password Attempts** – System locks out after multiple failed attempts to prevent brute-force attacks.

---

## **3. Specific Requirements**
### **3.1 Functional Requirements**
| ID  | Requirement Description |
|-----|-------------------------|
| FR-01 | The system shall detect motion using a PIR sensor and trigger an alarm if unauthorized movement is detected. |
| FR-02 | The system shall detect movement of valuables using an accelerometer and trigger an alarm if unauthorized movement occurs. |
| FR-03 | The system shall allow users to enter a password via the keypad to lock/unlock the door. |
| FR-04 | The system shall limit incorrect password attempts to 3 before triggering an alarm. |
| FR-05 | The system shall display system status (armed/disarmed, alarm triggered) on an OLED or LCD screen. |
| FR-06 | The system shall activate a buzzer when unauthorized access is detected. |
| FR-07 | The system shall support remote unlocking via a secure Wi-Fi connection. |
| FR-08 | The ESP32 boards shall communicate via Wi-Fi to synchronize alarm status. |

### **3.2 Non-Functional Requirements**
| ID  | Requirement Description |
|-----|-------------------------|
| NFR-01 | The system shall respond to sensor inputs within **500ms**. |
| NFR-02 | The system shall consume **less than 500mA** under normal operation. |
| NFR-03 | The system shall use **AES-128 encryption** for remote access authentication. |
| NFR-04 | The system shall operate reliably for **24/7 monitoring**. |
| NFR-05 | The system shall log all access attempts (successful/failed) for later review. |

---

## **4. Hardware & Software Requirements**
### **4.1 Hardware Requirements**
| Component | Specification |
|-----------|--------------|
| Microcontroller | ESP32 (2 Boards) |
| Motion Sensor | PIR Sensor (HC-SR501) |
| Theft Detection Sensor | Accelerometer (MPU6050) |
| Lock Mechanism | Electric Strike Lock |
| Window Lock | Servo Motor (SG90/MG995) |
| Alarm | Active Buzzer |
| User Input | 4x4 Keypad |
| Display | 0.96” OLED or 16x2 LCD |
| Power Supply | 12V Adapter, 5V Step-down Module |

### **4.2 Software Requirements**
| Component | Specification |
|-----------|--------------|
| Programming Language | C++ (Arduino Framework) |
| Development IDE | Arduino IDE / PlatformIO |
| Communication Protocol | Wi-Fi (Fallback: UART) |
| Security Libraries | AES Encryption for Remote Access |
| Required Libraries | Keypad.h, Servo.h, Wire.h, Adafruit GFX |

---

## **5. Assumptions & Dependencies**
- **Wi-Fi Network Availability** – The system relies on a **stable Wi-Fi connection** for remote access and board-to-board communication.
- **Power Supply Stability** – The system requires a **12V power source** for operation.
- **User Compliance** – Homeowners are expected to **remember their password** to prevent unnecessary lockouts.
- **Firmware Updates** – Periodic **firmware updates** may be required for performance improvements and security patches.

---

## **6. Conclusion**
This document defines the requirements for the **Home Security System** using **two ESP32 boards**. It ensures that the system meets functional, security, and performance standards while supporting **motion detection, authentication, and remote access control**. 

By following this specification, the development process will remain structured and aligned with project objectives.
