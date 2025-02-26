# **Home Security System - Use Case Document**

## **1. Introduction**
This document outlines the use cases for the home security system utilizing two ESP32 boards. The system ensures secure access control, motion detection, and alarm activation while providing real-time monitoring and alerts.

---

## **2. Actors**
- **Homeowner (Primary User):** The person authorized to control and monitor the security system.
- **Intruder:** An unauthorized person attempting to gain access.
- **System Administrator (Optional):** The person responsible for system maintenance, updates, and troubleshooting.
- **Remote User (Optional):** An authorized user accessing the system remotely for status updates or unlocking mechanisms.

---

## **3. Use Cases**

### **3.1 Use Case 1: System Activation**
**Actor:** Homeowner  
**Description:** The homeowner activates the security system before leaving the house.  
**Preconditions:**  
- System is powered on.
- Authentication is completed (if required).  

**Main Flow:**
1. The homeowner enters the correct password on the keypad.
2. The system verifies the password.
3. The ESP32 (Primary Board) arms the security system.
4. A confirmation message is displayed on the screen.
5. The system starts monitoring motion and unauthorized access.
   
**Postconditions:**  
- Security system is active.  
- Sensors are ready to detect movement.  

---

### **3.2 Use Case 2: Unauthorized Motion Detection & Alarm Activation**
**Actor:** Intruder  
**Description:** The system detects unauthorized motion and triggers an alarm.  
**Preconditions:**  
- Security system is armed.  

**Main Flow:**
1. The motion sensor (PIR) detects movement.
2. The ESP32 (Primary Board) processes the signal.
3. If movement is detected, the secondary ESP32 (Alarm Board) is notified.
4. The alarm buzzer is activated.
5. A security alert is displayed on the screen.
6. The system waits for user intervention or auto-disarms after a set period.

**Postconditions:**  
- The alarm has been triggered.  
- Unauthorized movement is logged.  

---

### **3.3 Use Case 3: Door Lock/Unlock with Authentication**
**Actor:** Homeowner  
**Description:** The homeowner locks or unlocks the door using a password.  
**Preconditions:**  
- Security system is active.  
- The door is currently locked or unlocked.  

**Main Flow:**
1. The homeowner enters the password on the keypad.
2. The ESP32 verifies the password.
3. If correct, the system triggers the strike lock to lock/unlock the door.
4. A confirmation message is displayed on the screen.
5. The system logs the action.

**Postconditions:**  
- The door is locked/unlocked securely.  
- The action is logged in the system.  

---

### **3.4 Use Case 4: Remote Door Access Control**
**Actor:** Remote User  
**Description:** The homeowner remotely unlocks the door.  
**Preconditions:**  
- Security system is online.
- Remote access is enabled.

**Main Flow:**
1. The remote user sends a request to unlock the door via a mobile app or web interface.
2. The ESP32 receives and verifies the request.
3. If authorized, the strike lock is triggered to unlock the door.
4. A confirmation message is sent back to the remote user.
5. The action is logged.

**Postconditions:**  
- The door is unlocked remotely.  
- The action is logged for security.  

---

### **3.5 Use Case 5: Accelerometer-Based Theft Detection**
**Actor:** Intruder  
**Description:** The system detects unauthorized movement of important items using the accelerometer.  
**Preconditions:**  
- Security system is armed.  

**Main Flow:**
1. The accelerometer detects movement beyond a threshold.
2. The ESP32 (Primary Board) processes the signal.
3. If unauthorized movement is detected, an alarm is triggered.
4. A security alert is displayed on the screen.
5. The system notifies the homeowner (if remote access is enabled).

**Postconditions:**  
- The system has detected unauthorized movement.  
- Security alert is logged and processed.  

---

### **3.6 Use Case 6: System Deactivation**
**Actor:** Homeowner  
**Description:** The homeowner deactivates the security system before entering the house.  
**Preconditions:**  
- The security system is active.  

**Main Flow:**
1. The homeowner enters the correct password on the keypad.
2. The system verifies authentication.
3. The security system is deactivated.
4. A confirmation message is displayed on the screen.

**Postconditions:**  
- Security system is disarmed.  
- Sensors stop monitoring movement.  

---

## **4. Additional Considerations**
- **Fail-Safe Mechanism:** If the system detects multiple failed authentication attempts, it will lock out further attempts and trigger an alert.
- **Backup Power Support:** Ensuring continuous operation in case of a power failure.
- **Wi-Fi Communication:** The two ESP32 boards communicate over Wi-Fi for alarm synchronization.

---

## **5. Conclusion**
This use case document defines key interactions between the actors and the home security system. It ensures that the system meets security, reliability, and usability requirements while supporting multiple access control and monitoring mechanisms.
