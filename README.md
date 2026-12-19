<p align="center"><img src="docs/apx-mark.png" alt="APX Proxy astronaut logo" width="104"></p>
<h1 align="center">APX Proxy</h1>
<p align="center"><strong>Proxy routing for Android apps and websites</strong></p>
<p align="center">Like the project? <a href="https://donate.stream/kbastronavt">Support the author</a></p>
<p align="center"><strong><a href="https://github.com/zedkam/APXProxy/releases/latest">Download for Android</a></strong> · <a href="README.ru.md">Русский</a></p>

APX Proxy lets you decide which apps and websites on your phone use a proxy and which connect directly. You can route AI apps such as ChatGPT, Claude, and Gemini through a proxy you trust and keep other apps on your regular connection.

<p align="center">
  <img src="docs/screenshots/apx-home.png" alt="APX Proxy home screen with the connection button" width="214">
  <img src="docs/screenshots/apx-proxies.png" alt="HTTP and SOCKS5 proxies in a sample configuration" width="214">
  <img src="docs/screenshots/apx-rules.png" alt="Rules with direct routing and a backup proxy" width="214">
</p>

## What you can configure

- **Split tunneling by app or website.** Set a route for an app, a domain, or a domain within selected apps. When several rules match, the lowest one wins.
- **Your own proxy connections.** Add HTTP CONNECT, HTTPS CONNECT, or SOCKS5 proxies from your provider or your own server. Use IPv4, IPv6, or a hostname.
- **Backup proxies.** If the primary proxy fails, APX tries the backups in order for new connections. If none are available, APX blocks traffic for that rule by default.
- **Separate profiles.** Switch between sets of rules, set DNS over HTTPS for proxied traffic, and transfer proxies and rules between devices with a JSON file.

## Install on Android

1. Download the APK under **Assets** in the [latest release](https://github.com/zedkam/APXProxy/releases/latest). You need Android 10 or later on an `arm64-v8a` or `x86_64` device.
2. Open the APK and follow the Android installation prompts.
3. In **Прокси** (Proxies), add your proxy address, port, and protocol. Enter a username and password if your proxy requires them.
4. In **Правила** (Rules), tap **+**, choose an app or enter a domain, then select the proxy as its route.
5. On the home screen, tap **Включить** (Enable) and approve the Android VPN request.

For quick access from the notification shade, edit Android's Quick Settings and add the **APX** tile.

## Using a proxy for AI apps

Add an app rule for ChatGPT, Claude, or Gemini and assign your proxy. To route an AI website in your browser, add a domain rule for that site. APX uses your proxy connection, so access to each service depends on the proxy and the service.

## Updates and backups

- To check for updates, open **Настройки → Обновления** (Settings → Updates). APX verifies the APK signature before offering to install it. Your proxies and profiles carry over, and the connection may pause briefly during installation.
- To move a setup to another phone, use **Настройки → Экспорт настроек** (Settings → Export settings) and import the JSON file on the second device. Proxy exports can contain usernames and passwords in plain text.

Developed by **Проект А2**. [Company website](https://project-a2.ru/) · [Discuss a development project](https://project-a2.ru/services/android-development/#contact)
