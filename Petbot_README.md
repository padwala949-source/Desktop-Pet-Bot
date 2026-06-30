# Petbot 🤖

A tiny **ESP32-powered quadruped desktop robot** with a personality. It walks on four servo-driven legs, displays expressive **RoboEyes** on an OLED screen, and features an **Info Screen** that shows the current time, live weather, and Wi-Fi status. The robot can be controlled using **Bluetooth LE** or the Arduino Serial Monitor with simple text commands.

| Assembled Robot | 3D Printed Parts |
|---|---|
| ![Petbot](robot-assembled.png) | ![3D Parts](printed-parts.png) |

---

# Features

- 🦿 **4-Servo Walking Robot**
  - Walk Forward
  - Walk Backward
  - Turn Left / Right
  - Spin Left / Right

- 👀 **Animated RoboEyes**
  - Happy
  - Angry
  - Tired
  - Curious
  - Sleep

- 🤸 **Robot Tricks**
  - Push-ups
  - Swing Dance
  - Gallop
  - Sit
  - Stand
  - Rest Mode

- 🕒 **Information Screen**
  - Real-Time Clock (NTP)
  - Live Weather (OpenWeatherMap)
  - Wi-Fi Connection Status
  - Local IP Address

- 📱 **Bluetooth LE Control**
- 💻 **USB Serial Control**

---

# Hardware

| Component | Description |
|---|---|
| ESP32 DevKit (ESP32-WROOM-32) | Main Controller |
| 4 × SG90 Servo Motors | Leg Movement |
| SH1106 128×64 OLED Display | Robot Eyes & Information Screen |
| External 5V Power Supply | Servo Power |
| 3D Printed Body | Robot Chassis |

---

## Wiring

### OLED Display

```
OLED SDA  -> GPIO 21
OLED SCL  -> GPIO 22
OLED VCC  -> 3.3V
OLED GND  -> GND
```

### Servo Connections

```
Front Left Servo   -> GPIO 13
Front Right Servo  -> GPIO 14
Rear Left Servo    -> GPIO 27
Rear Right Servo   -> GPIO 26

Servo VCC -> External 5V
Servo GND -> Common GND with ESP32
```

> **Important:** Do not power the servos directly from the ESP32. Always use a separate regulated 5V supply and connect the grounds together.

---

# Software Setup

## 1. Install Arduino IDE

Download Arduino IDE 2.x

Install the **ESP32 by Espressif Systems** board package from Boards Manager.

Select

```
Tools → Board

ESP32 Dev Module
```

---

## 2. Install Required Libraries

Install these libraries using Library Manager.

- ESP32Servo
- ArduinoJson (v7 or newer)
- Adafruit GFX
- Adafruit SH110X
- FluxGarage RoboEyes

The following libraries are included with the ESP32 board package.

- WiFi
- HTTPClient
- Wire
- BLE
- time

---

## 3. Configure Wi-Fi

Edit the following in **Petbot.ino**

```cpp
#define WIFI_SSID "YOUR_WIFI_NAME"
#define WIFI_PASSWORD "YOUR_WIFI_PASSWORD"

#define WEATHER_API_KEY "YOUR_OPENWEATHERMAP_API_KEY"
#define WEATHER_CITY "Hyderabad,IN"
```

Replace them with your Wi-Fi credentials and OpenWeatherMap API key.

---

## 4. Upload

1. Connect ESP32 using USB.
2. Select the correct COM Port.
3. Click Upload.
4. Open Serial Monitor at **115200 baud**.

---

# Getting an OpenWeatherMap API Key

1. Visit

https://openweathermap.org/

2. Create a free account.

3. Open

```
My Profile
→ API Keys
```

4. Copy your API key.

5. Paste it into

```cpp
WEATHER_API_KEY
```

6. Set your city.

Example

```cpp
#define WEATHER_CITY "Hyderabad,IN"
```

> New API keys may take a few hours before becoming active.

---

# Bluetooth Control

The robot advertises as

```
Petbot
```

Use any BLE UART application.

Recommended Apps

- nRF Connect
- LightBlue
- Serial Bluetooth Terminal

Connect and simply send the commands below.

---

# Available Commands

| Command | Action |
|---|---|
| WALK | Walk Forward |
| BACK | Walk Backward |
| LEFT | Turn Left |
| RIGHT | Turn Right |
| SL | Spin Left |
| SR | Spin Right |
| STOP | Stop |
| UP | Stand |
| DOWN | Lie Down |
| REST | Rest Mode |
| INFO | Show Information Screen |
| PUSHUPS | Push-up Animation |
| SWING | Swing Dance |
| GALLOP | Gallop |

Commands are **case-insensitive**.

The robot starts in **REST Mode** after power-up.

---

# Information Screen

When the **INFO** command is sent, the OLED displays

```
12:45

☀ 31°C Clear Sky

---------------------

Wi-Fi : Connected

192.168.1.15
```

The weather icon changes automatically for

- ☀ Clear
- ☁ Clouds
- 🌧 Rain
- ⛈ Thunderstorm
- ❄ Snow

---

# Project Structure

```
Petbot/

│── Petbot.ino
│── README.md
│── Images/
│── Documentation/
│── STL Files/
│── Libraries/
```

---

# Customization

You can easily modify

- Walking speed
- Servo offsets
- Walking amplitude
- Robot expressions
- OLED layout
- Weather update interval
- Bluetooth device name

---

# Troubleshooting

| Problem | Solution |
|---|---|
| OLED Blank | Check SDA/SCL wiring and OLED address (0x3C) |
| Wi-Fi Not Connecting | Verify SSID and Password. Use a 2.4GHz network |
| Weather Not Updating | Verify OpenWeatherMap API key |
| BLE Not Visible | Enable Bluetooth and scan again |
| Servo Jitter | Use an external 5V supply with common GND |
| Robot Walks Incorrectly | Check servo orientation and wiring |

---

# Future Improvements

- 🎤 Voice Control
- 📷 ESP32-CAM Face Tracking
- 🚧 Obstacle Avoidance
- 🔋 Battery Monitoring
- 📱 Mobile Application
- 🖐 Gesture Recognition
- 🤖 AI Assistant Integration

---

# License

This project is open source and intended for educational and personal use.

You are free to modify, improve, and share the project with proper attribution.

---

# Credits

- **FluxGarage RoboEyes** – Eye Animation Library
- **OpenWeatherMap** – Live Weather Data
- **Espressif Systems** – ESP32 Development Platform
