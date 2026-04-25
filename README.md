# 💊 Smart Pill Dispenser using ESP32

> An automated medication management system built with ESP32, RTC (DS3231), servo motors, IR sensor, buzzer, and LCD display — designed to improve medication adherence and reduce human error.

---

## 📌 Overview

Medication non-adherence is a major challenge in healthcare systems worldwide. Elderly patients with memory issues and busy professionals with unpredictable schedules often struggle to follow complex medicine routines, leading to:

- ❌ Missed doses
- ❌ Accidental double dosing
- ❌ Delayed medication intake
- ❌ Lack of caregiver monitoring
- ❌ Serious health risks

The **Smart Pill Dispenser** solves this by automating the pill dispensing process using real-time scheduling and sensor-based verification — combining ESP32 processing power, RTC-based accurate timing, servo-controlled dispensing, IR sensor confirmation, buzzer alerts, and an LCD status display into a reliable, fail-safe healthcare assistance system.

---

## 🚨 Problem Statement

Current healthcare systems rely heavily on patient self-management, yet medication non-adherence remains a critical failure point. Patients — especially:

- 🧓 Elderly individuals with cognitive decline
- 🏥 Patients with chronic illnesses
- 💼 Busy professionals with irregular schedules

...often fail to maintain proper medication routines, resulting in:

- Missed doses
- Accidental repeated doses
- No real-time tracking
- Increased medical emergencies

---

## ✅ Our Solution

The Smart Pill Dispenser **removes human error** from routine medication management.

Using precise RTC scheduling and automated servo control, the system dispenses pills at predefined times. An IR sensor verifies whether the pill has been taken, while the buzzer alert system reminds the user until confirmation is received — ensuring:

- ✔️ Accurate dispensing
- ✔️ Timely reminders
- ✔️ Reduced missed doses
- ✔️ Improved patient safety

---

## ✨ Features

| Feature | Description |
|---|---|
| ⏰ Scheduled Dispensing | Automated pill dispensing based on real-time clock |
| 🗂️ Multiple Slots | Supports multiple scheduled medication time slots |
| 🔧 Servo Control | Motor-controlled compartments for precise dispensing |
| 🔔 Buzzer Alerts | Audible reminders until pill pickup is confirmed |
| 📡 IR Detection | Sensor-based verification of pill pickup |
| 🖱️ Manual Override | Push button for manual dispensing control |
| 🖥️ LCD Display | Real-time clock and status messages |
| 🛡️ Double-Dose Prevention | Logic to prevent repeated dispensing |
| ⏳ Fail-Safe Timeout | Marks dose as delayed if not taken within time window |

---

## 🔩 Hardware Components

| Component | Quantity |
|---|---|
| ESP32 Microcontroller | 1 |
| DS3231 RTC Module | 1 |
| 16×2 I2C LCD Display | 1 |
| Servo Motors | 3 |
| IR Sensor | 1 |
| Active Buzzer | 1 |
| Push Button | 1 |
| Breadboard Power Supply (5V) | 1 |
| External Power Source | 1 |
| Jumper Wires & Breadboard | As required |

---

## ⚙️ Working Principle

```
1. RTC Module tracks real-time clock continuously
2. At scheduled time, ESP32 triggers the dispensing sequence
3. Main servo aligns to the correct pill compartment
4. Selected compartment servo rotates to drop the pill
5. Buzzer alert activates
6. LCD displays reminder message ("!!! TAKE PILL !!!")
7. IR sensor detects pill pickup
8. System confirms intake and resets
9. If not taken within timeout → marks dose as delayed
```

---

## 🏗️ Project Architecture

```
┌─────────────┐
│  DS3231 RTC │ ──── Real-time clock signal
└──────┬──────┘
       │
       ▼
┌─────────────┐        ┌─────────────────┐
│    ESP32    │ ──────▶│  Servo Motors   │ (Compartment alignment & drop)
│ (Main MCU)  │        └─────────────────┘
└──────┬──────┘
       │
       ├──────────────▶ 16×2 LCD Display  (Status & Clock)
       │
       ├──────────────▶ Active Buzzer      (Audible reminder)
       │
       └──────────────▶ IR Sensor          (Pill pickup detection)
```

---

## 🖥️ Sample Serial Output

```
Time: 09:35:00
Aligning...
DROPPING...
!!! TAKE PILL !!!
Pill Taken!
```

---

## 🧑‍💻 Code Highlights

Key functions used in the firmware:

```cpp
dispensePill();       // Triggers servo sequence to drop pill
handlePillAlert();    // Manages buzzer and LCD reminder loop
rtc.now();            // Fetches current date and time from DS3231
servo.write(angle);   // Controls servo motor position
tone(pin, freq);      // Generates buzzer alert sound
digitalRead(IR_PIN);  // Reads IR sensor for pill pickup confirmation
```

---

## 🌍 Applications

- 🏠 Elderly patient care at home
- 🏥 Hospital monitoring systems
- 🩺 Home healthcare setups
- 💊 Chronic disease management
- 👨‍⚕️ Caregiver assistance systems

---

## 🚀 Future Enhancements

- [ ] Wi-Fi based mobile app integration
- [ ] Medicine intake history logging
- [ ] Real-time caregiver notifications
- [ ] Cloud database support
- [ ] IoT dashboard monitoring
- [ ] Voice assistant integration
- [ ] Battery backup system

---

## 💡 Impact

This project addresses a **real-world healthcare challenge** by improving medication adherence and reducing avoidable medical emergencies.

It is not just an embedded systems project — it is a **practical healthcare solution with genuine social impact**, designed to support patients, caregivers, and healthcare providers alike.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

*Built with ❤️ using ESP32 | Embedded Systems | IoT | Healthcare Technology*
