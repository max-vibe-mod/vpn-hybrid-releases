# VPN Hybrid — Android releases

Официальные APK-сборки **VPN Hybrid** для Android 8.0–15 (arm64-v8a). Приложение само проверяет этот репозиторий и предлагает обновиться.

**Последняя версия: v1.6.19**
- Скачать: [последний релиз (Releases → Latest)](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/latest) → `VPN_Hybrid_1.6.19_release.apk`
- Прямая ссылка: [VPN_Hybrid_1.6.19_release.apk](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/download/v1.6.19/VPN_Hybrid_1.6.19_release.apk) · [страница релиза v1.6.19](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/tag/v1.6.19)

## Что нового в v1.6.19

- Подписка обновляется и при выключенном VPN. Если панель с этой сети напрямую не открывается, приложение коротко скачивает её через уже сохранённый сервер и сразу закрывает этот путь.
- Неудачное обновление список серверов не затирает.

## Возможности

- **Обновление подписок:** кнопка «Обновить» на каждой подписке и «Обновить все подписки» (вкладка «Серверы» и «Настройки»), автообновление при открытии приложения.
- **11 протоколов:** VLESS (REALITY, TLS, WS, gRPC, HTTPUpgrade, XHTTP), VMess, Trojan, Shadowsocks (включая SS-2022), Hysteria2 и Hysteria v1, TUIC v5, WireGuard, AnyTLS, SOCKS5 и HTTP(S)-прокси.
- **Подписки Happ / Xray JSON и HWID-боты:** подписки Telegram VPN-ботов и панелей Remnawave / Marzban, в том числе ботов «только для Happ». Приложение представляется как Happ и отправляет стандартные заголовки устройства (`x-hwid`, `x-device-os`, `x-ver-os`, `x-device-model`), а заглушки вроде «Это приложение не поддерживается» не считаются серверами.
- **Двойной VPN:** цепочка из двух серверов.
- **RU-сайты напрямую и блокировка рекламы.**
- **Русский / English:** смена языка без перезапуска.
- Спидометр, проверка IP, плитка в шторке, импорт по QR и из буфера, встроенные обновления.

## Проверка файла

- SHA-256 `VPN_Hybrid_1.6.19_release.apk`: `250697451f91e735fe3e0794b434f78ea2e7a8df67614c40bc5ac4f00aeecba2`
- Сертификат подписи (SHA-256): `4da30ca5b688f1795d6ada2587d0c20dc025f127409e3d014f6ee6e6381544ad`
- Манифест обновлений: [update.json](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/latest/download/update.json)
- Для обновлений есть зеркало на GitFlic: если GitHub недоступен, приложение 1.6.3 и новее берёт обновление оттуда.

---

Official **VPN Hybrid** APK builds for Android 8.0–15 (arm64-v8a). The app checks this repository itself and offers updates.

**Latest version: v1.6.19**
- Download: [latest release](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/latest) → `VPN_Hybrid_1.6.19_release.apk`
- Direct link: [VPN_Hybrid_1.6.19_release.apk](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/download/v1.6.19/VPN_Hybrid_1.6.19_release.apk) · [v1.6.19 release page](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/tag/v1.6.19)

## What's new in v1.6.19

- Subscriptions update even when VPN is off. If the panel does not open directly on this network, the app briefly downloads the subscription through a saved server and then closes that path.
- A failed update does not wipe the server list.

## Features

- **Subscription refresh:** a "Refresh" button on every subscription and "Refresh all subscriptions" (Servers tab and Settings), automatic refresh when the app opens.
- **11 protocols:** VLESS (REALITY, TLS, WS, gRPC, HTTPUpgrade, XHTTP), VMess, Trojan, Shadowsocks (including SS-2022), Hysteria2 and Hysteria v1, TUIC v5, WireGuard, AnyTLS, SOCKS5 and HTTP(S) proxies.
- **Happ / Xray JSON and HWID bot subscriptions:** subscriptions from Telegram VPN bots and Remnawave / Marzban panels, including Happ-only bots. The app identifies as Happ and sends standard device headers (`x-hwid`, `x-device-os`, `x-ver-os`, `x-device-model`); placeholder nodes such as "This app is not supported" are not treated as servers.
- **Double VPN:** a two-server chain.
- **RU bypass and ad blocking.**
- **Russian / English** UI with instant language switch.
- Speedometer, IP check, Quick Settings tile, QR and clipboard import, in-app updates.

## File check

- SHA-256 of `VPN_Hybrid_1.6.19_release.apk`: `250697451f91e735fe3e0794b434f78ea2e7a8df67614c40bc5ac4f00aeecba2`
- Signing certificate (SHA-256): `4da30ca5b688f1795d6ada2587d0c20dc025f127409e3d014f6ee6e6381544ad`
- Update manifest: [update.json](https://github.com/max-vibe-mod/vpn-hybrid-releases/releases/latest/download/update.json)
- An update mirror on GitFlic exists: if GitHub is unreachable, app 1.6.3 and newer gets the update from there.