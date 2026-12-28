# Privacy Policy — DX-Car Launcher (`com.dxcar.launcher`)

**Effective Date**: 2026-12-28  
**Developer**: DX-Car Launcher (`https://github.com/dx9901mk5/DX-Car-Launcher`)  
**Contact**: https://github.com/dx9901mk5/DX-Car-Launcher/issues, or the developer email shown on the app's Google Play page

DX-Car Launcher is a dual-role Android Car Head Unit / AI Box launcher and Smartphone Companion app. We do not sell or rent your personal data and do not send it to advertising services. The features that send data off your device are listed in Section 2.

## 1. Permissions & How Data Is Used On-Device

- **Installed Applications (`QUERY_ALL_PACKAGES`)**: Used strictly on-device to display your installed navigation, media, and utility apps in the Car Launcher App Drawer, Recent Dock, and Split-Screen selector.
- **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE`)**: Used only when explicitly enabled by the user to provide floating Dock navigation (Home, Back, Recents), split-screen window automation, 3D map tilt/zoom single-finger assist, and remote touchpad pointer actions from your paired smartphone. If you turn on "Dock over the Map While Navigating", it also takes pictures of the Google Maps window while Google Maps is navigating, to show its turn, lane and arrival cards beside the Dock. If you use "Car's Own Android Auto" with "YouTube over AA", it also takes a picture of the car's Android Auto window every few seconds, only to find where its media card is. All these pictures stay in memory on the device, are replaced within moments and are never stored or sent. No keystrokes, passwords, or private screen text are logged or transmitted externally.
- **Notification Listener (`BIND_NOTIFICATION_LISTENER_SERVICE`)**: Used on-device to mirror selected messaging notifications (such as LINE, Messenger, SMS) from your paired phone to your car screen over local Bluetooth/Wi-Fi, display media playback controls, show the music playing on your phone in Android Auto when that feature is on, and read Google Maps turn-by-turn navigation alerts.
- **Phone & Call Permissions (`READ_PHONE_STATE`, `ANSWER_PHONE_CALLS`, `CALL_PHONE`, `READ_CONTACTS`)**: Used exclusively to display incoming caller ID on the car head unit banner, look up the name and photo of the contact in the current call or message, find the number of a contact you ask to call, place calls you request by voice or from the car, and allow hands-free Answer / Decline actions while driving. On smartphones, the optional Call Screening role is used only to read the incoming number for that banner; calls are never blocked.
- **Location (`ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`)**: Used on-device to center the built-in map, display live vehicle speed, calculate sunrise/sunset for auto Day/Night mode, fetch local weather, and search for places and routes (see Section 2 for what is sent to online services).
- **Bluetooth & Wi-Fi (`BLUETOOTH_CONNECT`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`)**: Used to connect your Smartphone Companion directly to your Car AI Box over local Bluetooth SPP / Wi-Fi Hotspot without external cloud relays.
- **Microphone (`RECORD_AUDIO`)**: Used only when you tap voice navigation or voice reply. The speech service of your device (usually Google) turns your speech into text. The permission also covers sending the sound your phone plays to your own car over Wi-Fi, if you turn that on; this sound goes only to the car and is not stored.
- **Google Play Billing (`BILLING`)**: Used to manage the 7-day full-feature trial and the optional one-time lifetime unlock purchase via Google Play Store.

## 2. Online Services That Receive Data

The developer does not operate any server of its own. Apart from the trial record described below, which is kept in the developer's Google Firebase database, and bug reports you choose to email, the developer receives none of your data. Some features send requests directly from your device to third-party services, which also see your IP address and process requests under their own privacy policies:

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
| Voice navigation and voice reply | The speech service of your device (usually Google) | Your speech, while you are dictating |
| Bug report, only when you send it yourself | The developer, through your own email app | A log of technical events (connections, Bluetooth, call audio, dropped frames) with the device model and versions. It holds no contact names, phone numbers, message text or places; you can read it before sending. Your email address is visible to the developer, as with any email |
| Trial start record, unless the app is already purchased | Google Firebase (Cloud Firestore, stored in Taiwan) | A one-way code (SHA-256) made from the app-specific device ID that Android gives this app (Android ID), and the time the 7-day trial, or the separate Plan B trial, began. Used only so that installing the app again does not start a new trial; not used for ads or tracking. The ID itself, your name, account or location are not sent |
| Update check (non-Play builds and the separate Root Helper app only) | GitHub | Version check requests |

Except for the trial start record, online services are contacted only when the related feature is used.

## 3. Data Storage & Security
All preferences, custom shortcuts, and offline map tiles are stored locally on your device. No personal messages, call logs, or location histories are stored on developer servers. Messages, call information and images shared between your phone and car travel directly over your own Bluetooth or local Wi-Fi connection. A settings backup is a file you choose to save or upload yourself; it may contain saved addresses and, in some app versions, your Gemini API key, so keep it private.

If backup is turned on in your Android settings, Android may also save the app's settings, including saved addresses and a Gemini API key you entered, to your own Google account and restore them when you install the app again. The developer has no access to that backup.

The trial start record is kept while the app is offered. It holds nothing that tells us who you are, so we cannot look it up by name or email address.

## 4. Contact
For questions or privacy requests, please open an issue at https://github.com/dx9901mk5/DX-Car-Launcher, or write to the developer email shown on the app's Google Play page.
