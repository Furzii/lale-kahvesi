# Lale Kahvesi · iOS projesi

Oyunun kendisi `www/index.html` dosyasında. Bu klasör onu Capacitor ile bir iOS uygulamasına çevirir. Mac gerekmez, derleme Codemagic'te yapılır.

## Klasörler
- `www/index.html`: oyun
- `capacitor.config.json`: uygulama adı ve paket kimliği (`appId`)
- `codemagic.yaml`: Codemagic'in derleyip App Store Connect'e yükleme tarifi
- `resources/icon-1024.png`: uygulama ikonu
- `resources/screenshots/`: App Store için 1290×2796 ekran görüntüleri
- `privacy.html`: gizlilik politikası

## Değiştirmen gerekenler
1. `capacitor.config.json` → `appId`: `com.SENINADIN.lalekahvesi` yerine kendi kimliğin, ör. `com.ahmetyilmaz.lalekahvesi`
2. `codemagic.yaml` → `DEĞİŞTİR` yazan 3 satır
3. Yayından önce `www/index.html` içinde `ADS={ios:...}` satırını kendi AdMob ödüllü reklam kimliğinle değiştir ve `initializeForTesting:true` yerine `false` yaz. `codemagic.yaml` içindeki `ADMOB_APP_ID`'yi de kendi AdMob uygulama kimliğinle değiştir.

Adım adım rehber ayrı bir belgede.
