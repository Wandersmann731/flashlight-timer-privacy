---
title: Datenschutzerklärung / Privacy Policy – Flashlight Timer
---

# Datenschutzerklärung / Privacy Policy – Flashlight Timer

**Stand:** Oktober 2026

---

## 🇩🇪 Datenschutzerklärung (Deutsch)

Der Schutz Ihrer persönlichen Daten ist uns ein wichtiges Anliegen. Diese Datenschutzerklärung klärt Sie über die Art, den Umfang und den Zweck der Erhebung und Verwendung von Daten bei der Nutzung der mobilen Anwendung **Flashlight Timer** auf.

### 1. Grundsatz: Keine Erhebung personenbezogener Daten
Die App **Flashlight Timer** erhebt, speichert, verarbeitet oder überträgt **keinerlei personenbezogene Daten** (wie Name, E-Mail-Adresse, Standortdaten, IP-Adresse oder Geräte-IDs). 

Die App benötigt und besitzt **keinen Internetzugriff** (`android.permission.INTERNET` ist nicht vergeben). Die Anwendung funktioniert zu 100 % lokal und offline auf Ihrem Endgerät.

---

### 2. Berechtigungen und deren Verwendungszweck

Zur Erfüllung ihrer Funktionen benötigt die App ausgewählte technische Berechtigungen auf Ihrem Android-Gerät:

* **Kamera (`android.permission.CAMERA`)**  
  * **Zweck:** Diese Berechtigung ist vom Android-Betriebssystem zwingend vorgeschrieben, um den LED-Blitz (die Taschenlampe) Ihres Geräts über die Android-Kamera-Schnittstelle (`CameraManager.setTorchMode`) an- und auszuschalten.
  * **Wichtig:** Es werden zu keinem Zeitpunkt Fotos, Videos oder Bilddaten aufgenommen, verarbeitet oder zwischengespeichert. Die Kamera-Optik selbst wird nicht verwendet.
* **Benachrichtigungen (`android.permission.POST_NOTIFICATIONS`)**  
  * **Zweck:** Ab Android 13 erforderlich, um den laufenden Countdown-Timer und Schnellaktionen (z. B. Ausschalten, Zeit verlängern) in der Benachrichtigungsleiste sowie auf dem Sperrbildschirm anzuzeigen.
* **Ruhezustand deaktivieren (`android.permission.WAKE_LOCK`)**  
  * **Zweck:** Stellt sicher, dass der Prozessor während eines aktiven Timers nicht in den Tiefschlaf wechselt, sodass die Taschenlampe auch bei ausgeschaltetem/gesperrtem Bildschirm exakt nach Ablauf der gewünschten Zeit abgeschaltet wird.
* **Vibrationsalarm (`android.permission.VIBRATE`)**  
  * **Zweck:** Erzeugt haptisches Feedback beim Betätigen von Schaltern und signalisiert kurz das automatische Abschalten bei Ablauf des Timers.
* **Vordergrunddienst (`android.permission.FOREGROUND_SERVICE`)**  
  * **Zweck:** Ermöglicht den zuverlässigen Betrieb des Abschalttimers und der Benachrichtigungsanzeige im Hintergrund.

---

### 3. Lokale Speicherung von Einstellungen
Die App speichert ausschließlich technische Präferenzen lokal auf Ihrem Gerät (mittels `SharedPreferences`):
* Gewählte Sprache (Deutsch / Englisch / System)
* Erscheinungsbild (Dunkelmodus / AMOLED / Hell / System)
* Zuletzt gewählte Timer-Minuten
* Ein-/Ausschaltzustand der Vibration
* Ausblendung von Hinweisdialogen („Nicht mehr anzeigen“)

Diese Einstellungen verbleiben ausschließlich auf Ihrem Gerät und werden beim Deinstallieren der App durch das Betriebssystem automatisch vollständig gelöscht.

---

### 4. Keine Weitergabe an Dritte & Keine Tracking-Dienste
* Es sind **keine Werbenetzwerke** (wie Google AdMob) integriert.
* Es sind **keine Analysedienste oder Tracker** (wie Google Analytics, Firebase Analytics, Crashlytics o. Ä.) eingebunden.
* Es findet **keine Weitergabe von Daten an Dritte** statt.

---

### 5. Rechte der betroffenen Personen
Da durch die Nutzung der App keine personenbezogenen Daten erhoben oder gespeichert werden, liegen keine Daten vor, die eingesehen, berichtigt oder gelöscht werden könnten.

---

### 6. Kontakt & Verantwortlicher
Bei Fragen zu dieser Datenschutzerklärung oder zur App wenden Sie sich bitte an:

* **E-Mail:** haukelauth@googlemail.com
* **Verantwortlicher:** Hauke Lauth

---
---

## 🇬🇧 Privacy Policy (English)

**Last updated:** October 2026

### 1. Overview
The **Flashlight Timer** app is designed with privacy by default. We do **not collect, store, process, or transmit any personal data** (such as names, emails, location data, IP addresses, or advertising identifiers).

The app does **not request internet permission** (`android.permission.INTERNET`). The entire application operates 100% locally and offline on your device.

---

### 2. Device Permissions and Usage

The app requires specific technical Android permissions solely to operate its features:

* **Camera (`android.permission.CAMERA`)**  
  * **Purpose:** Required by the Android operating system to control the device's LED flash unit (torch) via the `CameraManager` API.
  * **Note:** The camera sensor is never used to capture, record, store, or stream photos or videos.
* **Notifications (`android.permission.POST_NOTIFICATIONS`)**  
  * **Purpose:** Required on Android 13+ to display the ongoing timer countdown and quick action buttons (Turn Off, +5 min, +15 min) in the status bar and on the lockscreen.
* **Prevent phone from sleeping (`android.permission.WAKE_LOCK`)**  
  * **Purpose:** Keeps the CPU active while the timer is running so the flashlight turns off reliably at the scheduled time even when the screen is locked.
* **Vibration (`android.permission.VIBRATE`)**  
  * **Purpose:** Provides subtle haptic feedback for user interactions and signals when the timer completes.
* **Foreground Service (`android.permission.FOREGROUND_SERVICE`)**  
  * **Purpose:** Ensures continuous background timer execution and persistent lockscreen control.

---

### 3. Local Storage of App Preferences
The app stores only non-personal configuration preferences locally on your device (via Android `SharedPreferences`):
* Selected language (German / English / System)
* Display theme (Dark / AMOLED / Light / System)
* Last used timer duration
* Vibration toggle state
* Dismissed dialog preferences ("Don't show again")

This data never leaves your device and is automatically removed when you uninstall the app.

---

### 4. Third-Party Services and Analytics
* **No advertising SDKs:** No ads, banners, or advertising tracking.
* **No analytics or tracking:** No third-party telemetry, crash reporting, or user profiling.
* **No data sharing:** No data is shared with or sold to third parties.

---

### 5. Contact
If you have questions regarding this Privacy Policy, please contact:

* **Email:** haukelauth@googlemail.com
* **Developer/Entity:** Hauke Lauth
