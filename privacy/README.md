# Декларации за публикуване

Тази папка съдържа декларациите и политиките за поверителност на приложенията, подготвени за публикуване в Google Play. Всяка декларация е двуезична — български и английски текст в един документ, като английската версия започва на нова страница.

> Публичните политики в `docs/privacy/` са store-neutral и се използват както за Google Play, така и за App Store. Файловете `*-Declaration.*` в тази папка са декларации, подготвени за Google Play.

## Съдържание

| Приложение | Пакет | Версия | Папка | Основни бележки |
|---|---|---|---|---|
| Car Sensor Guide | `com.carsensorguide.app` | 1.0.1 (versionCode 2) | `Car Sensor Guide/` | Офлайн справочник; не събира лични данни. Копие на съществуващата декларация. |
| Точки на отпускане / Release Points | `com.triggerpoints.body` | 1.3.0 (versionCode 7) | `Точки на отпускане/` | Локални данни; покупки през Google Play Billing; незадължителни гласови команди с микрофон. |
| Приложение за събирачите на трюфели / App for truffle foragers | `com.trufflecollectors.app` | 1.0.0 (versionCode 1) | `Приложение за събирачите на трюфели/` | GPS данните се пазят локално; името и координатите на търсения регион се изпращат към Open-Meteo по HTTPS за прогноза. |
| Термо Бележник / Thermal Notebook | `bg.termobeleznik.app` | 1.1.0 (versionCode 2) | `Термо Бележник/` | Офлайн; единствено разрешение `CAMERA`; снимките и термограмите се обработват на устройството. |
| Латинските изрази в правото / Latin Expressions in Law | `com.latinlegal.app` | 1.0.1 (versionCode 2) | `Латинските изрази в правото/` | Офлайн; без интернет; любими изрази и настройки се пазят локално. |
| Превод на древни текстове / Ancient Texts | `com.ancienttexts.translator` | 1.2.0 (versionCode 4) | `Превод на древни текстове/` | Офлайн OCR и превод; `CAMERA`; преводите се пазят в частна база данни на устройството. |
| USB осцилоскоп и генератор / USB Scope & Generator | `bg.usbscope.app` | Android 1.0.0 (versionCode 1) · iOS 1.0.2 (build 1) | `USB осцилоскоп и генератор/` | Android: офлайн, USB Host. iOS: Bluetooth LE / Wi‑Fi към локална сонда; без интернет; локални настройки. |

## Формати на декларациите

За всяка декларация има по три файла с еднакво име:

- **PDF** — за преглед, печат и подпис.
- **DOCX** — за редакция в Word/LibreOffice.
- **HTML** — за публикуване като уеб страница.

Имената на файловете са:

- `CarSensorGuide-Privacy-Policy-Declaration.*`
- `TochkiNaOtpuskane-Privacy-Policy-Declaration.*`
- `TruffleCollectors-Privacy-Policy-Declaration.*`
- `TermoBeleznik-Privacy-Policy-Declaration.*`
- `LatinLegalExpressions-Privacy-Policy-Declaration.*`
- `AncientTexts-Privacy-Policy-Declaration.*`
- `UsbScopeGen-Privacy-Policy-Declaration.*`

## Политики за поверителност

Наличните политики за поверителност са копирани от проектите на съответните приложения. Файловете са в папките на приложенията:

