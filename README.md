# 📡 Sensor Example

A Swift/SwiftUI project demonstrating `CoreMotion` sensor access — reading accelerometer and gyroscope data from the device and displaying it live in a SwiftUI interface.

---

## 🤔 What this is

This project provides a straightforward `CMMotionManager` integration: polling accelerometer and gyroscope updates at a configurable interval and displaying the raw X/Y/Z values in a SwiftUI view. It's a reference starting point for any app that needs to respond to device motion or orientation.

## ✅ Why you'd use it

- **CMMotionManager** — single entry point for all motion sensor data
- **Accelerometer data** — raw gravity + user acceleration per axis
- **Gyroscope data** — rotation rate around X, Y, Z axes
- **OperationQueue updates** — sensor callbacks dispatched on a background queue
- **SwiftUI display** — publishes sensor values into a live-updating view

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/YS4K_GT2_vM)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/SensorExample.git
cd SensorExample
```

### 2. Open in Xcode
- Double-click `SensorExample.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.SensorExample`).

---

## 🛠️ Notes

- Motion sensors require a physical device.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+
- Physical device required

---

📺 [Watch the guide on YouTube](https://youtu.be/YS4K_GT2_vM)
