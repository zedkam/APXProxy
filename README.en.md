<h1 align="center">
  <img src="docs/apx-promo.webp" alt="APX Proxy" width="1000">
</h1>
<p align="center"><strong>An Android proxy client with a route for every app and website</strong></p>
<p align="center">Like the project? <a href="https://donate.stream/kbastronavt">Support the author</a></p>
<p align="center"><strong><a href="https://github.com/zedkam/APXProxy/releases/latest">Download for Android</a></strong> · <a href="README.md">Русский</a></p>

APX Proxy started out as a tool for development and grew into a full Android proxy client.

**Put ChatGPT and Claude on one proxy and YouTube on another. Leave Telegram and your banking app on your regular connection.** Save that setup as a single profile. Tap Enable and those routes run side by side on the same phone.

## 🔀 Give apps and websites their own routes

Give AI apps on Android their own proxies. Say you open Gemini in Chrome. Add its domain, limit the rule to Chrome, and pick a separate route for the Gemini app if you use it too. You can set up routes for **ChatGPT, Claude, and Grok** the same way.

A site rule can cover multiple domains, include subdomains, and use wildcards. When more than one rule matches, the lowest match in the list wins. Drag a specific rule below a broader one to give it priority. The All traffic rule routes everything else directly by default. Turn it off to block connections that match no rule. If Android's settings allow it, apps whose traffic always goes direct use the phone's network outside the tunnel. Access to individual services depends on your proxy and the service's own rules. [ChatGPT supported regions](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories)

<p align="center">
  <img src="docs/screenshots/apx-home.png" alt="APX Proxy home screen with the connection button" width="214">
  <img src="docs/screenshots/apx-proxies.png" alt="HTTP and SOCKS5 proxies in a sample configuration" width="214">
  <img src="docs/screenshots/apx-rules.png" alt="Rules with direct routing and a backup proxy" width="214">
</p>

## 🗂️ Keep a profile for work, home, and travel

Keep your work routes together and build a separate setup for home or a trip. Switch between them with a tap in Rules → Profiles. Each profile has its own rule order, backups, and DNS. Copy a profile you already use and swap out the routes you want to try.

## 🔄 Give each route a fallback

Your work proxy and your video proxy can have completely different backup lists. When the main proxy goes down, APX tries the backups in your order for new connections.

If the entire list is unavailable, APX blocks traffic for that rule by default. Apps on a direct route keep their regular connection. You can also allow direct connections in Settings when all proxies for a route explicitly refuse a connection.

## 🛰️ Bring your own proxies

Use a proxy on your own server or add one from a provider. APX supports **HTTP CONNECT, HTTPS CONNECT, and SOCKS5**, with hostnames, IPv4, or IPv6 and optional credentials. Use a direct route or a SOCKS5 server with UDP support for UDP traffic.

Give each proxy a name and an icon so you can pick it out in a rule. The list shows whether the port is reachable. Open a proxy to see how long it took to connect. Saved credentials are encrypted on your phone.

## 🛠️ Set up a proxy on your server from your phone

Open Proxies → Create proxy to set up Tinyproxy over SSH on a Debian 12 or Ubuntu 24.04 LTS server running systemd on x86_64 or ARM64. APX checks the server key fingerprint before sending your SSH password. Installation requires root or passwordless sudo on the server. Enter the public IPv4 address your phone connects from, and APX adds the new proxy to your list. You can leave the installer running in the background and get the result in a notification.

If Cloudflare WARP is already running on your server in local proxy mode and curl is installed, you can add a second proxy that exits through WARP on a separate port. The server generates a password for each proxy. You can check and restart the service over SSH from APX. [Cloudflare WARP local proxy mode](https://developers.cloudflare.com/cloudflare-one/team-and-resources/devices/cloudflare-one-client/configure/modes/#local-proxy-mode)

## 🌐 Pick a DNS server for each profile

In Auto mode, the proxy resolves the site name. You can also choose Google Public DNS or enter your own DNS over HTTPS address under Settings → Proxy DNS. APX sends the DoH request through the proxy selected by the rule and tries its backup if needed. Direct routes use Android's DNS.

## 🔎 See where a connection went

If a site hangs, open the Log. You can see which app made the connection, which route APX chose, and why a request was blocked. Switch to Errors to find failed connections faster.

You can get alerts when a proxy goes down or comes back. There's a switch for the connection log in Settings, too.

## 📦 Share a rule or move your whole setup

Send a ready-made route from its rule card. The other phone can add it to the current profile once its proxies are in place.

On a new phone, import a JSON file with your proxies and profiles to bring over the whole setup. You can also export rules on their own, a single proxy, or your whole proxy list. Use JSON for importing and TXT for opening the file and reading the connection details. Files with proxy settings can contain usernames and passwords in plain text.

## ⚡ Start from the home screen or Quick Settings

Add the APX tile to Android Quick Settings to toggle the connection from the notification shade. You can turn on a disconnect confirmation for the button on the app's home screen. APX settings link to Android's always-on VPN settings and offer help with startup and background activity.

Pick a light, dark, or system theme. The in-app guide has screenshots for setting up routes, DNS, and a server.

## ⬆️ Update from the app

When APX finds a new release on GitHub, it shows the version on the home screen and can send a notification. Open Settings → Updates to check manually. APX verifies the APK signature before passing it to Android for installation. Once Android finishes, you can get back to your saved profiles and proxies.

If APX was active, Android pauses the connection during installation. APX reconnects after the update if it still has Android's VPN permission.

## Get started on Android

1. Download the APK under **Assets** in the [latest release](https://github.com/zedkam/APXProxy/releases/latest). You need Android 10 or later on an `arm64-v8a` or `x86_64` device.
2. Open the APK and confirm installation in Android.
3. In **Proxies** (Прокси), add a connection you already have or create one on your server.
4. In **Rules** (Правила), tap **+**, choose an app or a site, and assign a route. Add backup proxies to that same rule if you have them.
5. Tap **Enable** (Включить) and approve the Android VPN prompt so APX can apply your routing rules. [Android VPN permissions](https://developer.android.com/develop/connectivity/vpn#user_experience)

In APX Proxy 0.5.31, go to **Settings → Language** to choose English, Russian, Spanish, or **System default**. APX uses English when none of Android's preferred languages is available.

Developed by **Проект А2**. [Company website](https://project-a2.ru/) · [Discuss a development project](https://project-a2.ru/services/android-development/#contact)
