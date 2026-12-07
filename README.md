# Matematik Testleri – Android Studio Projesi

9, 10 ve 11. sınıf matematik test oyunlarını tek uygulamada toplayan WebView tabanlı projedir (çevrimdışı, açık tema).

## Android Studio'da açma
File > Open > `MatematikTestleri` klasörü > Sync. `local.properties` yoksa Android SDK yolunu `sdk.dir=...` ile tanımlayın.

## .aab oluşturma
Build > Generate Signed App Bundle / APK > Android App Bundle > release.

## Play Store için
- `applicationId "com.matematik.testoyunu"` değerini kendi benzersiz paket adınızla değiştirin.
- Her yeni yüklemede `versionCode` değerini artırın.

## İçerik
`app/src/main/assets/`: `index.html` (ana menü) ve tema test sayfaları (`mat9_tema1.html` ...).
