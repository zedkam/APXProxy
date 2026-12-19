<h1 align="center">
  <img src="docs/apx-promo.webp" alt="APX Proxy" width="1000">
</h1>
<p align="center"><strong>An Android proxy client with a route for every app and website</strong></p>
<p align="center">Like the project? <a href="https://donate.stream/kbastronavt">Support the author</a></p>
<p align="center"><strong><a href="https://github.com/zedkam/APXProxy/releases/latest">Download for Android</a></strong> · <a href="README.md">Русский</a></p>

APX Proxy started as a developer tool and grew into a full-featured proxy client for Android.

**Put ChatGPT and Claude on one proxy and YouTube on another. Leave Telegram and your banking app on your regular connection.** Save those routes in one profile and tap Enable. They all run at the same time.

## 🔀 Give apps and websites their own routes

Give AI apps on Android their own proxies. Say you open Gemini in Chrome. Add its domain, limit the rule to Chrome, and pick a separate route for the Gemini app if you use it too. You can set up routes for **ChatGPT, Claude, and Grok** the same way.

A site rule can cover multiple domains, include subdomains, and use wildcards. When several rules match, the one lowest in the list wins. Drag a specific rule below a broader one to give it priority.

The All traffic rule sends everything else over your regular connection. Turn it off to block connections that match no rule. If an app always routes directly and Android allows it, the app connects outside the tunnel. Access to each AI service depends on your proxy and the service's own rules. [ChatGPT supported regions](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)

<p align="center">
  <img src="docs/apx-routes.webp" alt="Routes from one phone branch to separate proxies and a direct connection" width="1000">
</p>

Screenshots show APX Proxy 0.5.31 in English with sample profiles.

<p align="center">
  <img src="docs/screenshots/en/home.webp" alt="APX Proxy home screen with the Enable button" width="207">
  <img src="docs/screenshots/en/rules.webp" alt="Work profile with rules for apps and websites" width="207">
  <img src="docs/screenshots/en/site-rule.webp" alt="Website rule with domains and an app restriction" width="207">
</p>

<p align="center">
  <img src="docs/screenshots/en/app-rule.webp" alt="Rule that sends an app through a direct connection" width="207">
  <img src="docs/screenshots/en/choose-apps.webp" alt="App picker with a search field" width="207">
</p>

## 🗂️ Keep a profile for work, home, and travel

Keep your work routes together and build a separate setup for home or a trip. Switch between them with a tap in Rules → Profiles. Each profile has its own rule order, backups, and DNS. Copy a profile you already use and swap out the routes you want to try.

<p align="center">
  <img src="docs/screenshots/en/profiles.webp" alt="Profile list with Work selected" width="207">
</p>

## 🔄 Give each route a fallback

Your work proxy and your video proxy can each have their own backups. If the main proxy goes down, APX tries the backups for new connections in the order you set.

If every proxy on a route is unavailable, APX blocks traffic for that rule by default. Apps on a direct route keep their regular connection. You can allow direct TCP connections in Settings when every proxy on the route explicitly refuses the connection.

<p align="center">
  <img src="docs/apx-backup.webp" alt="An astronaut watches two relay nodes as the backup stays lit" width="1000">
</p>

<p align="center">
  <img src="docs/screenshots/en/route.webp" alt="A rule with a primary proxy and a backup" width="207">
</p>

## 🛰️ Bring your own proxies

Use a proxy on your own server or add one from a provider. APX supports **HTTP CONNECT, HTTPS CONNECT, and SOCKS5**. Enter a hostname or an IPv4 or IPv6 address, and add credentials if your proxy requires them. For UDP traffic, use a direct route or a SOCKS5 server that supports UDP.

Give each proxy a name and an icon so you can pick it out in a rule. The list shows whether the port is reachable. Open a proxy to see how long APX took to connect. APX encrypts saved credentials and stores them on your phone.

<p align="center">
  <img src="docs/screenshots/en/proxies.webp" alt="Proxy list with HTTP, HTTPS, and SOCKS5 connections" width="207">
  <img src="docs/screenshots/en/proxy-detail.webp" alt="Proxy detail screen with status and connection check" width="207">
</p>

## 🛠️ Set up a proxy on your server from your phone

Open Proxies → Create proxy to set up Tinyproxy over SSH on a Debian 12 or Ubuntu 24.04 LTS server running systemd on x86_64 or ARM64. APX checks the server key fingerprint before sending your SSH password. Installation requires root or passwordless sudo on the server. Enter the public IPv4 address your phone connects from, and APX adds the new proxy to your list. You can leave the installer running in the background and get the result in a notification.

