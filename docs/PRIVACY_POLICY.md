# Privacy Policy — DX-Car Launcher (`com.dxcar.launcher`)

**Effective Date**: 2026-11-29  
**Developer**: DX-Car Launcher (`https://github.com/dx9901mk5/DX-Car-Launcher`)  
**Contact**: `122500891+dx9901mk5@users.noreply.github.com`

DX-Car Launcher is a dual-role Android Car Head Unit / AI Box launcher and Smartphone Companion app. We respect your privacy and do not sell, rent, or upload your personal data to any third-party advertising servers.

## 1. Permissions & How Data Is Used On-Device

- **Installed Applications (`QUERY_ALL_PACKAGES`)**: Used strictly on-device to display your installed navigation, media, and utility apps in the Car Launcher App Drawer, Recent Dock, and Split-Screen selector.
- **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`)**: Used only when explicitly enabled by the user to provide floating Dock navigation (Home, Back, Recents), split-screen window automation, 3D map tilt/zoom single-finger assist, and remote touchpad pointer actions from your paired smartphone. If you turn on "Dock over the Map While Navigating", it also takes pictures of the Google Maps window while Google Maps is navigating, to show its turn, lane and arrival cards beside the Dock. If you use "Car's Own Android Auto" with "YouTube over AA", it also takes a picture of the car's Android Auto window every few seconds, only to find where its media card is. All these pictures stay in memory on the device, are replaced within moments and are never stored or sent. No keystrokes, passwords, or private screen text are logged or transmitted externally.
- **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`)**: Used on-device to mirror selected messaging notifications (such as LINE, Messenger, SMS) from your paired phone to your car screen over local Bluetooth/Wi-Fi, display media playback controls, and read Google Maps turn-by-turn navigation alerts.
- **Phone & Call Permissions (`READ_PHONE_STATE`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `READ_CONTACTS`)**: Used exclusively to display incoming caller ID on the car head unit banner, look up contact names, place calls you request by voice or from the car, and allow hands-free Answer / Decline actions while driving. On smartphones, the optional Call Screening role is used only to read the incoming number for that banner; calls are never blocked.
- **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)**: Used on-device to center the built-in map, display live vehicle speed, calculate sunrise/sunset for auto Day/Night mode, fetch local weather, and search for places and routes (see Section 2 for what is sent to online services).
- **Bluetooth & Wi-Fi (`BLUETOOTH_CONNECT`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`)**: Used to connect your Smartphone Companion directly to your Car AI Box over local Bluetooth SPP / Wi-Fi Hotspot without external cloud relays.
- **Microphone (`RECORD_AUDIO`)**: Used only when you tap voice navigation or voice reply.
- **Google Play Billing (`BILLING`)**: Used to manage the 7-day full-feature trial and the optional one-time lifetime unlock purchase via Google Play Store.

## 2. Online Services That Receive Data

The developer does not operate any server that receives your data. Some features send requests directly from your device to third-party services, which also see your IP address and process requests under their own privacy policies:

| Feature | Service | Data sent |
| :--- | :--- | :--- |
| Map display and offline map download | Google map tile servers, OpenFreeMap | The map areas being viewed or downloaded |
| Address / place search | Android Geocoder (typically Google), ArcGIS World Geocoding (Esri), Nominatim (OpenStreetMap), Photon (Komoot) | Your search text or shared address, and your current location or a search area around it |
| Route planning | OSRM public server | Start and destination coordinates |
| Weather and place name | Open-Meteo, BigDataCloud, Android Geocoder | Your coordinates |
| Shared map links | Google Maps short-link service | The link you shared |
| Embedded YouTube player | YouTube (Google) | Normal web player traffic, including what you watch or search |
| Optional Gemini features, only if you enter your own Gemini API key | Google Gemini API | Spoken commands (as text) or text you share to the app, your current coordinates, and for voice navigation your saved Home and Work addresses |
| The phone's network for the car during wireless Android Auto (can be turned off on the phone) | The sites the car's apps use, through your phone's mobile data | Encrypted (HTTPS) connections of the YouTube page in DX-Car, or, with the separate Root Helper app, of the car's apps. Your phone passes them on; DX-Car cannot read their content and keeps no record of them |
| Handoff to the Google Gemini app | Google Gemini app on your device | The text or image you chose to share |
| Update check (non-Play builds and the separate Root Helper app only) | GitHub | Version check requests |

Online services are contacted only when the related feature is used.

## 3. Data Storage & Security
All preferences, custom shortcuts, and offline map tiles are stored locally on your device. No personal messages, call logs, or location histories are stored on developer servers. Messages, call information and images shared between your phone and car travel directly over your own Bluetooth or local Wi-Fi connection. A settings backup is a file you choose to save or upload yourself; it may contain saved addresses and, in some app versions, your Gemini API key, so keep it private.

## 4. Contact
For questions or privacy requests, please open an issue at https://github.com/dx9901mk5/DX-Car-Launcher or email `122500891+dx9901mk5@users.noreply.github.com`.
