# Qibla Direction Finder

A simple, offline-friendly Qibla direction finder — uses your device's location and compass to point toward the Kaaba in Makkah.

## Features
- Calculates the great-circle bearing to the Kaaba (21.4225°N, 39.8262°E) from your current location
- Shows the distance to the Kaaba
- On mobile devices with a compass sensor, the needle rotates live as you turn — just line up the Kaaba icon with "up"
- On desktop/devices without a compass, shows the static bearing from true North so you can use a physical compass instead

## Notes
- Requires location permission (prompted automatically on load)
- On iOS, tap "Enable Compass" to grant motion/orientation access (required by Safari for privacy)
- No build tools, no dependencies — a single static HTML file, ready for GitHub Pages as-is

> This is a geometric calculation aid, not a substitute for verified local Qibla markers where available (e.g. at a masjid).

## By
Abdulsamad Murtala Haruna — Kano, Nigeria