| Приложение | Файл(ове) | Произход |
|---|---|---|
| Car Sensor Guide | `CarSensorGuide-Privacy-Policy.html` | Копиран от `датчиците за двг/play-store-assets/privacy-policy.html`. |
| Точки на отпускане | `ReleasePoints-Privacy-Policy.md` | Копиран от `Тригерни точки в човешкото тяло/docs/privacy-policy.md`. |
| Приложение за събирачите на трюфели | `TruffleCollectors-Privacy-Policy.html` | Копиран от `приложение за събирачи на трюфели/store-listing/privacy-policy.html`. |
| Термо Бележник | `TermoBeleznik-Privacy-Policy-bg.html`, `TermoBeleznik-Privacy-Policy-en.html` | Копирани от `infrared camera/dist/privacy-policy.html` и `infrared camera/dist/privacy-policy-en.html`. |
| Латинските изрази в правото | `LatinLegalExpressions-Privacy-Policy.md` | Нямаше съществуваща политика в проекта или APK; изготвена от декларацията и манифеста. |
| Превод на древни текстове | `AncientTexts-Privacy-Policy.md` | Извлечена от екрана „Поверителност“ в приложението; английската част е превод. |
| USB осцилоскоп и генератор / Scope & Generator | `UsbScopeGen-Privacy-Policy.md`, `UsbScopeGen-Privacy-Policy.html` | Покрива Android (USB) и iOS (BLE/Wi‑Fi издание Scope & Generator). HTML версията е готова за публикуване на HTTPS URL. |

Политиките са в оригиналния си формат (HTML или Markdown). За публикуване в Google Play или App Store политиката трябва да е достъпна на публичен HTTPS адрес.

## Пояснение за подпис

Как да подпишеш декларациите — на хартия, с КЕП или с визуален подпис в HTML: [Пояснение за подпис на декларации.md](<Пояснение за подпис на декларации.md>).

## Важно преди публикуване

- Декларациите **не са подписани**. Всяка има ред за подпис и дата. Прегледайте ги и ги подпишете, ако е необходимо за вашите записи.
- Декларацията на **Car Sensor Guide** е копирана без промени от `датчиците за двг/play-store-assets/`.
- Декларациите на останалите шест приложения са изготвени въз основа на техните политики за поверителност, Android манифести и бележки за Google Play. Ако функционалността или разрешенията на приложение се променят, актуализирайте съответната декларация.
- Четири от политиките за поверителност са копирани без промени. За „Латинските изрази в правото“ нямаше политика, а за „Превод на древни текстове“ и „USB осцилоскоп и генератор“ текстът е извлечен от вградената политика/наръчника в приложението.
- Това не е самият формуляр **Data safety** в Google Play Console. Формулярът се попълва отделно; декларациите обобщават описаните в него практики.
- Публичната политика за поверителност трябва да бъде качена на HTTPS адрес и URL-ът да бъде посочен в Google Play Console и/или App Store Connect.
- Всички декларации и политики използват контакта `Rangel.Strashimirov@gmail.com`. Проверете дали адресът е активен преди публикуване.
- Адресът за контакт в политиката на „Точки на отпускане“ и в екрана „Настройки“ на приложението също е сменен на `Rangel.Strashimirov@gmail.com`. Приложението е преизградено (версия 1.3.0, versionCode 7); новите APK и AAB са в `Тригерни точки в човешкото тяло/release/`.

## Източници

- **Car Sensor Guide:** `датчиците за двг/play-store-assets/CarSensorGuide-Privacy-Policy-Declaration.*`, `датчиците за двг/play-store-assets/README.md`
- **Точки на отпускане:** `Тригерни точки в човешкото тяло/docs/privacy-policy.md`, `docs/PLAY_CONSOLE.md`, `android/app/src/main/AndroidManifest.xml`
- **Приложение за събирачите на трюфели:** `приложение за събирачи на трюфели/store-listing/privacy-policy.html`, `PLAY-STORE-UPLOAD.md`, `TruffleCollectors/app/src/main/AndroidManifest.xml`
- **Термо Бележник:** `infrared camera/PRIVACY_POLICY.md`, `docs/GOOGLE_PLAY_NOTES.md`, `app/src/main/AndroidManifest.xml`
- **Латинските изрази в правото:** `LatinLegalExpressions/README-PLAY.md`, `README-AUDIO-FIX.md`, манифестът на APK
- **Превод на древни текстове:** `превод на древни текстове/AncientTexts/README.md`, `IP-REVIEW.md`, `app/src/main/AndroidManifest.xml`
- **USB осцилоскоп и генератор:** `USB осцилоскоп и генератор/UsbScopeGen/README.md`, `app/src/main/assets/guide/guide_bg.md`, `guide_en.md`, `app/src/main/AndroidManifest.xml`

_Обновено: 20.12.2026 г._
