![CUYARA Banner](https://capsule-render.vercel.app/api?type=waving&height=240&color=0:09090B,35:8B2BE2,75:E92E9A,100:09090B&text=CUYARA&fontSize=76&fontColor=FFFFFF&fontAlignY=38&desc=WHATSAPP%20AUTOMATION%20FOR%20ANDROID&descAlignY=58&animation=fadeIn)

<div align="center">

# CUYARA

### Android WhatsApp Multi-Device Automation

**One application. Multiple accounts. Independent automation.**

[![Android](https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)
[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)](https://developer.android.com/compose)
[![Node.js](https://img.shields.io/badge/Runtime-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Baileys](https://img.shields.io/badge/WhatsApp-Baileys-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://github.com/WhiskeySockets/Baileys)
[![Development](https://img.shields.io/badge/Status-Under%20Development-E92E9A?style=for-the-badge)](https://github.com/itsme-cuya/CURAYA-MD)

[**DOWNLOAD RELEASES**](https://github.com/itsme-cuya/CURAYA-MD/releases) · [**SOURCE REPOSITORY**](https://github.com/itsme-cuya/curaya) · [**DEVELOPER**](https://github.com/itsme-cuya)

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=2800&pause=900&color=E92E9A&center=true&vCenter=true&width=650&lines=Built+for+Android.;Designed+for+multiple+WhatsApp+accounts.;Independent+sessions.+Independent+lifecycles.;Automation+meets+modern+mobile+experience." alt="CUYARA animated tagline" />

</div>

---

## 01 — About the Project

**CUYARA** is an Android-focused WhatsApp automation project designed to bring bot management, account connectivity, and automation capabilities into one mobile application.

Instead of requiring users to manage separate bot environments, CUYARA is being developed around a centralized Android dashboard with an integrated automation runtime.

The project combines a native Android application architecture with a Node.js runtime and Baileys-based WhatsApp connectivity.

Its primary direction is to make WhatsApp automation easier to manage directly from an Android device.

### Project Philosophy

- **Mobile First** — designed around the Android experience.
- **Multi-Account** — designed to manage multiple WhatsApp accounts concurrently.
- **Isolation** — each account should have independent sessions and runtime resources.
- **Modularity** — automation components should remain maintainable and extensible.
- **User Control** — account operations and session management should be explicit.
- **Modern Experience** — a clean, responsive interface with a premium dark visual identity.

## 02 — Core Capabilities & Architecture Goals

The following describes the intended product architecture. It does not imply that every capability is already available in a verified public release.

| Component | Description |
|---|---|
| Android Application | Native Android application interface |
| Multi-Account Manager | Centralized management of multiple bot accounts |
| Independent Connections | Separate WhatsApp socket and lifecycle per account |
| Session Management | Account-specific authentication and session storage |
| Pairing Management | Independent account pairing and reconnection |
| Runtime Integration | Node.js execution within the Android application |
| WhatsApp Connectivity | Baileys-based connection architecture |
| Command Architecture | Modular command and plugin integration |
| Account Controls | Individual start, stop, reconnect, and logout operations |
| Session Deletion | Account-scoped session removal with confirmation |
| Runtime Dashboard | Account status and operational information |

### Multi-Account Architecture

A major architectural objective of CUYARA is concurrent multi-account operation.

Each WhatsApp account is intended to maintain its own isolated resources:

- Connection socket.
- Authentication credentials.
- Session storage.
- Account configuration.
- Runtime context.
- Database and cache.
- Event listeners.
- Connection lifecycle.

This separation is important: operations on one account should not unexpectedly interrupt another account.

### Account Session Management

CUYARA is designed around individual session controls.

Deleting a session should only affect the selected account. It should not clear the entire application data or remove the sessions of other accounts.

A deleted account will need to pair again through a new QR session.

## 03 — Technology Stack

| Technology | Role |
|---|---|
| Kotlin | Native Android development |
| Jetpack Compose | Declarative Android UI |
| Material 3 | Modern interface components |
| Javet | Java-to-Node.js runtime integration |
| Node.js | JavaScript automation runtime |
| Baileys | WhatsApp Web connectivity |
| Android ARM64 | Target native runtime architecture |
| Gradle | Android build system |

### Application Identity

| Property | Value |
|---|---|
| Application Name | CUYARA |
| Application ID | `com.cuyara.android` |
| Platform | Android |
| UI Framework | Jetpack Compose |
| Design System | Material 3 |
| Runtime Direction | Node.js + Baileys |
| Target Architecture | ARM64 (`arm64-v8a`) |

## 04 — User Interface & Visual Identity

CUYARA uses a premium dark interface concept with magenta and purple accents.

The visual direction is intended to provide a consistent experience across the dashboard, account management, settings, and runtime console.

**Primary visual palette**

| Color | Hex |
|---|---|
| Background | `#09090B` |
| Surface | `#141217` |
| Elevated Surface | `#1C1720` |
| Primary Accent | `#E92E9A` |
| Accent Hover | `#F44BAA` |
| Primary Text | `#F6F2F6` |
| Secondary Text | `#AAA1AC` |
| Success | `#35C98A` |
| Warning | `#F0B44D` |
| Error | `#F06476` |

The design prioritizes readability, clear account status indicators, and accessible controls.

## 05 — Project Structure & Repositories

CUYARA separates its public distribution channel from its private development source.

| Repository | Purpose | Access |
|---|---|---|
| [CURAYA-MD](https://github.com/itsme-cuya/CURAYA-MD) | Public releases, APK distribution, changelogs, and documentation | Public |
| [curaya](https://github.com/itsme-cuya/curaya) | Main development source and application workspace | Private |

**Important:** The public repository is the distribution point. It is not intended to replace the private development workspace.

## 06 — Download & Installation

<div align="center">

### Get CUYARA

[![Download Latest Release](https://img.shields.io/badge/DOWNLOAD-LATEST%20RELEASE-E92E9A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/itsme-cuya/CURAYA-MD/releases)

**Official public release repository**

[Open all releases](https://github.com/itsme-cuya/CURAYA-MD/releases)

</div>

### Installation Guide

1. Open the official Releases page.
2. Select the release you want to download.
3. Download the APK asset provided in that release.
4. Open the downloaded APK on your Android device.
5. Allow installation from the relevant source if Android requests permission.
6. Complete installation and launch CUYARA.

Only install packages obtained from the official repository.

> If no release APK has been published, the application is not yet available for public installation.

## 07 — Development & Release Status

CUYARA is under active development.

This public repository is intended to document verified releases and their changes.

| Development Area | Current Documentation Status |
|---|---|
| Android application foundation | Development target |
| Native UI | Development target |
| Multi-account architecture | Required architecture |
| Independent session management | Required architecture |
| Node.js runtime integration | Integration target |
| Baileys connectivity | Integration target |
| Release distribution | Published through GitHub Releases |

Actual implementation and testing status should be determined from the corresponding release notes and verified builds.

### Release History

See the official [Releases](https://github.com/itsme-cuya/CURAYA-MD/releases) page for available versions, downloadable packages, and changes.

## 08 — Developer

<div align="center">

![Developer Banner](https://capsule-render.vercel.app/api?type=rounded&height=130&color=0:17121F,50:8B2BE2,100:E92E9A&text=ITSME.CUYA&fontSize=42&fontColor=FFFFFF&animation=fadeIn)

### SURYA ALFARIZKY

**Independent Developer · ITSME.CUYA**

Indonesia

Building Android applications, automation tools, and digital projects with a focus on practical functionality and thoughtful engineering.

[![GitHub](https://img.shields.io/badge/GitHub-itsme--cuya-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/itsme-cuya)
[![Instagram](https://img.shields.io/badge/Instagram-@itsme.cuya-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/itsme.cuya/)
[![TikTok](https://img.shields.io/badge/TikTok-@itsme.cuya-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://www.tiktok.com/@itsme.cuya)
[![YouTube](https://img.shields.io/badge/YouTube-ITSME.CUYA-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@ITSME-CUYA)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-Contact-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/628172300004)

</div>

## 09 — Community, Feedback & Support

Found a problem or have an idea to improve CUYARA?

You can use the following channels:

- **Bug Reports:** [GitHub Issues](https://github.com/itsme-cuya/CURAYA-MD/issues)
- **Release Updates:** [GitHub Releases](https://github.com/itsme-cuya/CURAYA-MD/releases)
- **Developer Profile:** [GitHub @itsme-cuya](https://github.com/itsme-cuya)
- **Direct Contact:** [WhatsApp](https://wa.me/628172300004)

When reporting a bug, include the application version, Android version, a clear description, and relevant logs where possible. Do not share WhatsApp authentication credentials, session files, private keys, or personal message contents.

## 10 — Disclaimer & Responsible Use

CUYARA is an independent software project. It is not affiliated with, endorsed by, or officially associated with WhatsApp or Meta Platforms, Inc.

WhatsApp is a trademark of Meta Platforms, Inc.

Users are responsible for how they configure and use automation features. Please respect applicable laws, platform terms, and the privacy of other people.

The project should not be used for spam, harassment, unauthorized access, or other abusive activities.

## 11 — License & Distribution

License and redistribution terms will be specified when the project license is finalized.

Until then, do not assume that the source code, application binaries, branding, or other project assets are freely licensed for redistribution or commercial use.

---

<div align="center">

![Footer](https://capsule-render.vercel.app/api?type=waving&height=150&section=footer&color=0:09090B,40:8B2BE2,80:E92E9A,100:09090B)

### CUYARA

**Built with passion. Designed for mobile automation.**

Created by **SURYA ALFARIZKY — ITSME.CUYA**

[GitHub](https://github.com/itsme-cuya) · [Releases](https://github.com/itsme-cuya/CURAYA-MD/releases) · [Instagram](https://www.instagram.com/itsme.cuya/)

<sub>© 2026 ITSME.CUYA. All rights reserved, subject to the project's finalized license.</sub>

</div>
