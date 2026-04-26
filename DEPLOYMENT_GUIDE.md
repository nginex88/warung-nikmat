# Panduan Deployment - Warung Nikmat

Dokumen ini berisi panduan lengkap untuk mempersiapkan dan mempublikasikan aplikasi Warung Nikmat ke Google Play Store dan Apple App Store.

## Checklist Pre-Release

### Code Quality ✓
- [x] Semua debug print statements telah dihapus
- [x] Code telah melalui testing
- [x] Tidak ada commented-out code yang tidak perlu
- [x] Build.gradle dikonfigurasi dengan benar

### Android Configuration ✓
- [x] AndroidManifest.xml sudah memiliki semua permissions yang diperlukan:
  - INTERNET
  - ACCESS_NETWORK_STATE
  - CAMERA (untuk QR code scanner)
  - READ_EXTERNAL_STORAGE (untuk file picker)
  - WRITE_EXTERNAL_STORAGE (untuk menyimpan file)
- [x] compileSdkVersion: 33
- [x] minSdkVersion: 21
- [x] Signing configuration sudah disiapkan

### iOS Configuration ✓
- [x] Info.plist sudah memiliki semua NSUsageDescription:
  - NSCameraUsageDescription
  - NSPhotoLibraryUsageDescription
  - NSPhotoLibraryAddOnlyUsageDescription
- [x] Bundle Identifier: com.fauzan.warung_nikmat
- [x] App name: Warung Nikmat

### Dependencies ✓
Semua dependencies sudah diverifikasi di pubspec.yaml:
- Firebase (authentication & firestore)
- Google Sign-In (for authentication)
- Hive (local storage)
- Image Picker & File Picker
- Mobile Scanner (for QR code)
- URL Launcher (for WhatsApp integration)
- Charts library (for statistics)

## Langkah-Langkah Publikasi

### 1. Android Build & Release

#### Persiapan Kunci Signing
```bash
# Generate keystore jika belum ada
keytool -genkey -v -keystore ~/key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias upload

# Atau gunakan Android Studio:
# Build > Generate Signed Bundle/APK > Create new...
```

#### Konfigurasi di key.properties
Buat file `android/key.properties`:
```properties
storePassword=<password_keystore>
keyPassword=<password_key>
keyAlias=upload
storeFile=<path_ke_keystore>
```

#### Build Release APK/AAB
```bash
# Build App Bundle (untuk Google Play Store - recommended)
flutter build appbundle --release

# Atau build APK
flutter build apk --release
```

### 2. Google Play Store Setup

1. **Buat Developer Account** di https://play.google.com/console
2. **Create New App** di Play Console
3. **Fill in App Details:**
   - App name: Warung Nikmat
   - Default language: Indonesian
   - App category: Food & Drink atau Productivity
   
4. **Add Screenshots & Descriptions:**
   - Tambahkan 4-5 screenshot dari app
   - Deskripsi singkat dan lengkap
   - Keywords yang relevan

5. **Content Rating Questionnaire:**
   - Isi form content rating
   - Target age group

6. **Target Audience:**
   - Pilih target audience yang sesuai

### 3. iOS Build & Release

#### Persiapan di Xcode
```bash
# Open iOS project
open ios/Runner.xcworkspace

# Atau dari Flutter
flutter build ios --release
```

#### Certificate & Provisioning Profile
1. Login ke Apple Developer Account
2. Generate atau update:
   - iOS App Development Certificate
   - iOS Distribution Certificate
   - App ID untuk com.fauzan.warung_nikmat
   - Provisioning profiles

#### Build untuk App Store
```bash
# Build IPA
flutter build ios --release

# Atau gunakan Xcode:
# Product > Archive
```

### 4. TestFlight (Optional tapi Recommended)

Sebelum launch ke production, test dengan TestFlight:
1. Upload IPA ke App Store Connect
2. Invite testers
3. Gather feedback dan fix bugs

### 5. Verifikasi Firebase

Pastikan Firebase project sudah production-ready:
- [ ] Security rules untuk Firestore sudah dikonfigurasi
- [ ] Authentication providers sudah aktif
- [ ] No sensitive data in Firestore

#### Example Firestore Rules (Security):
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection - hanya user sendiri yang bisa akses
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow write: if request.auth.uid == userId;
    }
    
    // Products collection - semua bisa baca, hanya admin yang bisa edit
    match /products/{document=**} {
      allow read: if true;
      allow write: if request.auth.uid == 'ADMIN_UID';
    }
    
    // Orders collection
    match /orders/{orderId} {
      allow read: if request.auth.uid == resource.data.user.uid;
      allow write: if request.auth.uid == resource.data.user.uid;
    }
  }
}
```

## Version Management

Current Version: 1.0.0+3

Untuk update berikutnya, update:
1. `pubspec.yaml` - version field
2. `android/app/build.gradle` - versionCode dan versionName
3. `ios/Runner/Info.plist` - CFBundleShortVersionString dan CFBundleVersion

## Important Notes

1. **Phone Number untuk WhatsApp**: Pastikan nomor di `lib/shared/util/utility/go_to_whatsapp.dart` sudah benar
2. **Assets**: Pastikan semua image assets sudah ada di `assets/` folder
3. **Testing**: Test app di beberapa device sebelum launch
4. **Network**: Ensure internet connection untuk Firebase operations
5. **Permissions**: Android 6.0+ memerlukan runtime permissions - library yang digunakan sudah handle ini

## Support & Reference

- Flutter Documentation: https://flutter.dev/docs
- Google Play Console Help: https://support.google.com/googleplay/
- Apple App Store Connect Help: https://help.apple.com/app-store-connect/
- Firebase Security: https://firebase.google.com/docs/rules

---
**Status**: Production Ready ✓
**Last Updated**: 2024
**Next Steps**: Follow steps above untuk publikasi ke store

