# Keynex

**OTP-verified smart locker system for contactless hotel check-in.**

Keynex lets hotel guests check in without waiting at the front desk. Guests upload their identity documents on a website, get a time-bound one-time password (OTP) once verified, and use that same OTP at a smart locker in the lobby to collect their room key card. Every locker attempt is logged, giving staff a clear audit trail if a dispute comes up at checkout.

## How it works

1. **Register** — Guest uploads ID documents on the website
2. **Verify** — Documents are approved, a single-use OTP is generated
3. **Check-in** — Guest enters the OTP on the locker's keypad
4. **Match** — The locker (ESP32) checks the OTP against Firebase in real time
5. **Unlock** — On a match, the locker opens and releases the room key card
6. **Log** — Every attempt (success or fail) is recorded for later reference

## Tech stack

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** Firebase Realtime Database
- **Hardware:** ESP32, 4x4 keypad, I2C LCD, relay-driven solenoid locks (prototyped in Wokwi)

## Status

Basic functional prototype — core logic (OTP generation, verification, locker trigger, access logging) is validated end-to-end in simulation. Physical hardware deployment is next.

## Live demo

Website: _add your deployed link here_
