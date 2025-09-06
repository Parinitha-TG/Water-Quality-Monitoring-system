# 💧 Water Quality Monitoring System (ESP32 + LCD)

This project is a **Water Quality Monitoring System** built using an **ESP32**, **pH sensor**, **TDS sensor**, and **DS18B20 temperature sensor**.  
The system measures **temperature, pH, and TDS (Total Dissolved Solids)** in water and displays the readings on a **16x2 I2C LCD display**.

---

## 📷 Project Overview

- **Controller**: ESP32  
- **Sensors**:
  - DS18B20 (Water temperature)
  - Analog pH Sensor
  - Analog TDS Sensor
- **Display**: 16x2 I2C LCD  
- **Output**:  
  - Sensor readings printed on **Serial Monitor**  
  - Live values shown on **LCD**  

---
# 🔧 Hardware Requirements

This project requires the following hardware components:

- **ESP32 Development Board** (main controller)  
- **DS18B20 Temperature Sensor** (with waterproof probe)  
- **Analog pH Sensor Module**  
- **Analog TDS (Total Dissolved Solids) Sensor Module**  
- **16x2 LCD Display with I2C Module** (to show readings)  
- **4.7kΩ Resistor** (pull-up for DS18B20 data pin)  
- **Breadboard & Jumper Wires** (for connections)  
- **USB Cable (Micro USB)** (for programming ESP32 & power)  
- **External 5V Power Supply (optional)** if powering sensors separately  

---
## ⚙️ Features

- 🌡️ Real-time temperature monitoring  
- 🧪 pH level measurement  
- 💧 TDS (water purity) calculation in ppm  
- 📟 Display values on LCD (offline, no internet required)  
- 🖥️ Debug readings via Serial Monitor  

---

## 🔌 Circuit Connections

### ESP32 ↔️ LCD (I2C)
- **VCC → 3.3V (or 5V)**  
- **GND → GND**  
- **SDA → GPIO 21**  
- **SCL → GPIO 22**  

### ESP32 ↔️ DS18B20
- **VCC → 3.3V**  
- **GND → GND**  
- **DATA → GPIO 4** (with 4.7kΩ pull-up to VCC)  

### ESP32 ↔️ pH Sensor
- **Analog Out → GPIO 34**  

### ESP32 ↔️ TDS Sensor
- **Analog Out → GPIO 35**

---
<img width="1930" height="1088" alt="image" src="https://github.com/user-attachments/assets/d9f7c5aa-5c0b-484a-a9f8-f7101d16c2dc" />

## 📝 Code

The main Arduino sketch reads all sensors and updates:
- LCD with:
  - Line 1 → Temperature & pH  
  - Line 2 → TDS value  
- Serial Monitor with formatted output:  
## 📦 Libraries Required

Make sure you install the following libraries in Arduino IDE (Library Manager):

- `LiquidCrystal_I2C` (for LCD)  
- `OneWire` (for DS18B20)  
- `DallasTemperature` (for DS18B20)  

---

## 🛠️ Setup Instructions

1. Connect all components as per circuit diagram.  
2. Install required libraries in Arduino IDE.  
3. Upload the code to ESP32.  
4. Open Serial Monitor (baud: **115200**) to view readings.  
5. Check the LCD display for live values.  

---

## 📊 Sample Output

### Serial Monitor
Temp: 26.4 °C | pH: 6.8 | TDS: 420 ppm
Temp: 26.5 °C | pH: 6.9 | TDS: 415 ppm

### LCD
T:26.4C pH:6.8
TDS:420ppm

# 📌 Notes

- Calibrate your **pH sensor** with standard buffer solutions.  
- Calibrate **TDS sensor** with known reference water samples.  
- Adjust the formulas in code if readings deviate.  
- LCD I2C address may be `0x27` or `0x3F` (modify in code if display is blank).  

---

## 📜 License

This project is open-source under the MIT License.  
Feel free to use, modify, and share.

---

## 👨‍💻 Author

Parinitha T G

