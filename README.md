# Warung Nikmat

Aplikasi Pemesanan Makanan pada Warung Nikmat yang terletak di Jl. Imam Sukari No. 85 Mangli, Jember.

> **Status**: 🚀 Production Ready - Ready to publish on Google Play Store & Apple App Store

![Thumbnail](https://user-images.githubusercontent.com/74108522/212615169-f39b84f0-0bdd-4535-9e05-d3fdefd71cb1.png)

## Fitur Aplikasi

### Untuk Pelanggan
- ✅ **Authentikasi Google** - Login dengan akun Google yang aman
- ✅ **Browsing Produk** - Lihat daftar menu dengan foto dan harga
- ✅ **Sistem Wishlist** - Simpan menu favorit untuk dipesan nanti
- ✅ **Keranjang Belanja** - Tambah/kurang produk dengan mudah
- ✅ **Poin Loyalitas** - Kumpulkan poin dan gunakan untuk potongan harga
- ✅ **Riwayat Pesanan** - Lihat semua pesanan yang sudah dibuat
- ✅ **Edit Profil** - Update informasi pribadi dan foto profil
- ✅ **QR Code Scanner** - Scan untuk memberikan rating atau promo

### Untuk Admin
- ✅ **Manajemen Produk** - Tambah, edit, dan hapus menu
- ✅ **Kelola Pesanan** - Terima/tolak pesanan dan track status
- ✅ **Dashboard Statistik** - Lihat grafik penjualan dan order trends
- ✅ **Top Up Saldo** - Kelola top up pelanggan
- ✅ **Riwayat Admin** - Track semua aktivitas
- ✅ **Manajemen Menu** - Kelola kategori dan stok produk

## Mockup

![Mockup1](https://user-images.githubusercontent.com/74108522/212616326-9e8aed8d-b757-4252-bed1-42e7af76021c.png)
![Mockup2](https://user-images.githubusercontent.com/74108522/212616348-79e5149f-f73e-456d-a3b1-3c282fe95bd6.png)

## Setup & Installation

### Prerequisites
- Flutter SDK (version 3.0+)
- Android SDK dengan API level 21+
- Xcode 12+ (untuk iOS)
- Firebase account
- Google Cloud Console project

### Instalasi Development Environment

1. **Clone Repository**
```bash
git clone https://github.com/nginex88/warung-nikmat.git
cd warung-nikmat
```

2. **Get Dependencies**
```bash
flutter pub get
```

3. **Setup Firebase**
- Buat project di [Firebase Console](https://console.firebase.google.com)
- Download `google-services.json` untuk Android
- Download `GoogleService-Info.plist` untuk iOS
- Place files di lokasi yang tepat:
  - Android: `android/app/src/main/`
  - iOS: `ios/Runner/`

4. **Run Development Server**
```bash
flutter run
```

### Build Release

#### Android APK/AAB
```bash
# Build APK
flutter build apk --release

# Build App Bundle (untuk Google Play Store - recommended)
flutter build appbundle --release
```

#### iOS Build
```bash
# Build IPA
flutter build ios --release

# Open in Xcode untuk archive dan submit
open ios/Runner.xcworkspace
```

## Implementation Architecture

1. MVC Architecture
2. State Management setState
3. Firebase
4. Authentication Login by Google
5. Local Storage Hive
6. Go To WhatsApp with url_launcher
7. Implementation Chart with syncfusion_flutter_charts
8. Deploy to Google Play Store

## Dependencies

1.	cupertino_icons: ^1.0.2
2.	google_fonts: ^3.0.1
3.	firebase_core: ^2.4.0
4.	cloud_firestore: ^4.2.0
5.	firebase_auth: ^4.2.1
6.	google_sign_in: ^5.4.2
7.	intl: ^0.17.0
8.	flutter_slidable: ^2.0.0
9.	flutter_launcher_icons: ^0.11.0
10.	flutter_spinkit: ^5.1.0
11.	syncfusion_flutter_charts: ^20.4.41
12.	dio: ^4.0.6
13.	file_picker: ^5.2.4
14.	image_picker: ^0.8.6
15.	uuid: ^3.0.7
16.	rflutter_alert: ^2.0.4
17.	hive: ^2.2.3
18.	path_provider: ^2.0.11
19.	mobile_scanner: ^2.1.0
20.	url_launcher: ^6.1.7
21.	qr_flutter: ^4.0.0

## Get App

https://play.google.com/store/apps/details?id=com.fauzan.warung_nikmat

## Project Presentation

https://www.youtube.com/watch?v=t0zIYcpTsVY

## Demo App

https://youtu.be/Aa_HunfR4X0

## Production Deployment

### Pre-Launch Checklist
Sebelum mempublikasikan aplikasi, pastikan untuk:

1. ✅ Review [PRODUCTION_CHECKLIST.md](./PRODUCTION_CHECKLIST.md) - lengkap checklist production
2. ✅ Review [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md) - panduan lengkap publikasi
3. ✅ Setup Firebase security rules
4. ✅ Configure signing keys untuk production
5. ✅ Test di multiple devices
6. ✅ Prepare app store listings

### Publikasi ke Store
- **Google Play Store**: Follow [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md#langkah-langkah-publikasi) section "Google Play Store Setup"
- **Apple App Store**: Follow [DEPLOYMENT_GUIDE.md](./DEPLOYMENT_GUIDE.md#2-ios-build--release) section "iOS Build & Release"

### Current Version
- Version: 1.0.0
- Build Number: 3
- Status: ✅ Production Ready

## Troubleshooting

### Build Issues
- Clear build cache: `flutter clean && flutter pub get`
- Rebuild: `flutter run -v` untuk verbose output
- Update Flutter: `flutter upgrade`

### Firebase Issues
- Verify Firebase configuration files sudah di tempat yang benar
- Check Firebase console untuk error messages
- Ensure internet connection aktif

### Permission Issues
- Android 6.0+: Runtime permissions di-handle oleh libraries
- iOS: Ensure NSUsageDescription added di Info.plist

## Support

- 📧 Email: [support email]
- 🐛 Report bugs di GitHub Issues
- 💬 Discussion di GitHub Discussions

## Reference UI UX

https://www.figma.com/community/file/1095416903981479457

## License

[Add your license here]