If Cloudflare WARP is already running on your server in local proxy mode and curl is installed, you can add a second proxy that exits through WARP on a separate port. The server generates a password for each proxy. You can check and restart the service over SSH from APX. [Cloudflare WARP local proxy mode](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/modes/#local-proxy-mode)

<p align="center">
  <img src="docs/screenshots/en/help-setup.webp" alt="Guide to installing a proxy on your own server" width="207">
</p>

## 🌐 Pick a DNS server for each profile

In Auto mode, the proxy looks up the site's IP address. For any profile, choose Google Public DNS or enter your own DNS over HTTPS address under Settings → Proxy DNS. APX sends the DoH request through the proxy in your rule and tries a backup from that same rule if needed. Direct routes use Android's DNS.

<p align="center">
  <img src="docs/screenshots/en/dns.webp" alt="DNS settings for the Work profile" width="207">
  <img src="docs/screenshots/en/dns-custom.webp" alt="Field for a custom DNS over HTTPS address" width="207">
</p>

## 🔎 See where a connection went

If a site hangs, open the Log to see which app tried to connect and where APX sent it. If APX blocked the request, you'll see why. Filter by Errors to find failed connections faster.

Turn on alerts to find out when a proxy goes down or comes back. You can also turn off the connection log in Settings.

<p align="center">
  <img src="docs/screenshots/en/journal.webp" alt="Connection log with the Errors filter" width="207">
  <img src="docs/screenshots/en/journal-detail.webp" alt="Connection detail showing the route" width="207">
  <img src="docs/screenshots/en/notifications.webp" alt="Toggles for proxy outage and recovery alerts" width="207">
</p>

## 📦 Share a rule or move your whole setup

Share a route from its rule card. On the other phone, add it to the current profile once the proxies it uses are in the list.

On a new phone, import a JSON file with your proxies and profiles to bring over the whole setup. You can also export rules on their own, a single proxy, or your whole proxy list. Use JSON for importing and TXT for opening the file and reading the connection details. Files with proxy settings can contain usernames and passwords in plain text.

<p align="center">
  <img src="docs/screenshots/en/export.webp" alt="Options for exporting proxies and rules" width="207">
  <img src="docs/screenshots/en/export-proxies.webp" alt="Proxy selection with JSON and TXT formats" width="207">
  <img src="docs/screenshots/en/share.webp" alt="Options for sharing settings" width="207">
</p>

## ⚡ Start from the home screen or Quick Settings

Add the APX tile to Android Quick Settings to toggle the connection from the notification shade. Turn on confirmation if you want APX to ask before disconnecting from the home screen. APX settings link to Android's always-on VPN settings and to help with startup and background activity.

Pick a light, dark, or system theme. The in-app guide has screenshots for setting up routes, DNS, and a server.

<p align="center">
  <img src="docs/screenshots/en/settings-device.webp" alt="Android settings, notifications, help, and updates" width="207">
  <img src="docs/screenshots/en/theme.webp" alt="Light, dark, and system theme options" width="207">
  <img src="docs/screenshots/en/help.webp" alt="In-app guide to proxies, profiles, and rules" width="207">
</p>

<p align="center">
  <img src="docs/screenshots/en/always-on.webp" alt="Instructions for enabling an always-on connection" width="207">
  <img src="docs/screenshots/en/background.webp" alt="Help with startup and background activity" width="207">
</p>

## ⬆️ Update from the app

When APX finds a new release on GitHub, it shows the version on the home screen and can send a notification. Open Settings → Updates to check manually. APX verifies the APK signature before passing it to Android for installation. Once Android finishes, you can get back to your saved profiles and proxies.

If APX was active, Android pauses the connection during installation. APX reconnects after the update if it still has Android's VPN permission.

<p align="center">
  <img src="docs/screenshots/en/updates.webp" alt="APX Proxy update screen" width="207">
  <img src="docs/screenshots/en/about.webp" alt="About APX Proxy and its developer" width="207">
</p>

## Where to start

1. Download the APK under **Assets** in the [latest release](https://github.com/zedkam/APXProxy/releases/latest). You need Android 10 or later on an `arm64-v8a` or `x86_64` device.
2. Open the APK and confirm installation in Android.
3. In **Proxies**, add a connection you already have or create one on your server.
4. In **Rules**, tap **+**, choose an app or a site, and assign a route. Add backup proxies to that same rule if you have them.
5. Tap **Enable** and approve the Android VPN prompt so APX can apply your routing rules. [Android VPN permissions](https://developer.android.com/develop/connectivity/vpn#user_experience)

In APX Proxy 0.5.31, go to **Settings → Language** to choose English, Russian, Spanish, or **System default**. APX uses English when none of Android's preferred languages is available.

<p align="center">
  <img src="docs/screenshots/en/settings.webp" alt="Settings for language, theme, and DNS" width="207">
  <img src="docs/screenshots/en/language.webp" alt="Language menu with English selected" width="207">
</p>

Developed by **Проект А2**. [Company website](https://project-a2.ru/) · [Discuss a development project](https://project-a2.ru/services/android-development/#contact)
