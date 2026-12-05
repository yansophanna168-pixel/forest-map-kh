🌲 Forest Map KH — Offline Field Patrol Map (Avenza-Style PWA)

An offline-first Progressive Web App (PWA) designed for forest conservation patrols in Cambodia, featuring dual real-time UTM Zone 48P and WGS84 coordinate readouts, waypoint logging, GPS track recording, area/distance measurement, offline map tile caching, and custom layer overlays (GeoJSON, GPX, KML, and georeferenced PNG/JPG overlays).

Included Files

•	index.html — Complete self-contained application (Map UI, UTM 48P <-> WGS84 math engine, GPS tracker, Offline Canvas fallback, Import/Export tools)
•	manifest.webmanifest — Web App Manifest for iOS/Android Home Screen installation
•	sw.js — Service Worker for offline app shell and batch map tile caching
•	icon.svg — Vector application icon
•	README_KM.md — Khmer user guide
•	README.md — English documentation

Quick Deployment

1.	Upload all files to any static HTTPS host (GitHub Pages, Netlify, Vercel, or Cloudflare Pages).
2.	Open the URL in Safari (iOS) or Chrome (Android) and tap Add to Home Screen.
3.	Tap the 📥 Offline Download button while connected to cache satellite and street tiles for your patrol zone before going offline.