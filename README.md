# Bigshot Minds™ PWA and Android fallback

The canonical installation page remains:
https://ndarwin-hub.github.io/bigshot-minds-pwa/

The single Install button uses the browser's native PWA prompt when available. If an Android browser does not expose that prompt, the same button downloads the Android WebView APK from:
https://ndarwin-hub.github.io/bigshot-minds-pwa/downloads/BigshotMinds.apk

The APK loads the canonical PWA URL directly in Android WebView. It does not copy or redesign the page; the page's live HTML, CSS, assets, and content are served from the same URL. The launcher icon is fetched from the PWA's existing icons/icon-512.png asset during the build.

The Pages workflow builds the APK and deploys it with the PWA. Android 5.0+ is the declared minimum (API 21); actual compatibility depends on the device's installed Android System WebView. APK installation still requires the user to approve Android's install confirmation.

The APK is a WebView shell, so online access is required to load the canonical URL and the current page. Google Sites remains the external content destination linked from the PWA page.
