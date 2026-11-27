# Incident Vault

A mobile app for reporting and viewing incidents, built with React Native, Expo, and Firebase.

## Features

- Create an account and sign in with email and password.
- View a list of incidents that updates automatically.
- Submit reports with a title, location, severity level, and description.
- Open an incident to view its details and reporter information.
- Sign out of your account.

## Technologies

- React Native and Expo
- TypeScript
- Expo Router for navigation
- Firebase Authentication for accounts
- Cloud Firestore for incident storage

## Run the app

1. Install dependencies:

   ```bash
   npm install
   ```

2. Copy `.env.example` to `.env.local` and fill in your Firebase project values.
3. Enable Email/Password sign-in and create a Firestore database in Firebase Console. Configure database rules for signed-in users.
4. Start the app:

   ```bash
   npm start
   ```

5. Scan the QR code with Expo Go on your phone. Connect your phone and computer to the same Wi-Fi network.

`.env.local` is ignored by Git. Never put private keys or Firebase Admin credentials in the app's environment variables.
