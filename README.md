# Siri-Android 🎙️

**Siri-Inspired Voice Assistant for Android**

Siri-Android is a voice assistant application for Android devices, drawing inspiration from Apple's Siri. It leverages speech-to-text capabilities and on-device logic to execute voice commands seamlessly.

---

## 🚀 Features

*   **Voice Recognition**: Accurate speech-to-text integration for interpreting user commands.
*   **Command Execution**: Perform various on-device actions via simple voice prompts.
*   **Conversational UI**: A chat-like interface that mimics natural conversation flows.

---

## 🛠️ Tech Stack

*   **Platform**: Android
*   **Language**: Kotlin
*   **APIs**: Android SpeechRecognizer, TextToSpeech (TTS)

---

*Built with ❤️ by Sagarverse.*

---

## Setup (3 steps)

1. Open the project in **Android Studio** (Ladybug or newer) and let Gradle sync.
2. Run it on your phone (USB debugging on) or use **Build → Build APK(s)** and install the APK.
3. In the app: **Settings → paste a Gemini API key** (free at https://aistudio.google.com/apikey), tap **Verify API**, then **Save**.

Without a key the assistant still handles on-device commands (time, battery, weather, calls, timers, flashlight, notes, open app…).
With a key, anything else goes to Gemini for conversation and smarter commands (SMS, reminders, navigation…).

### Ways to start it
- Tap the mic card in the app.
- Say the wake word ("Hey Siri") while background listening is on. Grant **Display over other apps** (Settings → button) so Android lets it open the app.
- **Settings → Set as default assistant** to try the power-button / home-gesture / headset-button routes (device dependent).

### Notes
- Weather uses Open-Meteo with your last known location (no key needed).
- Background wake-word listening uses SpeechRecognizer in a loop: it costs battery and shows the mic indicator.
- The Gemini model name is editable in Settings because Google retires models.
