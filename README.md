<div align="center">
  <img src="assets/convo_buddy_logo.png" alt="ConvoBuddy Logo" width="200" height="200"/>
  <br/>
  <h1>🗣️ ConvoBuddy</h1>
  <h3><em>Pratiquez vos conversations en français</em></h3>
  <p>Your AI-Powered French Conversation Partner</p>

  <a href="https://play.google.com/store/apps/details?id=com.convobuddy">
    <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="100"/>
  </a>

  <br/>

  <p>
    <img src="https://img.shields.io/badge/version-1.0.5-blue?style=for-the-badge" alt="Version"/>
    <img src="https://img.shields.io/badge/platform-Android-brightgreen?logo=android&style=for-the-badge" alt="Android"/>
    <img src="https://img.shields.io/badge/Flutter-3.x-blue?logo=flutter&style=for-the-badge" alt="Flutter"/>
  </p>

  <img src="assets/demo.gif" alt="ConvoBuddy Demo" width="300"/>
</div>

---

## 🚀 What is ConvoBuddy?

**ConvoBuddy** is the ultimate mobile app for mastering **spoken French** through realistic, interactive conversations. Unlike traditional language apps that focus on flashcards or multiple-choice quizzes, ConvoBuddy puts you in the middle of actual dialogues — you _speak_ your lines, and the app listens, tracks every word, and gives you real-time feedback.

Built with cutting-edge **offline speech recognition (Vosk)** and **AI-powered text-to-speech (ElevenLabs)**, ConvoBuddy works seamlessly whether you're practicing with a coffee in a Parisian café or chilling at home.

---

## 📱 Screenshots

<div align="center">
  <img src="assets/screenshots/screen1.png" width="180"/>
  <img src="assets/screenshots/screen2.png" width="180"/>
  <img src="assets/screenshots/screen3.png" width="180"/>
  <img src="assets/screenshots/screen4.png" width="180"/>
  <br/><br/>
  <img src="assets/screenshots/screen5.png" width="180"/>
  <img src="assets/screenshots/screen6.png" width="180"/>
  <img src="assets/screenshots/screen7.png" width="180"/>
  <img src="assets/screenshots/screen8.png" width="180"/>
  <br/><br/>
  <img src="assets/screenshots/screen9.png" width="180"/>
  <img src="assets/screenshots/screen10.png" width="180"/>
  <img src="assets/screenshots/screen11.png" width="180"/>
  <img src="assets/screenshots/screen12.png" width="180"/>
  <br/><br/>
  <img src="assets/screenshots/screen13.png" width="180"/>
  <img src="assets/screenshots/screen14.png" width="180"/>
</div>

---

## ✨ Features That Make You Fluent

### 🎤 Real Speech, Real Feedback

No tapping buttons to select the right answer. You actually **speak out loud**. ConvoBuddy's speech engine tracks each word you say in real-time — words turn **green** when correctly spoken, **red** when mispronounced, and stay **gray** when missed.

### 🤖 Studio-Quality AI Voices

Choose between **Megan** (female) or **Antoine** (male) — hyper-realistic French voices powered by ElevenLabs API. Hear natural intonation, rhythm, and accent as the narrator reads each line. No robotic TTS here.

### 📜 Pre-Made Scripts + Custom Scenarios

Jump right in with **4 built-in scripts** covering everyday situations:

- **Salutations** — Basic greetings & introductions
- **Au Restaurant** — Ordering food like a local
- **Directions** — Navigate the streets of Paris
- **Shopping** — Bargain at the marché

Or **bring your own conversations** — three ways to add scripts:

**1️⃣ Paste & Go** — Copy any French dialogue from anywhere (textbook, website, chat), paste it in. ConvoBuddy auto-detects `MOI:` and `NARRATEUR:` lines and builds the conversation instantly.

**2️⃣ Manual Script Editor** — Tap the + button and type your conversation line by line. Toggle each line between MOI / NARRATEUR, reorder, delete, or add more. Full control.

**3️⃣ Bulk Import via CLI** — Advanced users can import entire script libraries using a companion Python script over WiFi. Start the local server in Settings, then run `python upload_script.py scripts.yaml` from your computer. Perfect for loading dozens of conversations at once.

### 🌌 Immersive Dark Space Theme

A beautiful, animated **deep space background** with twinkling stars and a sleek frosted-glass navigation bar. Full Material Design 3 theming. It's not just an app — it's an _experience_.

### 📊 Smart Progress Tracking

Each practice session tracks your accuracy per line with detailed scoring. The completion view shows exactly which words you nailed and which need work. Watch your fluency improve session by session.

### 🔒 100% Offline Speech Recognition

Your voice data **never leaves your device**. Vosk offline STT runs entirely on your phone. No cloud dependency, no privacy concerns. Just pure, private practice.

---

## 🎯 How It Works

### Getting Started

1. **Download the Vosk Model** — A one-time ~42MB download for French speech recognition.
2. **Add Your ElevenLabs API Key** — Paste it from your clipboard (we auto-detect it!) or type it in Settings.
3. **Pick a Script** — Choose from pre-loaded conversations or create your own.
4. **Press Play** — Listen to the narrator, then speak your part. Watch words light up green as you go.
5. **Review** — See your score, retry tricky lines, and track your progress.

### Practice Flow

```
🎧 Narrator speaks → 🎤 You respond → ✅ Words tracked → 📊 Score updated
```

Each conversation is a back-and-forth between **MOI (You)** and **NARRATEUR (AI partner)**. The app speaks the narrator's lines, then listens for yours. Simple, effective, addictive.

---

## 🛠 Tech Stack

| Component        | Technology                                 |
| ---------------- | ------------------------------------------ |
| Framework        | Flutter & Dart                             |
| Speech-to-Text   | Vosk offline engine (French model)         |
| Text-to-Speech   | ElevenLabs API + Flutter TTS fallback      |
| State Management | ChangeNotifier                             |
| Data Persistence | SharedPreferences + flutter_secure_storage |
| Local Server     | Shelf + Shelf Router (for script imports)  |
| Theme            | Material Design 3 with custom space UI     |
| Audio            | Just Audio + cached ElevenLabs responses   |

---

## 🔧 Advanced Usage

### Script Import via CLI

Power users can bulk-import scripts using the companion Python script:

```bash
python upload_script.py scripts.yaml
```

This sends your YAML-formatted conversations to ConvoBuddy's local HTTP server. See `HOW_TO_USE_CLI_IMPORT.md` for the full format.

### Voice Customization

In Settings, you can:

- Toggle API key visibility
- Switch between Megan, Antoine, or a custom ElevenLabs voice ID
- Test any voice instantly
- Clear and re-enter your API key

---

## 📲 Download Now

ConvoBuddy is **live on the Google Play Store** — ready for Android.

<a href="https://play.google.com/store/apps/details?id=com.convobuddy">
  <img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="100"/>
</a>

---

---

<div align="center">
  <p><em>Parlez-vous français ? Avec ConvoBuddy, bientôt — oui.</em> 🇫🇷</p>
</div>
