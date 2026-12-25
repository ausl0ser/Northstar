# Northstar

Нативный Android-клиент прокси и VPN (`app.northstar.vpn`), построенный на **Jetpack Compose**, **Material Design 3 Expressive** и **Navigation 3**.

> **Исходный код временно закрыт.** В этом репозитории публикуются только готовые сборки в разделе Releases и контрольные суммы.

## Особенности (`v2.4-northstar`)
- Полностью нативный интерфейс на Jetpack Compose, Material Design 3 Expressive и Navigation 3.
- Встроенное Rust-ядро **Monarch Core `v0.4.0`** (XHTTP с XMUX/`downloadSettings`/батчингом `packet-up`, каскады `detour` для VLESS, Hysteria2, WireGuard/AmneziaWG и MASQUE, режим `warp_over_proxy`).
- Автопроверка туннеля и восстановление при смене сети (`TunnelWatchdog`, обработка handover и Doze).
- Офлайн-пинг серверов до подключения, генерация WARP через прокси, обновлённый главный экран со звёздным фоном и быстрым меню.

## Скачать
Актуальный APK (`arm64-v8a`) и `SHA256SUMS.txt` доступны в разделе [**Releases**](https://github.com/ausl0ser/Northstar/releases/latest).

## Ссылки
- Сайт: [rel1ght.ru](https://rel1ght.ru)
- Связь: [@ausl0ser](https://t.me/ausl0ser)
