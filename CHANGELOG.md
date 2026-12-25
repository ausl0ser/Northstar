# Northstar v2.4

Релизная сборка `arm64-v8a` (`northstar-arm64-v8a-release.apk`, `versionCode 60006`) на ядре **Monarch Core v0.4.0**.

## Изменения
### Ядро Monarch Core v0.4.0
- **XHTTP:** пул переиспользования HTTP/2-соединений (XMUX с keep-alive PING и автопереподключением), батчинг мелких записей в `packet-up`, проброс ошибок uplink/GET и HTTP-статусов `!= 200` в поток, поддержка `downloadSettings`, fallback HTTP/1.1 и исправление обфускации (`{key}-Length`, `{key}-Upstream: 1`, `{key}_upstream=1`).
- **Каскадные ноды (`detour`):** поддержка `detour` для WireGuard / AmneziaWG, Hysteria2 (включая Salamander) и MASQUE; рабочий режим `warp_over_proxy`; авто-ограничение MTU (1200) на вложенных туннелях; TLS-фрагментация только на внешнем хопе; параллельный DNS внутри IP-стека (2.5 с); защита от циклов через `selector`/`urltest`; сохранение общего хопа при переключении серверов и увеличенный таймаут `urltest` (6 с) для каскадов.
- **Парсер:** чтение `dialerProxy` для всех протоколов, сохранение `xmux`/`downloadSettings`, перенос `obfs`/`up_mbps`/`down_mbps`/`alpn` для Xray `hysteria2` и корректное переписывание ссылок `detour` при дедупликации тегов.

### Стабильность VPN и сети
- Добавлен `TunnelWatchdog` (проверка канала каждые 120 с, отслеживание залипания трафика `StallWatch`, пробуждение после Doze и включения экрана).
- Переработан мониторинг смены сетей (`DefaultNetworkMonitor` / `DefaultNetworkListener` / `VPNService.setUnderlyingNetworks`, фильтрация `TRANSPORT_VPN`, реальные флаги `metered` и fallback `bindSocket` при сбое `protect(fd)`).
- В `BoxService` возвращены `pause`/`wake` при Doze и логирование exit reasons на Android 11+.
- Добавлен `FriendlyErrorMapper` для понятных сообщений об ошибках на русском языке; улучшена отмена подключения во время старта и проверка перед статусом `NO_AVAILABLE_PROXIES`.

### Серверы и настройки
- Добавлен офлайн TCP-пинг серверов до подключения с кэшированием по профилю.
- Добавлена генерация конфигурации WARP через прокси с отображением этапов; порт WARP `0` разрешён для автовыбора.
- Обновлены значения по умолчанию (remote DNS DoH `1.1.1.1`, direct DNS `77.88.8.8`, `independentDnsCache`, `gstatic.com/generate_204`, `disableMemoryLimit=false`) с автомиграцией сохранённых настроек.
- Запись настроек вынесена на фоновый поток; таймаут чтения gRPC увеличен до 45 с.

### Интерфейс и навигация
- Обновлён главный экран (`AuroraStarfieldBackground`, `CelestialConnectOrb`, быстрое slide-меню по удержанию).
- Добавлены плавный переход при смене темы (`ThemeTransitionHost`), общий каркас страниц (`NorthstarPageScaffold`), компонент выбора (`NorthstarChoice`) и переключатель тактильного отклика в настройках.
- Завершено переименование внутренних компонентов, виджета (`NorthstarWidgetProvider`), сервисных действий (`com.northstar.app.*`) и правил бэкапа в Northstar.

## Проверка целостности
Файл: `northstar-arm64-v8a-release.apk` (`12673515` байт)
SHA-256: `3836e5c468de2dfa3d2ef17cea3c5c42d73e6739b3a5b6b74129984937c8d4af`

---

# Northstar v1.0.0

Релизная сборка `arm64-v8a` (`northstar-arm64-v8a-release.apk`).

## Состав релиза
- Нативный UI на Jetpack Compose + Material Design 3 Expressive + Navigation 3.
- Подписки, группы серверов, диагностика и маршрутизация.

## Проверка целостности
Файл: `northstar-arm64-v8a-release.apk` (`12193167` байт)
SHA-256: `6ee6868e3bfdad4ac3996fb575a8bf4357a027fe0ff84f1ec01fbeb32d79e176`
