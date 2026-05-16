# digital_twin
# Digital Twin Technology For Smart Agriculture

Multilingual smart farming system using **Digital Twin Technology**, **IoT Sensors**, and **Weather Forecast Analysis**
for real-time crop monitoring, irrigation guidance, climate alerts, and harvest support.

The system creates a virtual representation of the farm using crop details, soil conditions,
weather information, and sensor data to help farmers make informed farming decisions.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Flask + Python |
| Frontend | HTML, CSS, JavaScript, Jinja2 |
| Database | MySQL |
| IoT Devices | Arduino UNO |
| Sensors | Soil Moisture Sensor, Temperature Sensor, Humidity Sensor |
| API | OpenWeather API |
| Voice Support | Speech Recognition & Text-to-Speech |
| Programming Language | Python |

---

## Project Structure

```text
digital_twin/
├── app.py                  ← Main Flask application
├── db.py                   ← MySQL database operations
├── decision.py             ← Irrigation and farming decision logic
├── twin.py                 ← Digital twin farm simulation
├── weather.py              ← Weather API integration
├── templates/
│   ├── index.html          ← Language selection and farmer input page
│   ├── dashboard.html      ← Farm dashboard and digital twin overview
│   └── notification.html   ← Alerts and notifications page
```

---

## Features

| Feature | Description |
|---------|-------------|
| 🌱 Crop Monitoring | Monitor crop and farm conditions |
| 💧 Soil Moisture Prediction | Predict soil moisture using weather and soil data |
| 🚿 Smart Irrigation Guidance | Recommend irrigation timing and methods |
| 🌦️ Climate Alerts | Generate rainfall and temperature alerts |
| 🌾 Harvest Guidance | Predict suitable harvesting time |
| 🌐 Multilingual Support | English and Kannada language support |
| 🔊 Voice Assistance | Voice input and voice output support |
| 📊 Digital Twin Dashboard | Virtual representation of farm conditions |

---

## Input Parameters

| Input | Description |
|-------|-------------|
| 🌱 Crop Type | Crop selected for monitoring |
| 🌍 Soil Type | Soil used for moisture prediction |
| 📅 Sowing Date | Used for harvest guidance |
| 📍 Location | Used for weather analysis |
| 🌡️ Temperature | Real-time weather monitoring |
| 💧 Soil Moisture | Irrigation analysis |
| ☁️ Humidity | Climate monitoring |

---

## Setup

### 1. Clone / open in VS Code

```bash
git clone https://github.com/Ruchitha0095/digital_twin.git
cd digital_twin
```

### 2. Create virtual environment

```bash
python -m venv venv

# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate
```

### 3. Install required libraries

```bash
pip install flask mysql-connector-python requests SpeechRecognition pyttsx3
```

> **Note:** Install all required Python libraries before running the application.

### 4. Add OpenWeather API Key

Open `weather.py` and add your OpenWeather API key:

```python
API_KEY = "your_openweather_api_key"
```

Get free API key at:
https://openweathermap.org/api

### 5. Configure MySQL Database

Create a MySQL database:

```sql
CREATE DATABASE digital_twin_agriculture;
```

Update database configuration in `db.py`.

### 6. Run the application

```bash
python app.py
```

Application runs at:

```text
http://127.0.0.1:5000
```

---

## Usage

1. Open the application in browser
2. Select preferred language (English / Kannada)
3. Enter:
   - Crop type
   - Soil type
   - Sowing date
   - Location
4. System retrieves weather and sensor data
5. Digital twin dashboard is generated
6. View:
   - Soil moisture status
   - Crop condition
   - Irrigation recommendation
   - Irrigation method
   - Harvest guidance
   - Climate alerts
7. Follow recommendations for better farming decisions

---

## System Workflow

1. Farmer enters crop type, soil type, sowing date, and location
2. Soil moisture, temperature, and humidity sensors collect farm data
3. Arduino UNO transmits sensor values to the system
4. Weather forecast data is fetched using OpenWeather API
5. Sensor and weather data are stored in MySQL database
6. Digital twin model of the farm is created
7. System continuously analyzes farm conditions
8. Irrigation recommendations are generated
9. Climate alerts are provided for weather changes
10. Harvest guidance is generated using crop duration and weather conditions
11. Notifications and voice assistance are provided in selected language

---

## Modules

| Module | Description |
|--------|-------------|
| IoT Monitoring Module | Collects soil moisture, temperature, and humidity data |
| Digital Twin Module | Creates virtual representation of farm conditions |
| Smart Irrigation Module | Suggests irrigation timing and irrigation methods |
| Climate Alert Module | Generates rainfall and temperature alerts |
| Farming Activity Module | Supports fertilizer and pesticide management |
| Harvest Support Module | Predicts suitable harvesting time |
| Notification & User Interface Module | Provides alerts, notifications, and multilingual support |

---

## Irrigation Recommendations

| Crop | Recommended Irrigation Method |
|------|-------------------------------|
| Cotton | Drip Irrigation System |
| Wheat | Sprinkler Irrigation System |

---

## Hardware Requirements

### Client Side
- Smartphone / Laptop / Computer
- Internet Connection

### IoT Hardware
- Soil Moisture Sensor
- Temperature Sensor
- Humidity Sensor
- Arduino UNO
- WiFi Module
- Power Supply Unit

### Server Side
- Intel Core i3 Processor or above
- 8 GB RAM
- 256 GB SSD
- Stable Internet Connection

---

## Software Requirements

- Python
- Flask
- HTML
- CSS
- JavaScript
- Jinja2
- MySQL
- OpenWeather API
- Speech Recognition Libraries
- Google Chrome / Microsoft Edge / Mozilla Firefox

---

## Output Generated

- Soil Moisture Prediction
- Crop Status
- Irrigation Recommendation
- Irrigation Method Suggestion
- Climate Alerts
- Harvest Guidance
- Digital Twin Dashboard
- Real-Time Notifications

---

## Applications

- Smart Farming
- Precision Agriculture
- Crop Monitoring
- Irrigation Management
- Sustainable Agriculture
- Climate-Based Farming

---

## Advantages

- Improves crop productivity
- Reduces water wastage
- Provides real-time monitoring
- Supports sustainable farming
- Helps farmers make informed decisions
- Supports local language interaction

---

## Future Enhancements

- Real-time IoT sensor integration
- Mobile application support
- AI-based crop disease prediction
- Advanced analytics dashboard
- Automatic irrigation control system

---

## Conclusion

The Digital Twin Technology for Smart Agriculture system provides an intelligent solution for modern farming by combining IoT sensors, weather forecasting, and digital twin technology. The platform continuously monitors farm conditions, generates irrigation guidance, provides climate alerts, and supports harvesting decisions to improve agricultural productivity and sustainable farming practices.

---

## Team

- J Nitya – 3BR23CD032
- K V Ruchitha – 3BR23CD039
- Kalyani – 3BR23CD040
- Keerthi – 3BR23CD044

Guide: Mr.K Bharath Kumar · Dept of CSE(Data Science)
