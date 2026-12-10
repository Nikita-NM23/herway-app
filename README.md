# HerWay app

Web app for the HerWay SOS button (ESP32-C3, Bluetooth Low Energy).

**Open it:** https://nikita-nm23.github.io/herway-app/

- Works in **Chrome on Android** and **Chrome or Edge on a computer**.
- **iPhone/iPad are not supported**: Apple does not let websites use Bluetooth.

What it does: connects to the `HerWay-Demo` device, shows a big SOS with an alarm and vibration when the button is held, sends the confirmation (`ACK <id>`) with one tap, and opens a ready-made SMS or WhatsApp message to your emergency contacts. Contacts are stored only in your browser.

Everything is in one file: `index.html`.
