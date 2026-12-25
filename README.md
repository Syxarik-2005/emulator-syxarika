# Emulator Syxarika

<p align="center">
  <img src="assets/logo.png" width="112" height="112" alt="Emulator Syxarika" />
</p>

<p align="center">
  <b>Эмулятор статического UID для бесконтактных карт и пропусков (NFC-A / Mifare Classic / RFID)</b><br/>
  Для смартфонов Android и умных часов Wear OS
</p>

<p align="center">
  <a href="https://github.com/Syxarik-2005/emulator-syxarika/releases/latest"><img src="https://img.shields.io/github/v/release/Syxarik-2005/emulator-syxarika?style=for-the-badge&color=2563EB&label=Релиз" alt="Latest Release" /></a>
  <a href="https://github.com/Syxarik-2005/emulator-syxarika/releases"><img src="https://img.shields.io/github/downloads/Syxarik-2005/emulator-syxarika/total?style=for-the-badge&color=0EA5E9&label=Скачивания" alt="Downloads" /></a>
  <a href="https://4pda.to/forum/index.php?showtopic=1128170"><img src="https://img.shields.io/badge/4PDA-Тема-1E88E5?style=for-the-badge" alt="4PDA" /></a>
  <a href="https://t.me/EmulatorSyxarika"><img src="https://img.shields.io/badge/Telegram-Сообщество-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram" /></a>
</p>

> [!IMPORTANT]
> Этот репозиторий предназначен **только для публикации официальных релизов (APK), списков изменений и документации**. Исходный код проекта является закрытым.

---

## Скачать

Актуальную версию приложения можно скачать в разделе **[Releases](https://github.com/Syxarik-2005/emulator-syxarika/releases/latest)**.

История всех изменений доступна в файле **[CHANGELOG.md](CHANGELOG.md)**.

---

## Скриншоты

<p align="center">
  <img src="assets/screen_main.png" width="240" alt="Главный экран" />
  <img src="assets/screen_add.png" width="240" alt="Добавление карты" />
  <img src="assets/screen_watch.png" width="240" alt="Wear OS" />
</p>

---

## Основные возможности

- **Стабильный статический UID**: поддержка 4-, 7- и 10-байтовых идентификаторов (NFC-A / Mifare Classic).
- **Карусель карт**: реалистичный формат пропуска с мгновенным переключением свайпом и тактильным откликом.
- **Поддержка Wear OS**: отдельное приложение, синхронизация карт со смартфоном и плитка быстрого запуска на часах.
- **Плитка в шторке и виджет**: включение и выключение эмуляции в один тап прямо с рабочего стола или из центра управления.
- **Встроенный сканер и импорт**: считывание физических карт, резервные копии в JSON и поддержка импорта `.nfc`.
- **Темы оформления**: светлая («Снег»), тёмная («Лёд»), системная тема и автоматическое расписание.
- **Двуязычный интерфейс**: русский и английский языки.
- **Приватность**: нет рекламы, аналитики и облачного сбора данных — все карты хранятся только локально на устройстве.
- **Удобное обновление**: проверка новых релизов прямо из приложения.

---

## Требования

- **Смартфон**: Android 8.0+ (оптимизировано для Android 14 / 15 / 16 / 17, HyperOS, MIUI, AOSP, OxygenOS, Pixel).
- **Умные часы**: Wear OS 3.5+.
- Наличие встроенного модуля NFC.
- Однократная выдача разрешения `WRITE_SECURE_SETTINGS` (для полной функциональности эмуляции).

---

## Установка и активация

1. Скачайте последний APK-файл из раздела **[Releases](https://github.com/Syxarik-2005/emulator-syxarika/releases/latest)**.
2. Установите приложение на устройство (разрешите установку из неизвестных источников при необходимости).
3. Выдайте разрешение `WRITE_SECURE_SETTINGS` любым удобным способом (один раз):
   - **Через Root** (Magisk / KernelSU / APatch): нажмите кнопку «Предоставить через Root» прямо в приложении.
   - **Через встроенный ADB Wi-Fi терминал** (Android 11+, без ПК и без Root): откройте *Инструкция ADB → ADB терминал* в приложении и выполните сопряжение.
   - **С компьютера по USB (ADB)**:
     ```bash
     adb shell pm grant me.syxarik.emulator android.permission.WRITE_SECURE_SETTINGS
     ```
     *(На Xiaomi / Redmi / POCO дополнительно включите «Отладка по USB (Настройки безопасности)».)*

---

## Поддержка и сообщество

- **Обсуждение и помощь**: [Тема на 4PDA](https://4pda.to/forum/index.php?showtopic=1128170)
- **Сообщество**: [Telegram-канал и чат](https://t.me/EmulatorSyxarika)
- **Баг-репорты и предложения**: [GitHub Issues](https://github.com/Syxarik-2005/emulator-syxarika/issues)
- **Политика конфиденциальности**: [PRIVACY_POLICY.md](PRIVACY_POLICY.md)

---

## Правовая информация

- Приложение создано в личных и ознакомительных целях для удобного использования собственных пропусков и карт доступа.
- Приложение не предназначено для копирования банковских карт или обхода защищённых систем контроля доступа.
- Все права защищены. Подробности в файле [LICENSE](LICENSE).
