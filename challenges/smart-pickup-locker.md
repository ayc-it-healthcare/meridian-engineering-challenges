# Meridian Smart Pickup Locker – Firmware, Backend & Staff Dashboard

**Area:** Embedded / IoT · Security

Not every customer wants delivery. Many would rather pick up their order on the way home, often after the pharmacy counter has closed. A smart pickup locker lets a pharmacy place a packed Meridian order in a compartment and give the customer a one-time code to open it. Because these are healthcare purchases, the system must be secure, auditable, and reliable even when the network goes down. Your task is to build a working prototype of the locker controller and the software around it.

## Core Requirements

1. **Locker controller firmware.** On a microcontroller of your choice (ESP32, STM32, RP2040, etc.), control at least two compartments (a solenoid, servo, or LED can stand in for each lock), read door-closed sensors (a switch or button is fine), and accept a code from a keypad or a QR/barcode scan.
2. **Secure codes.** Pickup codes must be single-use, time-limited, and tied to one compartment. Verification must keep working if the locker is offline for a period (for example, with signed codes or a synced code list). Explain your threat model and how your design addresses it.
3. **Backend API.** A backend (Node.js, Python, or similar) where pharmacy staff assign an order to a compartment, the system generates a code and sends it to the customer (a mock notification is fine), and the locker reports events (opened, closed, picked up, door left open).
4. **Staff dashboard.** A web page showing compartment status, orders awaiting pickup, overdue pickups, and a complete audit log of every open and close event.
5. **Failure handling.** Define and implement the behavior for power loss, network loss, a door left open, and repeated wrong codes (lockout).

If you do not have the hardware, you may simulate the controller (for example, in a simulator such as Wokwi), but please explain how your design would run on a real board.

## Stretch Goals (Optional)

- A custom PCB for the controller, designed in KiCad.
- A customer-facing pickup page that shows a QR code.
- Over-the-air firmware updates.
- A second locker unit, showing how the system scales to multiple locations.

## What to Submit

- A GitHub repository containing the firmware, backend, and dashboard, with a README covering setup, a wiring diagram or schematic, the architecture, your security design, and your AI Usage section.
- A 5–7 minute demo video showing an order being assigned, a code being delivered, a successful pickup, and at least one failure scenario.
