# 🌦 Smart Weather Monitoring System

An IoT-based Smart Weather Monitoring System built using ESP8266, DHT11, BMP180, Rain Sensor, and Air Quality Sensor.

The system collects environmental data in real-time and hosts a responsive web dashboard accessible through WiFi.

---

## 🚀 Features

- Real-time Temperature Monitoring
- Humidity Monitoring
- Atmospheric Pressure Monitoring
- Rain Detection
- Air Quality Detection
- Built-in Web Dashboard
- JSON REST API Endpoint
- Dark / Light Theme
- Mobile Responsive UI
- ESP8266 WiFi Access Point Mode

---

## 🛠 Tech Stack

### Hardware

- ESP8266 NodeMCU
- DHT11 Sensor
- BMP180 Pressure Sensor
- Rain Sensor Module
- Air Quality Sensor

### Software

- Arduino IDE
- ESP8266WiFi Library
- DHT Library
- Adafruit BMP180 Library
- HTML
- CSS
- JavaScript

---

## 📊 System Architecture

```text
Sensors
│
├── DHT11
├── BMP180
├── Rain Sensor
└── Air Quality Sensor
        │
        ▼
   ESP8266 NodeMCU
        │
        ▼
  Embedded Web Server
        │
        ▼
 Real-Time Dashboard
```

---

## 📷 Dashboard Preview

### Dark Mode

Insert screenshot here

### Light Mode

Insert screenshot here

---

## 🔌 Pin Configuration

| Sensor | Pin |
|----------|---------|
| DHT11 | D4 (GPIO2) |
| Rain Sensor | D6 (GPIO12) |
| Air Sensor | D5 (GPIO14) |
| BMP180 | I2C |

---

## 📡 API Endpoint

### Get Sensor Data

```http
GET /data
```

Response:

```json
{
  "t": 29.5,
  "h": 65.2,
  "p": 1013.4,
  "a": 1,
  "r": 0
}
```

---

## ⚙ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/Smart-Weather-Monitoring-System.git
```

### Open Arduino IDE

Install libraries:

- ESP8266WiFi
- DHT Sensor Library
- Adafruit BMP085/BMP180

Upload code to NodeMCU.

---

## 🎯 Future Enhancements

- ThingSpeak Integration
- Firebase Database
- Weather Prediction using Machine Learning
- Mobile Application
- Cloud Dashboard
- Historical Data Analytics

---

## 👨‍💻 Author

Pranshu Gupta

- LinkedIn: https://linkedin.com/in/Pranshugupta28
- GitHub: https://github.com/Pranshugupta28
