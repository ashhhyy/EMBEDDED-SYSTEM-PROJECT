# ESP32 Project Idea: Smart Room Monitor

Build a compact “smart room monitor” using an ESP32 Dev Kit that measures temperature, humidity, and ambient light, then publishes readings over Wi‑Fi to a simple web dashboard hosted on the ESP32.

## Why this is useful
- Teaches core embedded skills: sensor I/O, timing, and data processing
- Uses Wi‑Fi + HTTP server on the ESP32
- Demonstrates real‑time monitoring with a browser‑based UI

## Hardware (simple + common)
- ESP32 Dev Kit
- DHT11 or DHT22 (temperature/humidity)
- LDR (light sensor) + 10kΩ resistor
- Breadboard + jumper wires

## Features
- Periodic sensor sampling (e.g., every 2 seconds)
- On‑device web server with a minimal HTML page
- Live JSON endpoint (e.g., `/api/readings`)
- Optional Wi‑Fi AP fallback if no router is available

## Suggested milestones
1. Read DHT sensor values reliably
2. Read light level via ADC
3. Serve a static HTML page from the ESP32
4. Add a JSON API endpoint for live data
5. Update the page via JavaScript `fetch()` every few seconds

## Stretch goals
- Add alerts when temperature or light exceeds a threshold
- Store min/max values since boot
- Add a simple OLED display for local status

