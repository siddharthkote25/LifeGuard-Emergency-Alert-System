# LifeGuard – Wearable Emergency Safety Device

### 🚨 ESP32-Based Emergency Alert, GPS Tracking & Motion Detection System

**LifeGuard – Wearable Emergency Safety Device** is an embedded systems and PCB design project built around the **ESP32 DevKit V1**. The system is designed to provide emergency assistance through manual SOS triggering, GPS-based location tracking, and motion detection.

The design integrates a **NEO-6M GPS module** for location tracking, a **SIM800L GSM module** for emergency communication, and an **MPU6050 accelerometer and gyroscope** for motion detection. A push button provides manual SOS activation, while a buzzer generates audible alerts.

The hardware schematic and PCB layout are designed using **KiCad 9**.

---

## 🔧 Hardware Components

| Component | Purpose |
| --- | --- |
| **ESP32 DevKit V1** | Main microcontroller for system control and processing |
| **NEO-6M GPS Module** | GPS location tracking |
| **SIM800L GSM Module** | GSM-based emergency communication |
| **MPU6050** | Accelerometer and gyroscope for motion detection |
| **Push Button** | Manual SOS emergency trigger |
| **Buzzer** | Audible emergency alerts |
| **NPN Transistor** | Buzzer switching and control |
| **LiPo Battery** | Portable power supply |
| **TPS63031** | DC-DC power regulation |
| **Resistors** | Circuit support and signal interfacing |
| **Pin Headers** | External module and component connections |

---

## ⚙️ How It Works

1. **Motion Detection:** The MPU6050 provides acceleration and gyroscope data for monitoring movement and detecting abnormal motion.
2. **Manual SOS Trigger:** The user can press the SOS push button to initiate an emergency alert.
3. **GPS Location Tracking:** The NEO-6M GPS module provides geographical location coordinates.
4. **Emergency Communication:** The SIM800L GSM module is intended to transmit emergency notifications.
5. **Buzzer Alert:** The buzzer provides an audible indication during emergency conditions.
6. **System Control:** The ESP32 processes sensor inputs and manages the connected modules.
7. **Power Management:** The LiPo battery supplies portable power, with the TPS63031 providing regulated power.

---

## 📐 Schematic Design

The circuit schematic was created using **KiCad 9**, covering the ESP32 DevKit V1, GPS module, GSM module, MPU6050 sensor, buzzer, SOS button and power supply connections.

### LifeGuard Schematic Design

![LifeGuard Schematic Design](./Safety%20(Schematic%20design).png)

### Schematic Design Work

- Schematic capture and circuit connectivity
- ESP32 DevKit V1 integration
- GPS module interfacing
- GSM module interfacing
- MPU6050 sensor connections
- Manual SOS push-button circuit
- NPN transistor-based buzzer driver
- Power supply and ground connections
- Component symbol integration
- Net labelling and schematic organization

---

## 🖥️ PCB Design

The project follows a complete PCB design workflow using **KiCad 9**.

```text
Schematic Capture
       ↓
Symbol & Footprint Assignment
       ↓
PCB Layout
       ↓
Component Placement
       ↓
Track Routing
       ↓
Silkscreen & Board Organization
       ↓
3D PCB Visualization
```

### PCB Layout Design

![LifeGuard PCB Layout](./Safety%20(Layout%20Design).png)

### 3D PCB View

![LifeGuard 3D PCB View](./Safety%20(3D%20Viewer).png)

### PCB Design Work

- PCB layout and board organization
- Component placement and footprint assignment
- ESP32 module footprint integration
- GPS and GSM module header placement
- Power and signal routing
- Track routing and connectivity
- Mounting hole placement
- Silkscreen labelling
- PCB 3D visualization

---

## 🧠 Embedded Systems Concepts

- ESP32 microcontroller architecture
- Embedded C programming
- GPIO configuration
- Digital input and output
- UART communication
- I²C communication
- GPS module interfacing
- GSM module interfacing
- MPU6050 sensor interfacing
- Motion and acceleration data processing
- Manual emergency trigger
- Transistor-based buzzer control
- Power supply interfacing

---

## 🛠️ Tools & Technologies

**PCB Design**
- KiCad 9
- Schematic Capture
- PCB Layout
- Footprint Assignment
- 3D Viewer

**Embedded Development**
- ESP32
- Embedded C
- UART
- I²C
- GPS and GSM interfacing
- Wokwi Simulation

**Version Control**
- Git
- GitHub

---

## 📂 Repository Contents

```text
LifeGuard-Emergency-Alert-System/
│
├── Wearable Emergency (Safety device).kicad_sch
├── Wearable Emergency (Safety device).kicad_pcb
├── Wearable Emergency (Safety device).kicad_pro
│
├── Safety (Schematic design).png
├── Safety (Layout Design).png
├── Safety (3D Viewer).png
│
├── sym-lib-table
├── .gitignore
│
└── README.md
```

---

## 🎯 Skills Demonstrated

`Embedded Systems` `ESP32` `Embedded C`

`GPS Interfacing` `GSM Communication` `UART`

`MPU6050` `I²C Communication` `GPIO`

`KiCad 9` `Schematic Capture` `PCB Layout`

`Component Placement` `PCB Routing` `3D Visualization`

`Git` `GitHub`

---

## 👨‍💻 Author

**Siddharth Kote**

[GitHub](https://github.com/siddharthkote25) · [Portfolio](https://siddharth-kote-pcb.vercel.app/)

---

*Personal Embedded Systems & PCB Design Project*
