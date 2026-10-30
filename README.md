# HybridCoach

An iPhone app for hybrid drivers (built and tuned on a RAV4 Hybrid) that reads live engine data from a Bluetooth OBD-II adapter and coaches you toward better MPG and more EV-mode driving, in real time and after each trip.

## What it does

- Live dashboard: instant MPG, efficiency score, EV-mode indicator, RPM and load gauges
- Real-time coaching tips (RPM, acceleration, speed, warm-up, EV mode, braking, climate) with cooldowns so they don't nag
- Trip recording with charts, a map of where you lost efficiency, and lifetime stats
- Route history and comparison, plus planned-route analysis before you leave
- EV-mode goals, a trouble-code (DTC) reader, and a protocol console for debugging adapters
- CarPlay dashboard with score, MPG, EV status and the current tip

## Tech

- Swift, SwiftUI, Observation, Swift Charts (iOS 17+)
- CoreBluetooth: async OBD-II command layer for ELM327-style BLE adapters, including a clone adapter with nonstandard AT-command quirks
- MapKit and CoreLocation for trip maps and route planning
- CarPlay (CPInformationTemplate)
- Background Bluetooth and location for full-trip recording

## Running it

Open `HybridCoach/HybridCoach.xcodeproj` in Xcode, build to a real iPhone (Bluetooth doesn't work in the Simulator), and pair a BLE OBD-II adapter.
