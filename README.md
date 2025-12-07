# Healthcare Platform - Doctor & Customer Apps

A comprehensive healthcare platform built with React Native and Expo, featuring video calling capabilities using Zego Cloud SDK.

## 📱 Applications

### 1. Doctor App
Professional interface for healthcare providers to manage appointments and conduct video consultations.

### 2. Customer App
Patient-facing application for booking appointments, video consultations, and health management.

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Expo CLI
- Android Studio (for Android) or Xcode (for iOS)

### Installation

#### Doctor App
```bash
cd Doctor-app
npm install
npx expo start
```

#### Customer App
```bash
cd Customer-app
npm install
npx expo start
```

## ⚠️ Important: Video Calling Setup

The apps use **Zego Express Engine** for video calling, which requires native modules and **cannot run in Expo Go**.

### To Enable Video Calling:

1. **Install expo-dev-client:**
```bash
npm install expo-dev-client
```

2. **Build Development Build:**
```bash
# For Android
npx expo run:android

# For iOS (Mac only)
npx expo run:ios
```

3. **Uncomment Zego Code:**
   - In Customer App: Uncomment ZegoService imports in:
     - `components/FloatingCallWindow.tsx`
     - `app/(tabs)/home.tsx`
     - `app/call/index.tsx`

4. **Rebuild the app** after uncommenting

### Current Status
- ✅ Apps run in Expo Go with **mock video calling** (UI only)
- ❌ Actual video calling requires **development build**
- 🔧 Zego code is temporarily commented out for Expo Go compatibility

## 🔑 Environment Variables

Create `.env` file in each app:

```env
EXPO_PUBLIC_ZEGO_APP_ID=1005541882
EXPO_PUBLIC_ZEGO_APP_SIGN=your_app_sign_here
EXPO_PUBLIC_API_URL=your_api_url
EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY=your_stripe_key
```

## 📦 Key Dependencies

- `expo` - React Native framework
- `expo-router` - File-based routing
- `zego-express-engine-reactnative` - Video calling SDK
- `@react-native-async-storage/async-storage` - Local storage
- `axios` - HTTP client

## 🏗️ Project Structure

```
Internship Projects/
├── Doctor-app/
│   ├── app/              # Screens and routes
│   ├── components/       # Reusable components
│   ├── services/         # API and Zego services
│   ├── constants/        # Config and constants
│   └── contexts/         # React contexts
│
└── Customer-app/
    ├── app/              # Screens and routes
    ├── components/       # Reusable components
    ├── services/         # API and Zego services
    ├── constants/        # Config and constants
    └── contexts/         # React contexts
```

## 🎯 Features

### Doctor App
- ✅ Appointment management
- ✅ Video consultations
- ✅ Patient records
- ✅ Prescription management

### Customer App
- ✅ Book appointments
- ✅ Video consultations
- ✅ Health concerns browsing
- ✅ Wallet management
- ✅ Order tracking

## 🐛 Troubleshooting

### "Cannot read property 'prefix' of null"
This error occurs when running Zego in Expo Go. Solution: Build a development build.

### Package Version Warnings
Update packages to recommended versions:
```bash
npx expo install --fix
```

## 📝 Notes

- Zego functionality is **disabled by default** for Expo Go compatibility
- To test video calling, you **must** create a development build
- Mock functionality is available in Expo Go for UI testing

## 🔗 Resources

- [Expo Documentation](https://docs.expo.dev/)
- [Zego Cloud Documentation](https://docs.zegocloud.com/)
- [React Native Documentation](https://reactnative.dev/)
