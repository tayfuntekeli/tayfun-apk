# Tayfun — GitHub Actions ile Otomatik Android APK

Bu paket, bilgisayarınıza Android Studio kurmadan doğrudan **GitHub Actions** üzerinden kurulabilir `Tayfun.apk` dosyası üretir.

## Paket İçeriği
- `package.json` — Capacitor bağımlılıkları
- `capacitor.config.json` — Android uygulama adı (`Tayfun`) ve kimliği (`com.tayfun.haber`)
- `www/index.html` — Tayfun web uygulaması
- `www/manifest.json` — Uygulama ayarları
- `.github/workflows/build-apk.yml` — Otomatik APK derleme iş akışı

## Adım Adım APK Alma (GitHub Web Arayüzü ile)
1. [github.com](https://github.com) üzerinde `tayfun-apk` adlı yeni bir **Public** depo (repository) oluşturun.
2. **Add file → Upload files** diyerek `package.json`, `capacitor.config.json`, `README.md` dosyalarını ve `www` klasörünü yükleyip **Commit changes** yapın.
3. Önemli: `.github` klasörü bazı cihazlarda gizli görünür. Eğer sürükle-bırak sırasında `.github/workflows/build-apk.yml` yüklenmediyse:
   - Depo sayfasında **Add file → Create new file** deyin.
   - Dosya adına `.github/workflows/build-apk.yml` yazın.
   - Bu zip içindeki `build-apk.yml` içeriğini yapıştırıp **Commit changes** deyin.
4. Üst menüden **Actions** sekmesine girin.
   - Derleme otomatik başlar (başlamazsa sol menüden **Tayfun Android APK Derle → Run workflow** butonuna basın).
5. Yaklaşık **2–3 dakika** sonra yeşil onay işaretine tıklayın.
6. Sayfanın en altındaki **Artifacts** bölümünden **`Tayfun-Android-APK`** dosyasına tıklayıp indirin.
7. İndirilen zip'i açın, içindeki **`Tayfun.apk`** dosyasını Android telefonunuza gönderip kurun.

*(Kurulumda "Bilinmeyen uygulamalara izin ver" uyarısı çıkarsa onaylayın.)*
