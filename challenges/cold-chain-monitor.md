# Meridian Cold-Chain Monitor – Embedded Temperature Logging for Deliveries

**Area:** Embedded / IoT

Some products pharmacies deliver must stay within a safe temperature range from the shelf to the customer's door, and a delivery bag left in a hot car can quietly ruin them. Pharmacies need proof that each delivery stayed in range, and an alert while there is still time to act. Your task is to build a low-cost cold-chain monitor that rides in a delivery bag, along with the software that turns its readings into alerts and delivery records.

## Core Requirements

1. **Device firmware.** Using an ESP32 (or an STM32 with a radio module) and a digital temperature sensor over I2C or SPI, sample temperature at a configurable interval, timestamp each reading, and buffer readings locally when there is no connection.
2. **Connectivity.** Upload readings over Wi-Fi (or over BLE to a phone or Raspberry Pi gateway) to a backend using MQTT or HTTPS, with retries, so that no readings are lost or duplicated after the device reconnects.
3. **Delivery binding.** Associate a device with a Meridian delivery (for example, by entering or scanning the order ID at pickup) so that each delivery has a complete temperature history from pickup to drop-off.
4. **Backend and alerts.** A small backend (Python or Node.js), running on a Raspberry Pi or in the cloud, that stores readings, detects excursions (outside the allowed range for longer than a set time), and sends an alert by email, webhook, or dashboard notification.
5. **Dashboard.** A simple web page showing live and historical readings for each delivery, and a pass/fail cold-chain report for each completed delivery.
6. **Power and reliability.** Measure or estimate battery life, use sleep modes to extend it, and document how the device behaves with a low battery, a failed sensor, or a lost connection.

If you do not have the hardware, you may simulate the device (for example, on a Raspberry Pi or in a simulator such as Wokwi), but please explain how your design would run on a real board.

## Stretch Goals (Optional)

- A custom enclosure or PCB design.
- Over-the-air firmware updates.
- GPS location recorded alongside temperature.
- Tamper detection (e.g., the bag being opened before arrival) using an additional sensor.

## What to Submit

- A GitHub repository containing the firmware, backend, and dashboard, with a README covering setup, a wiring diagram, the architecture, and your AI Usage section.
- Sample cold-chain reports for at least three test deliveries, including one with an excursion.
- A 5–7 minute demo video showing the device or simulation, an excursion alert, and a delivery report.
