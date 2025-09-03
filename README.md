# ParkirajBa

ParkirajBa is a mobile application designed to help users find and reserve parking spots efficiently. The app was built for the Advanced Mobile Programming (IT308) course at International Burch University. It uses Firebase for authentication and data storage.

## Features
- User authentication (Sign In/Sign Up)
- Home screen for parking management
- Navigation drawer for easy access to app sections
- Firebase integration for backend services

## Built With
- [React Native](https://reactnative.dev/) (TypeScript)
- [Firebase](https://firebase.google.com/) (Authentication & Firestore)

## Installation

1. **Clone the repository:**
   ```powershell
   git clone https://github.com/Faris-S/ParkirajBa.git
   cd ParkirajBa/ParkirajBa
   ```

2. **Install dependencies:**
   ```powershell
   npm install
   ```

3. **Configure Firebase:**
   - Go to `app/services/firebase.ts` and add your Firebase project configuration.

4. **Run the app:**
   - For Expo projects:
     ```powershell
     npx expo start
     ```
   - For React Native CLI:
     ```powershell
     npx react-native run-android # or run-ios
     ```

## Folder Structure
- `app/contexts/` - Context providers (e.g., UserContext)
- `app/navigation/` - Navigation components
- `app/screens/` - App screens (Home, SignIn, SignUp)
- `app/services/` - Firebase service integration
- `assets/` - App icons and images

## License
This project is licensed under the MIT License.
