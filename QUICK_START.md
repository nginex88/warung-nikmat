# Quick Start Guide - Warung Nikmat

**TL;DR** - Get Warung Nikmat running in 5 minutes!

---

## ⚡ 5-Minute Setup

### Prerequisites
- [ ] Flutter 3.0+ installed
- [ ] Android SDK atau Xcode installed
- [ ] Firebase project created

### Step 1: Clone & Setup (1 min)
```bash
git clone https://github.com/nginex88/warung-nikmat.git
cd warung-nikmat
flutter pub get
```

### Step 2: Firebase Config (2 min)
1. Download `google-services.json` dari Firebase Console
2. Place at: `android/app/src/main/`
3. Download `GoogleService-Info.plist` dari Firebase Console
4. Place at: `ios/Runner/`

### Step 3: Run (1 min)
```bash
flutter run
```

### Step 4: Test (1 min)
- Login dengan Google account
- Browse products
- Add to cart
- Place order

✅ Done!

---

## 🚀 Deploy to Store (Quick Version)

### Google Play Store
```bash
# Build release
flutter build appbundle --release

# Outputs to: build/app/outputs/bundle/release/

# Upload to Google Play Console
```

### Apple App Store
```bash
# Build release
flutter build ios --release

# Open in Xcode
open ios/Runner.xcworkspace

# Archive & submit dari Xcode
```

---

## 📁 Project Structure at a Glance

```
warung-nikmat/
├── lib/
│   ├── main.dart                 # App entry point
│   ├── core.dart                 # Exports semua modules
│   ├── models/                   # Data models
│   ├── module/                   # Feature modules
│   │   ├── admin/               # Admin features
│   │   ├── home/                # User features
│   │   ├── auth/                # Authentication
│   │   └── splash_screen/       # Launch screen
│   ├── services/                # Business logic (Firebase, Cache)
│   └── shared/                  # Reusable widgets & utilities
├── android/                      # Android native code
├── ios/                          # iOS native code
├── pubspec.yaml                 # Dependencies
├── DEPLOYMENT_GUIDE.md          # Full deployment guide
├── PRODUCTION_CHECKLIST.md      # Pre-launch checklist
└── RELEASE_NOTES.md             # Version info
```

---

## 🔧 Common Commands

```bash
# Clean build
flutter clean

# Get dependencies
flutter pub get

# Run app
flutter run

# Run in release mode
flutter run --release

# Build APK
flutter build apk --release

# Build App Bundle
flutter build appbundle --release

# Build iOS
flutter build ios --release

# Run tests
flutter test

# Analyze code
flutter analyze

# Format code
dart format lib/
```

---

## 🐛 Troubleshooting Quick Fixes

| Issue | Solution |
|-------|----------|
| Build fails | Run `flutter clean && flutter pub get` |
| Firebase error | Check google-services.json path |
| Android SDK issue | Run `flutter doctor -v` |
| iOS CocoaPods error | Run `cd ios && pod install` |
| Hot reload not working | Restart `flutter run` |
| Port 8080 in use | Kill process or use `flutter run -d <device>` |

---

## 🧪 Quick Testing Checklist

- [ ] Can login dengan Google
- [ ] Can browse products
- [ ] Can add/remove dari cart
- [ ] Cart total calculates correctly
- [ ] Can place order
- [ ] Order appears di history
- [ ] Can view order details
- [ ] QR scanner works
- [ ] WhatsApp integration works

---

## 📱 Test Accounts

### Admin Account
- Email: admin@warungnikmat.com
- Password: Set di Firebase Console

### Test User
- Use your Google account untuk login

---

## 🔐 Environment Variables

Create `.env` file jika diperlukan untuk secrets:
```env
FIREBASE_API_KEY=xxxxx
FIREBASE_AUTH_DOMAIN=xxxxx
# etc
```

Currently, Firebase configuration di load dari JSON files, bukan env variables.

---

## 📚 Need More Info?

- **Full Deployment**: See [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md)
- **Pre-Launch Checklist**: See [PRODUCTION_CHECKLIST.md](./PRODUCTION_CHECKLIST.md)
- **What's New**: See [RELEASE_NOTES.md](./RELEASE_NOTES.md)
- **Detailed Setup**: See [README.md](./README.md)

---

## 💡 Pro Tips

1. **Speed up builds**: Use `--split-per-abi` untuk Android
   ```bash
   flutter build apk --release --split-per-abi
   ```

2. **Debug releases**: Use `--verbose` flag
   ```bash
   flutter run --release -v
   ```

3. **Emulator**: Android emulator faster dengan `-gpu on`
   ```bash
   emulator -avd <device_name> -gpu on
   ```

4. **iOS Build faster**: Use `--no-codesign` untuk dev builds
   ```bash
   flutter build ios --no-codesign
   ```

---

## ✅ Status

- **Dev**: Ready ✅
- **Release**: Ready ✅
- **Store**: Ready for submission ✅

---

**Last Updated**: 2024
**Version**: 1.0.0

Happy coding! 🎉
