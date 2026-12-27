# Политика за поверителност — USB осцилоскоп и генератор

**Приложение:** USB осцилоскоп и генератор (Android) / Scope & Generator (iOS)  
**Пакет:** `bg.usbscope.app`  
**Версия:** Android 1.0.0 (versionCode 1) · iOS 1.0.2 (build 1)  
**В сила от:** 27.12.2026  
**Контакт:** Rangel.Strashimirov@gmail.com

> Тази политика обобщава и двете издания: USB осцилоскоп и генератор за Android (USB) и Scope & Generator за iOS (BLE/Wi‑Fi). Двете издания използват един и същ протокол и принципи за поверителност. Тя важи за двете приложения и обявите им в Google Play и App Store.

## 1. Обхват

USB осцилоскоп и генератор (Android) и Scope &amp; Generator (iOS) превръщат телефона в осцилоскоп и генератор на сигнали. Android изданието се свързва през USB; iOS изданието се свързва със съвместима сонда през Bluetooth LE UART или Wi‑Fi TCP. Никое от изданията не се свързва с интернет и не изпраща данни към сървър. Тази политика описва как приложенията обработват данни и важи за двете приложения и обявите им в Google Play и App Store.

## 2. Данни, които не събираме

Приложенията не се свързват с интернет. Android изданието работи напълно офлайн. iOS изданието използва Bluetooth и локална мрежа само за намиране и връзка със сонда във вашата локална мрежа; то не се свързва със сървър. Няма профили, реклами, анализи или SDK за отчети за сривове. Никое от приложенията не иска достъп до местоположение, контакти, камера, микрофон или широко хранилище и не събира, не пази и не предава лични данни, идентификатори на устройства, серийни номера или история на измерванията.

## 3. Локални настройки

Само избраният език, коефициентът на делителя, калибровъчният множител и превключвателят за симулация се пазят локално. В Android те са в частните настройки на приложението; в iOS са в Application Support/ScopeGenerator. И двете са изключени от архивиране. Имената на устройствата се показват само в избора за свързване и не се записват.

## 4. USB, Bluetooth и Wi‑Fi достъп и разрешения

Приложението използва Android USB Host API, за да комуникира с потребителската USB сонда. Android показва диалога за USB разрешение; това е част от операционната система. Имената на USB устройствата и VID/PID стойностите се показват само за да изберете устройство и не се записват.

Единственото автоматично добавено разрешение е вътрешното signature разрешение `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` от AndroidX. То не се иска от потребителя и не дава достъп до данни.

В iOS няма общ USB host достъп. Приложението използва CoreBluetooth за Bluetooth LE UART сонди и Network (TCP) за Wi‑Fi сонди. iOS иска разрешение за Bluetooth и локална мрежа; те се използват само за локалната сонда. Референтната USB сонда се нуждае от BLE/Wi‑Fi мост или от включения по избор serial-to-TCP мост; iOS приложението не използва USB кабел.

## 5. Споделяне и продажба

Не споделяме, не продаваме и не предаваме данни на трети страни. Приложенията не изпращат данни към сървър. Комуникацията е само между телефона и свързаната локална сонда (USB в Android; Bluetooth LE или Wi‑Fi TCP в iOS).

## 6. Деца

Приложението не е насочено към деца и не събира лични данни от никого, включително от деца.

## 7. Промени в политиката

Ако тази политика се промени, ще актуализираме текста в приложението и обявите в Google Play и App Store. Датата на влизане в сила по-горе показва последната версия.

## 8. Контакт

За въпроси относно тази политика: Rangel.Strashimirov@gmail.com.

---

# Privacy Policy — USB Scope & Generator

**App:** USB Scope & Generator (Android) / Scope & Generator (iOS)  
**Package:** `bg.usbscope.app`  
**Version:** Android 1.0.0 (versionCode 1) · iOS 1.0.2 (build 1)  
**Effective date:** 27.12.2026  
**Contact:** Rangel.Strashimirov@gmail.com

> This policy summarizes both editions: USB Scope & Generator for Android (USB) and Scope & Generator for iOS (BLE/Wi‑Fi). The two editions share the same protocol and privacy principles. It applies to both apps and their Google Play and App Store listings.

## 1. Scope

USB Scope & Generator (Android) and Scope & Generator (iOS) turn a phone into an oscilloscope and signal generator. The Android edition connects over USB; the iOS edition connects to a compatible probe over Bluetooth LE UART or Wi‑Fi TCP. Neither edition connects to the internet or sends data to a server. This policy explains how the apps handle data and applies to both apps and their Google Play and App Store listings.

## 2. Data we do not collect

The apps do not connect to the internet. The Android edition is fully offline. The iOS edition uses Bluetooth and Local Network access only to find and connect to a probe on your local network; it does not contact a server. There are no accounts, advertising, analytics or crash-reporting SDKs. Neither app requests location, contacts, camera, microphone or broad storage permission, and neither collects, stores or transmits personal data, device identifiers, serial numbers or measurement histories.

## 3. Local settings

Only the selected language, divider ratio, calibration factor and simulation switch are stored locally. On Android they are in the app's private preferences; on iOS they are in Application Support/ScopeGenerator. Both are excluded from device backup. Connection device names are shown only in the picker and are not saved.

## 4. USB, Bluetooth and Wi‑Fi access and permissions

The app uses the Android USB Host API to communicate with the user's USB probe. Android shows the USB permission dialog; that is part of the operating system. USB device names and VID/PID values are displayed only to let you choose a device and are not saved.

The only automatically added permission is the internal signature-level `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION` from AndroidX. It is not requested from the user and gives no access to data.

On iOS there is no general USB host access. The app uses CoreBluetooth for Bluetooth LE UART probes and Network (TCP) for Wi‑Fi probes. iOS asks for Bluetooth and Local Network permission; these are used only for the local probe. The reference USB probe needs a BLE/Wi‑Fi bridge or the optional serial-to-TCP bridge; the iOS app does not use a USB cable.

## 5. Sharing and selling

We do not share, sell or transfer data to third parties. The apps do not send data to a server. Communication is only between the phone and the connected local probe (USB on Android; Bluetooth LE or Wi‑Fi TCP on iOS).

## 6. Children

The app is not directed to children and does not collect personal data from anyone, including children.

## 7. Changes to this policy

If this policy changes, we will update the text in the app and in its Google Play and App Store listings. The effective date above shows the latest version.

## 8. Contact

For questions about this policy: Rangel.Strashimirov@gmail.com.
