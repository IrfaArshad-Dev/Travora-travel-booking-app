# ✈️ Travora

Travora is a mobile travel-booking app built with **React Native** and **Expo**. It lets a traveller search and book **flights, trains and buses**, reserve **hotel rooms** and **luxury cars**, take a **walk-through of the cabin** before choosing seats, pay, and keep their tickets in one place. Sign-in and saved data are handled by **Firebase**.

The app runs on Android, iOS and the web from a single codebase.

## ✨ Features

- **Onboarding and splash** screens with a dark, polished UI (Syne and Manrope fonts).
- **Sign up / sign in** with email, plus Google and Apple sign-in (see [Google and Apple sign-in](#-google-and-apple-sign-in)).
- **Search and results** for flights, trains and buses with a fare calendar, plus a separate flow for hotels and cars.
- **Cabin walk-through**: look around inside a flight cabin, coach or train carriage, tap the points of interest, then jump straight to seat selection.
- **Hotels**: browse stays, open a room, and save favourites.
- **Car rental showroom** with a selection of premium cars.
- **Checkout and payments**: billing details, saved cards, payment methods and a success screen.
- **My tickets** and trips, profile editing and a help screen.
- **Cloud sync**: profile, bookings, cards and saved stays are stored per user in Firestore.
- A custom animated stack navigator (fade, zoom and rise transitions), so the app does not depend on a router library.

## 🛠️ Tech stack

| Area | Technology |
| --- | --- |
| Framework | Expo (SDK 58), React Native 0.88, React 19 |
| Language | JavaScript |
| Backend | Firebase Authentication and Cloud Firestore |
| Social login | `@react-native-google-signin/google-signin`, `expo-apple-authentication` |
| UI | `expo-linear-gradient`, `react-native-svg`, `@expo/vector-icons`, `expo-haptics` |
| Storage | `@react-native-async-storage/async-storage` |

## 📁 Project structure

```
travora/
├── App.js                 # App entry: fonts, providers, screen registry
├── index.js               # Expo root registration
├── app.json               # Expo config (name, icons, splash, bundle IDs)
├── package.json
├── .env.example           # Template for Firebase keys (copy to .env)
├── assets/                # App icons and images (bus, train, flight, hotel, cars...)
└── src/
    ├── nav.js             # Custom animated stack navigator
    ├── store.js           # Global app state (StoreProvider / useStore)
    ├── firebase.js        # Firebase initialisation (reads EXPO_PUBLIC_* env vars)
    ├── cloud.js           # Firestore reads/writes for a signed-in user
    ├── data.js            # Cities, classes, hotels, cars, search helpers
    ├── walkData.js        # Cabin walk-through scenes
    ├── theme.js, ui.js    # Colours, spacing, shared UI components
    ├── auth/              # Social sign-in logic and config
    ├── components/        # FareCalendar, TrainScenery, BookingBits
    └── screens/           # Intro, Auth, Main, Search, Hotel, Car, Cabin, Payment, Ticket...
```

## 🚀 Getting started

### 📋 Prerequisites

- [Node.js](https://nodejs.org/) (current LTS) and npm
- [Git](https://git-scm.com/)
- A phone with the **Expo Go** app, or an Android emulator / iOS simulator
- A free [Firebase](https://console.firebase.google.com/) project

### 1️⃣ Clone and install

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
npm install
```

### 2️⃣ Add your Firebase keys

Copy the template and fill in the values from your Firebase project (Project settings, then "Your apps", then the web app config):

```bash
cp .env.example .env
```

```env
EXPO_PUBLIC_FIREBASE_API_KEY=...
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
EXPO_PUBLIC_FIREBASE_PROJECT_ID=...
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=...
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=...
EXPO_PUBLIC_FIREBASE_APP_ID=...
```

In the Firebase console also enable **Authentication** (Email/Password, and Google if you want it) and create a **Firestore** database.

> **Never commit `.env`.** It is listed in `.gitignore`. Only `.env.example` (with placeholder values) belongs in the repository.

### 3️⃣ Run the app

```bash
npm start          # opens the Expo dev server; scan the QR code with Expo Go
npm run android    # Android emulator or device
npm run ios        # iOS simulator (macOS only)
npm run web        # in the browser
```

## 🔐 Google and Apple sign-in

Email sign-in works out of the box once Firebase is configured. Social sign-in needs a little extra setup:

- **Web:** Google sign-in works in the browser with no extra client IDs.
- **Expo Go:** native Google and Apple sign-in are not available inside Expo Go. The buttons fall back to the links in `src/auth/authConfig.js`. Use a development build to test the real flow.
- **Android and iOS (Google):**
  1. In [Google Cloud Console](https://console.cloud.google.com/), open the Google project linked to your Firebase project and create OAuth client IDs.
  2. Create a client of type **Web application** and put its ID in `googleWebClientId` in `src/auth/authConfig.js`.
  3. For iPhone, create a client of type **iOS** with bundle ID `com.travora.app` and put its ID in `googleIosClientId`.
  4. Enable the **Google** provider in Firebase Authentication.
- **iOS (Apple):** requires an Apple Developer account with "Sign in with Apple" enabled for `com.travora.app`, and the **Apple** provider enabled in Firebase Authentication.

After adding native modules, build a development build:

```bash
npx expo run:android
npx expo run:ios
```

## 🗄️ Firestore data layout

```
users/{uid}                  -> profile (name, email, phone, ...)
users/{uid}/bookings/{id}    -> one document per booking
users/{uid}/data/settings    -> cards, wallets, billing, saved stays
```

Make sure your Firestore security rules only let a signed-in user read and write their own `users/{uid}` documents.

## 📜 Scripts

| Command | What it does |
| --- | --- |
| `npm start` | Start the Expo dev server |
| `npm run android` | Start and open on Android |
| `npm run ios` | Start and open on iOS |
| `npm run web` | Start and open in the browser |

## 🛡️ Security notes

- Keep `.env` and any `service-account*.json`, `*.key` or `*.jks` files out of Git (already covered by `.gitignore`).
- Variables starting with `EXPO_PUBLIC_` are bundled into the app. Firebase web keys are designed to be public, so protect your data with Firebase Authentication and Firestore security rules rather than by hiding the key.

## 📄 License

Released under the MIT License. See [LICENSE](LICENSE).

## 🎓 About this repo


Built as a final semester project.
