🎧 Earbud AutoPlay

Your music, the moment your earbuds connect.

Earbud AutoPlay is a lightweight Android application that automatically starts your selected music when your designated Bluetooth earbuds connect to your phone.

Configure your preferred music app, choose a song or playlist, set your preferred volume, and let the app handle the rest.

✨ Features

- Automatic Playback – Automatically starts music when your selected Bluetooth earbuds connect.
- Device Selection – Choose a specific paired Bluetooth device to trigger playback.
- Custom Music – Play a specific song, playlist, or search for a track by name and artist.
- Multiple Music Apps – Supports music apps that handle Android's media playback intents, with configurable package names.
- SimpMusic Support – Supports YouTube and YouTube Music links through SimpMusic deep links.
- Volume Control – Optionally set your preferred media volume whenever your earbuds connect.
- Manual Playback Test – Test your configuration without disconnecting your earbuds.
- Enable/Disable Automation – Toggle automatic playback whenever you want.

📱 How It Works

1. The app listens for Bluetooth device connection events.
2. It checks whether the connected device matches your selected earbuds.
3. It waits briefly for the Bluetooth audio connection to stabilize.
4. It applies your configured media volume (if enabled).
5. It opens your selected music app and starts the configured music.
6. It sends a final playback command to ensure playback starts.

🛠️ Tech Stack

Technology| Details
Language| Kotlin
Platform| Android
Build System| Gradle
Android Gradle Plugin| 8.5.2
Kotlin Plugin| 1.9.24
Compile SDK| 34
Minimum SDK| 26 (Android 8.0)
Java Compatibility| Java 17

🚀 Getting Started

Prerequisites

- Android Studio
- Android SDK 34
- JDK 17
- An Android device running Android 8.0 or later

Installation

1. Clone the repository:
   
   git clone https://github.com/prathmay/Earbuds-app.git

2. Navigate to the project directory:
   
   cd Earbuds-app

3. Open the project in Android Studio.

4. Allow Gradle to synchronize and download the required dependencies.

5. Connect your Android device and run the application.

⚙️ Configuration

After installing the application:

1. Open Earbud AutoPlay.
2. Enable automatic playback.
3. Pair your earbuds with your phone.
4. Tap Choose and select your earbuds.
5. Enter your music app's package name.
6. Enter a song name, artist, or music link.
7. Optionally enable automatic volume adjustment and configure your preferred volume.
8. Tap Save.

Music App Configuration

The application uses Android intents to communicate with music players.

The default music app package is:

com.spotify.music

For SimpMusic:

com.maxrave.simpmusic

Other compatible applications can be configured using their Android package names.

Supported Music Input

You can provide:

- A song name and artist.
- A music application URI.
- A supported song or playlist sharing link.

For example:

Blinding Lights The Weeknd

SimpMusic additionally supports YouTube and YouTube Music links, including individual tracks and playlists.

Required Permission

The application requires the Display over other apps permission for its background playback workflow.

Open the Setup section in the application and grant the permission through Android Settings.

Bluetooth access permission is also required on Android 12 and later to identify paired devices.

📂 Project Structure

Earbuds-app/
│
├── app/
│   └── src/
│       └── main/
│           ├── java/com/example/earbudautoplay/
│           │   ├── MainActivity.kt
│           │   ├── EarbudReceiver.kt
│           │   └── Player.kt
│           │
│           └── AndroidManifest.xml
│
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
└── README.md

Core Components

- MainActivity.kt – Handles the application interface, device selection, configuration, and permissions.
- EarbudReceiver.kt – Detects Bluetooth connection events and triggers automatic playback.
- Player.kt – Handles music playback intents, volume adjustment, and media playback commands.
- AndroidManifest.xml – Declares application components, permissions, and supported music applications.

⚠️ Notes

- Your earbuds must be paired with your Android device before selecting them.
- Automatic playback depends on the connected music application's support for Android media intents and background activity launching.
- Some Android manufacturers may impose additional background execution restrictions.
- The selected music application must be installed on your device.
- Display-over-other-apps permission must be granted for the intended background workflow.

👨‍💻 Author

Prathmay

GitHub: "@prathmay" (https://github.com/prathmay)

📄 License

No license has currently been specified for this repository. All rights are reserved by default unless a license is added.
