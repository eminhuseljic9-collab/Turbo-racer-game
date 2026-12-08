# 🏎️ Turbo Racer (Android)

Jednostavna 2D arkadna trkaća igra za Android, napisana u Kotlinu koristeći Android `Canvas` API.

## Značajke
- Kontrole dodirom lijeve i desne strane ekrana
- Tri vozne trake i nasumično pojavljivanje protivničkih automobila
- Dinamičko ubrzavanje, bodovanje i detekcija sudara
- Grafika se crta programski; nisu potrebne vanjske slike

## Tehnologije
- Kotlin 1.9.22
- Android Gradle Plugin 8.2.2
- Gradle 8.5
- JDK 17
- Minimalni Android: API 24 (Android 7.0)

## Izrada APK-a preko GitHub Actions
1. Raspakiraj ZIP.
2. Učitaj **sadržaj mape `TurboRacer`** u korijen GitHub repozitorija (tako da su `app`, `gradle`, `build.gradle` i `.github` direktno u korijenu repozitorija).
3. Napravi commit/push na granu `main` ili `master`.
4. Otvori karticu **Actions** i izaberi workflow **Build Turbo Racer APK**. Možeš ga pokrenuti i ručno preko **Run workflow**.
5. Kada završi zeleno, otvori završeni workflow i preuzmi artifact **TurboRacer-debug-apk**.
6. Raspakiraj preuzeti artifact i instaliraj `app-debug.apk` na Android uređaj.

Workflow koristi JDK 17 i Gradle 8.5, a APK se sprema kao GitHub Actions artifact na 14 dana.

## Lokalna izrada
Potreban je JDK 17, Android SDK (platforma 34 i build-tools) i Gradle 8.5. Iz korijena projekta pokreni:

```bash
gradle --no-daemon :app:assembleDebug
```

APK će biti u `app/build/outputs/apk/debug/app-debug.apk`.
