# SafeTrack — Smart Tourist Safety Monitoring

Standalone single-file HTML web application for real-time tourist safety monitoring, geo-fencing alerts, GPS tracking, Telegram Bot API notifications, Google Maps visualization, and SQLite/MySQL-compatible SQL export.

## Features
- **Interactive Map & Location Visualization**: Leaflet/OpenStreetMap map with Safe, Caution, and Restricted zones, offline canvas fallback, direct Google Maps links, and optional Google Maps API key embed modal.
- **Geo-Fencing Logic**: Real-time Haversine distance calculations, entry/exit/breach detection, and full zone CRUD (add, edit, toggle, delete, click-map-to-place).
- **GPS / Location Services**: Multi-tourist tracking with route trails, simulation mode (`1x / 2x / 4x`), browser Live GPS (`navigator.geolocation`), click-to-move, and instant breach test.
- **Telegram Bot API & SOS**: Configure a Bot Token & Chat ID for live `sendMessage` alerts, or use offline Demo Mode payload previews. Includes SOS panic trigger and Web Audio chimes.
- **Data Storage & Export**: Browser `localStorage` tables (`tourists`, `geofence_zones`, `location_logs`, `alert_logs`) with 1-click `.sql`, `.csv`, and `.json` exports.
- **Python & Tkinter Reference**: Built-in tab mapping the specification table and a copyable starter script (`Python` + `Tkinter` + `Telegram` + `SQLite`).

## Running Locally
Open `index.html` (or `smart_tourist_safety_monitoring.html`) directly in any modern browser.
