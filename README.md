# Smart Market Stand 🏪

> IoT-based real-time stock tracking system for retail environments.  
> Sakarya University — Computer Engineering   

## Overview

Smart Market Stand is an IoT system that monitors product stock levels in real time using weight sensors. When stock drops below 50%, both the store owner and supplier are automatically notified via the mobile application.

---

## System Architecture

```mermaid
flowchart TD
    A["Load Cell + HX711\nWeight Sensor"] --> B["NodeMCU V1.0\nESP8266"]
    B --> C["16x2 LCD Display\nLocal feedback"]
    B --> D["Firebase Realtime DB\nCloud storage"]
    D --> E["MIT App Inventor 2\nMobile Application"]
    E --> F["User Notification\nLow stock alert"]
```

---

## Hardware Components

| Component | Purpose |
|---|---|
| NodeMCU V1.0 (ESP8266) | Microcontroller + Wi-Fi connectivity |
| Load Cell + HX711 | Weight measurement and ADC conversion |
| 16x2 LCD Display | Local real-time data display |
| Breadboard | Circuit prototyping |

**Total hardware cost: ~411 TL**

---

## Tech Stack

| Layer | Technology |
|---|---|
| Hardware | NodeMCU ESP8266, Load Cell, HX711 |
| Firmware | Arduino IDE |
| Database | Firebase Realtime Database (NoSQL) |
| Mobile App | MIT App Inventor 2 |
| Data Streaming | Firebase Streaming API |

---

## Features

- Real-time weight measurement per product stand
- Automatic stock level calculation
- Low stock alert notifications via mobile app
- Data visualization with charts in the mobile app
- Firebase Streaming API support for scalability

---

## Mobile Application

Built with MIT App Inventor 2, the app connects directly to Firebase Realtime Database and provides:
- Live stock level monitoring per product
- Sales tracking and history
- Push notifications when stock reaches critical levels
- Chart visualization of sold vs. remaining products

---

## Cost

| Component | Price |
|---|---|
| NodeMCU + cables | 120 TL |
| Load Cell + HX711 | 85 TL |
| LCD Display | 61 TL |
| Breadboard | 30 TL |
| Stand | 115 TL |
| **Total** | **411 TL** |

---
