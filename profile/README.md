<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-white.png">
  <img src="assets/logo-dark.png" alt="Winvestour" width="260">
</picture>

<br><br>

<img src="assets/hero.webp" alt="Keep buzzing." width="820">

<br><br>

**We build software, games and stories, end to end: from the first idea to the final release.**<br>
AI is our toolbox; the craft is ours.

<br>

<a href="https://www.winvestour.com"><img src="https://img.shields.io/badge/winvestour.com-0072CE?style=for-the-badge" alt="winvestour.com" height="40"></a>&nbsp;
<a href="https://play.google.com/store/apps/dev?id=8823131376002507137"><img src="https://img.shields.io/badge/Google_Play-Winvestour-414141?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play — Winvestour" height="40"></a>

</div>

<br>

## Our apps

Four apps, each focused on one job. One Winvestour account works across all of them.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/icon-wommerce.png" width="48" align="left" alt=""><b>&nbsp;Wommerce</b><br>
      Online store, products, orders, shipping and POS. A multilingual storefront with its own mobile app. Every plan starts with a 7-day free trial.<br>
      <a href="https://www.winvestour.com/wommerce">Website</a> · <a href="https://play.google.com/store/apps/details?id=com.winvestour.commerce">Google Play</a> · <a href="https://github.com/Winvestour/wommerce">Repository</a>
    </td>
    <td width="50%" valign="top">
      <img src="assets/icon-wocial.png" width="48" align="left" alt=""><b>&nbsp;Wocial</b><br>
      Plan, create and publish social media content with AI, on autopilot or with your approval on every post.<br>
      <a href="https://www.winvestour.com/wocial">Website</a> · <a href="https://play.google.com/store/apps/details?id=com.winvestour.social">Google Play</a> · <a href="https://github.com/Winvestour/wocial">Repository</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="assets/icon-winfluencers.png" width="48" align="left" alt=""><b>&nbsp;Winfluencers</b><br>
      Earn commission on sales made with your own coupon code, including recurring renewals. Free to join.<br>
      <a href="https://www.winvestour.com/winfluencers">Website</a> · <a href="https://play.google.com/store/apps/details?id=com.winvestour.influencer">Google Play</a> · <a href="https://github.com/Winvestour/winfluencers">Repository</a>
    </td>
    <td width="50%" valign="top">
      <img src="assets/icon-wellers.png" width="48" align="left" alt=""><b>&nbsp;Wellers</b><br>
      Resell Winvestour products, manage your client portfolio and earn on every sale and renewal. Free to join.<br>
      <a href="https://www.winvestour.com/wellers">Website</a> · <a href="https://play.google.com/store/apps/details?id=com.winvestour.reseller">Google Play</a> · <a href="https://github.com/Winvestour/wellers">Repository</a>
    </td>
  </tr>
</table>

<br>

## Built on one platform

| | | |
|---|---|---|
| ✨ **AI built in**<br>Text, images and content planning inside the apps. | 🌐 **Up to 33 languages**<br>Stores open in the visitor's language, right-to-left included. | 🔗 **Your own domain**<br>Connect a domain or buy one; hosting and SSL included. |
| 💳 **Secure payments**<br>Card details never reach our servers; payments are processed by Stripe. | 🔑 **One account**<br>Sign in once and use any of the four apps. | 🛡️ **Your data stays yours**<br>Export your data or delete your account whenever you want. |

<br>

## Download

The apps run on Android, Windows, Linux and in the browser. Android builds are on Google Play (or as a direct APK); Windows and Linux installers are built in the open from the repositories below and published on each repository's Releases page.

| App | Android | Windows | Linux | Source |
|---|---|---|---|---|
| **Wommerce** | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.commerce) · [APK](https://www.winvestour.com/downloads/Wommerce.apk) | [.exe](https://www.winvestour.com/downloads/Wommerce-Setup-x64.exe) | [.deb](https://www.winvestour.com/downloads/Wommerce.deb) | [Releases](https://github.com/Winvestour/wommerce/releases) |
| **Wocial** | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.social) · [APK](https://www.winvestour.com/downloads/Wocial.apk) | [.exe](https://www.winvestour.com/downloads/Wocial-Setup-x64.exe) | [.deb](https://www.winvestour.com/downloads/Wocial.deb) | [Releases](https://github.com/Winvestour/wocial/releases) |
| **Winfluencers** | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.influencer) · [APK](https://www.winvestour.com/downloads/Winfluencers.apk) | [.exe](https://www.winvestour.com/downloads/Winfluencers-Setup-x64.exe) | [.deb](https://www.winvestour.com/downloads/Winfluencers.deb) | [Releases](https://github.com/Winvestour/winfluencers/releases) |
| **Wellers** | [Google Play](https://play.google.com/store/apps/details?id=com.winvestour.reseller) · [APK](https://www.winvestour.com/downloads/Wellers.apk) | [.exe](https://www.winvestour.com/downloads/Wellers-Setup-x64.exe) | [.deb](https://www.winvestour.com/downloads/Wellers.deb) | [Releases](https://github.com/Winvestour/wellers/releases) |

Releases also carry `.msi`, `.rpm` and `.AppImage` packages. Every app also works in the browser at [www.winvestour.com](https://www.winvestour.com), with the same account and the same data.

## What's in these repositories

The repositories in this organization are the **native desktop shells** of each app: small [Tauri v2](https://tauri.app) windows (about 2 MB) that open the live web app, with a branded title bar, single-instance behaviour and remembered window state. They contain no application logic, no secrets and no telemetry, and are published under the MIT license so anyone can audit exactly what gets installed on their machine. Each repository builds its installers in GitHub Actions on every tagged release.

## Frequently Asked Questions

<details><summary><b>Do I need a separate account for each app?</b></summary><br>
No. One Winvestour account works across Wommerce, Wocial, Winfluencers and Wellers. Use the apps you need and ignore the rest.
</details>

<details><summary><b>Which devices do the apps run on?</b></summary><br>
Android phones and tablets, Windows 10/11 and Linux computers, and any modern web browser. Sign in with the same account everywhere and your data stays in sync.
</details>

<details><summary><b>What does it cost?</b></summary><br>
Creating an account is free. Winfluencers and Wellers are free to join. Wommerce and Wocial are paid plans that start with a free trial; every price is published on each app's page at winvestour.com.
</details>

<details><summary><b>Why does Windows warn about an unknown publisher?</b></summary><br>
The Windows installers are not code-signed yet, so Windows SmartScreen may show an "unknown publisher" prompt. The installers are built from the public source in these repositories, so you can check exactly what you are installing.
</details>

<details><summary><b>Can I buy hosting and a domain too?</b></summary><br>
Yes. Domain registration and hosting are purchased from the same dashboard, and renewals are tracked there as well. You never have to manage a server yourself.
</details>

<br>

<div align="center">

## Keep buzzing.

<a href="https://www.winvestour.com"><img src="https://img.shields.io/badge/Visit_winvestour.com-0072CE?style=for-the-badge" alt="Visit winvestour.com" height="40"></a>

<br><br>

[Website](https://www.winvestour.com) · [About](https://www.winvestour.com/about) · [Blog](https://www.winvestour.com/blog) · [Contact](https://www.winvestour.com/contact) · [Privacy](https://www.winvestour.com/privacy) · [Terms](https://www.winvestour.com/terms)

[X](https://x.com/winvestour) · [Instagram](https://instagram.com/winvestour) · [YouTube](https://www.youtube.com/@Winvestour) · [info@winvestour.com](mailto:info@winvestour.com)

<sub>© Winvestour LLC · United States</sub>

</div>
