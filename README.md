# Awesome Offline & Ad-Free Mobile Apps

A curated, zero-hype directory of **clean, ad-free, offline-capable, and open-source mobile apps** for Android and iOS.

Every entry is verified against [AppFungo's hands-on testing methodology](https://appfungo.com/about#methodology) rather than app-store marketing copy. No sponsored placements, no affiliate traps, no "free" apps that watermark your PDFs or ambush you with interstitials.

> **Machine-readable index:** [`data/apps.json`](data/apps.json) · **Testing checklist:** [`METHODOLOGY.md`](METHODOLOGY.md) · **Report an app going bad:** [`CONTRIBUTING.md`](CONTRIBUTING.md)

---

## Selection Criteria (Hard Gates)

1. **Clean & Ad-Free**: Zero banner ads, interstitials, splash ads, or rewarded-ad gates in the recommended build.
2. **Offline-First**: Core tasks work in Airplane Mode without a mandatory account or cloud upload. (Self-hosted clients like Navidrome/Subsonic are included when they support offline caching.)
3. **Permission Hygiene**: Where applicable on Android, we prioritize apps that omit `android.permission.INTERNET` entirely or strictly isolate local files.
4. **Transparent Pricing**: Open source, genuine freeware, honest one-time purchases, or uncrippled free tiers—no surprise subscription walls on basic local exports.

---

## Table of Contents

- [PDF & Document Scanning](#pdf--document-scanning) (9)
- [File Managers](#file-managers) (6)
- [Offline Media & Reading](#offline-media--reading) (24)
- [Privacy & Authenticators](#privacy--authenticators) (7)
- [Communication](#communication) (8)
- [Productivity & Everyday Utilities](#productivity--everyday-utilities) (9)
- [How to Contribute / Report Enshittification](#how-to-contribute--report-enshittification)

---

## PDF & Document Scanning

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **GrapheneOS PDF Viewer** | Android | Sandboxed offline PDF viewer | Open Source (Verify on GitHub) | Omits android.permission.INTERNET; strict Storage Access Framework (SAF) per-file isolation; zero ads or telemetry. | [AppFungo Guide](https://appfungo.com/articles/choose-offline-android-pdf-reader-without-internet) |
| **Fossify Documents Beta** | Android | Offline PDF & document viewer | Open Source (F-Droid / GitHub) | Omits android.permission.INTERNET at manifest level; free, ad-free local document viewing. | [AppFungo Guide](https://appfungo.com/articles/choose-offline-android-pdf-reader-without-internet) |
| **MuPDF** | Android | Lightweight PDF, XPS & EPUB viewer | Open Source (Verify on store) | Omits android.permission.INTERNET for OS-enforced offline rendering; fast and ad-free. | [AppFungo Guide](https://appfungo.com/articles/choose-offline-android-pdf-reader-without-internet) |
| **Opensolr PDF Reader** | Android | Private offline PDF reader | Open Source (Verify on store) | Free, zero ads, zero IAPs, minimal permissions, no account registration required. | [AppFungo Guide](https://appfungo.com/articles/best-free-ad-free-pdf-readers-for-android) |
| **PDF Viewer by djvlk** | Android | Offline PDF viewing & form filling | Free / Verify on store | Zero ads; supports offline PDF form filling, text annotations, and local storage without mandatory cloud sync. | [AppFungo Guide](https://appfungo.com/articles/best-free-ad-free-pdf-readers-for-android) |
| **PocketBook Reader** | Android | PDF reflow & multi-format e-book reader | Freeware (Closed Source) | Ad-free offline library management with PDF reflow, highlights, and optional cloud sync. | [AppFungo Guide](https://appfungo.com/articles/best-free-ad-free-pdf-readers-for-android) |
| **FairScan** | Android | Stateless offline PDF document scanner | Open Source (GitHub / F-Droid) | 100% free and ad-free; zero watermarks, on-device edge detection, no cloud uploads. | [AppFungo Guide](https://appfungo.com/articles/fairscan-vs-oss-document-scanner-android) |
| **OSS Document Scanner** | Android, iOS | Cross-platform PDF scanner & offline OCR | Open Source (GitHub) | Ad-free, watermark-free local PDF creation and offline OCR; no mandatory cloud account. | [AppFungo Guide](https://appfungo.com/articles/fairscan-vs-oss-document-scanner-android) |
| **Genius Scan** | Android, iOS | Mobile document scanner | Freemium (Ad-free local tier) | Free local PDF export without watermarks or account sign-in; optional paid tier for cloud sync and OCR. | [AppFungo Guide](https://appfungo.com/articles/free-microsoft-lens-alternatives-local-pdf) |

## File Managers

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **Total Commander** | Android | Dual-panel Android file manager | Freeware (Zero third-party ads) | Offline dual-panel navigation, zip/unzip/unrar, built-in text editor, and modular LAN/FTP/SFTP/WebDAV plugins. | [AppFungo Guide](https://appfungo.com/articles/best-ad-free-file-manager-apps-android) |
| **Ghost Commander File Manager** | Android | Dual-panel file manager | Open Source (Donation-funded) | Zero ads; offline local management plus optional plugins for FTP, SFTP, SMB, WebDAV, and root mode. | [AppFungo Guide](https://appfungo.com/articles/best-ad-free-file-manager-apps-android) |
| **Amaze File Utilities** | Android | Ad-free storage & media utility | Open Source (Trial -> Paid/Lifetime) | Ad-free open-source companion file utility on Google Play; free trial followed by paid subscription or lifetime option. | [AppFungo Guide](https://appfungo.com/articles/best-ad-free-file-manager-apps-android) |
| **Files by Google** | Android | File manager, PDF viewer & local scanner | Freeware (Pre-installed on many devices) | Ad-free local file browsing, built-in PDF viewing, and local document scanning with no watermarks. | [AppFungo Guide](https://appfungo.com/articles/free-microsoft-lens-alternatives-local-pdf) |
| **Cx File Explorer** | Android, Android TV | Single-pane file manager & storage cleaner | Freeware (Closed Source; Digital Purchases badge, no Contains ads badge) | No "Contains ads" badge and no third-party data sharing on Play Store (collects Firebase analytics/crash diagnostics); local, SMB/FTP/FTPS/SFTP/WebDAV, Recycle bin, and Shizuku `/Android/data` workaround. | [AppFungo Guide](https://appfungo.com/articles/cx-file-explorer-vs-solid-explorer-android) |
| **Solid Explorer** | Android | Dual-pane file manager & AES-256 vault | Freemium (Closed Source; Ad-supported free tier, $0.99–$39.99 Pro IAPs) | Free tier contains ads and third-party data sharing (opt-out in settings); paid Pro removes ads and unlocks AES-256 file encryption, TLS FTP, and dual-pane SMB/SFTP/FTP/WebDAV/root workflows. | [AppFungo Guide](https://appfungo.com/articles/cx-file-explorer-vs-solid-explorer-android) |

## Offline Media & Reading

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **ReadEra** | Android | Offline EPUB, PDF & document reader | Freemium (Ad-free free tier) | 100% ad-free free tier with no IAPs required; works completely offline with zero account setup. | [AppFungo Guide](https://appfungo.com/articles/best-free-epub-reader-android) |
| **Librera Reader (F-Droid / GitHub)** | Android | EPUB & PDF reader with TTS read-aloud | Open Source (Ad-free on F-Droid / GitHub) | Free offline TTS read-aloud, PDF reflow, custom CSS; use F-Droid/GitHub build for ad-free (Play Store free version has ads). | [AppFungo Guide](https://appfungo.com/articles/readera-vs-librera-reader) |
| **Lithium: EPUB Reader** | Android | Minimalist EPUB reader | Freemium (Optional paid Pro license) | Clean offline EPUB reading with highlights and notes; optional paid Pro license adds Google Drive sync and extra themes. | [AppFungo Guide](https://appfungo.com/articles/best-free-epub-reader-android) |
| **Musicolet** | Android | Strictly offline local music player | Freemium (Free core, optional Pro) | Requests zero internet permissions on Android; zero ads, up to 20 queues, built-in EQ; optional Pro for Chromecast. | [AppFungo Guide](https://appfungo.com/articles/best-offline-music-player-android-no-ads) |
| **AIMP for Android** | Android | Audiophile offline music player | Freeware (Zero ads, zero IAPs) | 100% free with zero ads or IAPs; 20-band EQ, ReplayGain, FLAC/APE/OPUS/DSD support, and Samba/WebDAV shares. | [AppFungo Guide](https://appfungo.com/articles/musicolet-vs-aimp-android-offline-music-player) |
| **Oto Music** | Android | Material You offline music player | Freemium (Ad-free core, optional paid) | Zero ads; offline local playback with Android Auto and free Chromecast; optional paid upgrade for multi-band EQ and themes. | [AppFungo Guide](https://appfungo.com/articles/musicolet-vs-oto-music) |
| **Pulsar Music Player** | Android | Lightweight (~2.6 MB) offline music player | Freemium (Ad-free, $3.99 Pro EQ) | Zero ads, gapless playback, smart playlists; optional $3.99 Pro unlocks 5-band equalizer and themes. | [AppFungo Guide](https://appfungo.com/articles/best-offline-music-player-android-no-ads) |
| **Cosmos : Offline Music Player** | iOS | Lossless offline iPhone music player | Open Source (GNU) | Free, zero ads, zero IAPs, Apple Data Not Collected label; plays FLAC/WAV/Opus/DSD with CarPlay and graphic EQ. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-music-player-iphone-no-ads) |
| **Local - Music Player** | iOS, iPadOS | Lightweight (~2 MB) offline music player | Freeware (Optional tip IAP only) | Zero ads, zero subscriptions, Data Not Collected label; supports MP3/AAC/WAV/M3U and synced offline lyrics. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-music-player-iphone-no-ads) |
| **Sonora - Offline Music Player** | iOS | Offline iPhone music player | Freeware (Zero ads, zero IAPs) | Free, zero ads, Data Not Collected label; gapless MP3/AAC/FLAC/WAV playback, tag editing, and AirPlay. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-music-player-iphone-no-ads) |
| **Cassetteur** | iOS | Album-focused lossless music player | Freeware (Zero ads, zero IAPs) | Free, zero ads, Data Not Collected label; plays FLAC/ALAC/WAV/DSD from device folders, iCloud Drive, or USB-C drives. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-music-player-iphone-no-ads) |
| **foobar2000** | iOS, iPadOS | Gapless MP3/FLAC player without iTunes | Freeware (Zero ads, zero IAPs) | Free, zero ads, Data Not Collected label; native MP3/FLAC gapless playback, ReplayGain, FTP and USB File Sharing. | [AppFungo Guide](https://appfungo.com/articles/foobar2000-vs-vlc-iphone-offline-music) |
| **Tempus** | Android | Navidrome / Subsonic client | Open Source (GitHub) | Free, open-source, zero ads; supports offline track caching and Android Auto for self-hosted music servers. | [AppFungo Guide](https://appfungo.com/articles/best-navidrome-subsonic-clients-android-iphone) |
| **Amperfy** | iOS, iPadOS | Navidrome / Ampache iOS client | Open Source (GitHub) | Free, open-source on App Store; supports offline song caching and CarPlay for self-hosted libraries. | [AppFungo Guide](https://appfungo.com/articles/best-navidrome-subsonic-clients-android-iphone) |
| **Spinwell for Navidrome** | iOS, iPadOS | Navidrome / OpenSubsonic client | Freeware (Zero ads) | Free, zero ads, Data Not Collected label; supports offline downloads and interactive synced lyrics. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-music-player-iphone-no-ads) |
| **Symfonium** | Android | Local & self-hosted music player | One-Time Paid ($5.49 USD) | One-time purchase with no subscription or ads; smart offline caching for local files, Navidrome, Jellyfin, and Plex. | [AppFungo Guide](https://appfungo.com/articles/best-navidrome-subsonic-clients-android-iphone) |
| **play:Sub** | iOS, iPadOS | Subsonic / Navidrome iOS streamer | One-Time Paid ($4.99 USD) | One-time $4.99 purchase with no subscription or ads; reliable background offline caching and CarPlay. | [AppFungo Guide](https://appfungo.com/articles/best-navidrome-subsonic-clients-android-iphone) |
| **Just (Video) Player** | Android | Minimalist offline Android video player | Open Source (The Unlicense) | Zero ads, zero tracking, zero IAPs, no data collected; Android 6.0+, system file chooser, AV1/HEVC/HDR10+/Dolby Vision. | [AppFungo Guide](https://appfungo.com/articles/next-player-vs-just-video-player-android) |
| **Next Player** | Android | Native Material offline video player | Open Source (GPL-3.0, GitHub / F-Droid) | Zero ads, zero IAPs, no data collected; Material 3 tree/folder picker, SMB/FTP/SFTP/WebDAV, and FFmpeg/libass ASS/SSA styling. | [AppFungo Guide](https://appfungo.com/articles/next-player-vs-just-video-player-android) |
| **VLC for Android / Mobile** | Android, iOS, iPadOS | Cross-platform offline audio & video player | Open Source (VideoLAN) | 100% free, open-source, zero ads, zero IAPs; plays local/USB media and supports Wi-Fi Sharing on iOS. | [AppFungo Guide](https://appfungo.com/articles/best-free-ad-free-offline-video-players-android) |
| **NOVA Video Player** | Android, Android TV | Local, USB & LAN video player | Open Source (Apache-2.0, GitHub / F-Droid) | Zero ads, no data collected or shared on Play Store; local/USB + SMB/SFTP/FTP/WebDAV/UPnP, TMDb library, libass ASS/SSA, and AC3/DTS passthrough. | [AppFungo Guide](https://appfungo.com/articles/nova-video-player-vs-vlc-android) |
| **Kodi** | Android, Android TV | 10-foot living-room media center | Open Source (GPLv2.0+ / GPLv3.0) | Zero ads, zero IAPs, no data collected; plays local storage, optical discs, and network media. | [AppFungo Guide](https://appfungo.com/articles/best-free-ad-free-offline-video-players-android) |
| **Yak** | Android | Local-first Android podcast player | Freeware (Zero ads, zero trackers) | Zero ads, zero IAPs, no account required, no third-party analytics SDKs; RSS/Atom + OPML import/export. | [AppFungo Guide](https://appfungo.com/articles/best-free-podcast-apps-for-android) |
| **LabCast+** | Android, iOS, iPadOS | No-tracking cross-platform podcast player | Freemium (Ad-free audio tier) | Unlimited free audio podcasts with zero ads, zero tracking, and no account required (30-min daily cap on video/live radio). | [AppFungo Guide](https://appfungo.com/articles/best-free-podcast-apps-for-android) |

## Privacy & Authenticators

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **Aegis Authenticator** | Android | Offline 2FA TOTP/HOTP authenticator | Open Source (GPL-3.0, GitHub / F-Droid) | Requests zero internet permission on Android; AES-256-GCM encrypted vault and automated local backups. | [AppFungo Guide](https://appfungo.com/articles/aegis-authenticator-vs-ente-auth) |
| **Ente Auth** | Android, iOS, iPadOS | Cross-platform E2EE & offline 2FA | Open Source (AGPL-3.0, GitHub) | Works in offline local-only mode with no account required, or optional E2EE cloud sync; Cure53 audited. | [AppFungo Guide](https://appfungo.com/articles/aegis-authenticator-vs-ente-auth) |
| **Bitwarden** | Android, iOS, iPadOS | Password manager | Open Source (Audited) | Free unlimited passwords and device sync with zero-knowledge encryption and self-hosting option; pairs with standalone Bitwarden Authenticator. | [AppFungo Guide](https://appfungo.com/articles/proton-pass-vs-bitwarden-free-android-iphone) |
| **Proton Pass** | Android, iOS, iPadOS | Password & email alias manager | Open Source | Free unlimited passwords and device sync, 10 hide-my-email aliases, and 3-person vault sharing; zero ads. | [AppFungo Guide](https://appfungo.com/articles/proton-pass-vs-bitwarden-free-android-iphone) |
| **Brave Browser** | Android, iOS, iPadOS | Mobile browser with built-in ad blocking | Open Source (Chromium + Rust Shields) | Built-in Brave Shields block third-party ads and trackers out of the box without extensions (Rewards are opt-in). | [AppFungo Guide](https://appfungo.com/articles/brave-shields-vs-firefox-ublock-origin-android) |
| **Firefox + uBlock Origin** | Android | Extensible ad-blocking Android browser | Open Source (Gecko + MV2 uBlock Origin) | Preserves Manifest V2 webRequest API on Android for full uBlock Origin dynamic filtering and custom filter lists; zero telemetry in uBO. | [AppFungo Guide](https://appfungo.com/articles/brave-shields-vs-firefox-ublock-origin-android) |
| **AdGuard for Safari** | iOS, iPadOS, macOS | Safari content-blocking extension | Open Source (Verify on store) | Uses Apple's native Content Blocker framework to block display ads and trackers in Safari without proxying traffic. | [AppFungo Guide](https://appfungo.com/articles/best-ad-blocking-mobile-browsers-android-iphone) |

## Communication

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **Fossify Messages** | Android | Minimalist offline SMS/MMS app | Open Source (GPL-3.0, F-Droid / GitHub) | Zero ads, no internet connection required, no data collected; SMS/MMS group messaging, keyword/number blocking, and local SMS backup export/import (no RCS). | [AppFungo Guide](https://appfungo.com/articles/best-free-open-source-sms-apps-android-no-ads) |
| **QUIK SMS** | Android | Power-user SMS/MMS client (QKSMS continuation) | Open Source (GPL-3.0, F-Droid / GitHub) | Active continuation of QKSMS for Android 6.0+; free, zero ads, scheduled messages, delayed sending, voice messages, and any-file attachments (no RCS). | [AppFungo Guide](https://appfungo.com/articles/best-free-open-source-sms-apps-android-no-ads) |
| **SMS Tech** | Android | Locally encrypted SMS/MMS vault app | Open Source (Apache-2.0, F-Droid / GitHub) | Omits `INTERNET` permission; zero ads/trackers, SQLCipher Room DB encryption, PIN/biometric lock, hidden vault, and AES-256-GCM `.smsbk` local backups (carrier SMS itself is plaintext). | [AppFungo Guide](https://appfungo.com/articles/best-free-open-source-sms-apps-android-no-ads) |
| **Messages by Anindra** | Android | Material 3 dual-SIM SMS/MMS app | Open Source (GPL-3.0, F-Droid) | Omits `INTERNET` permission in manifest; zero ads/trackers, Android 10+, per-message dual-SIM selection, scheduled texts, and local database backup/restore. | [AppFungo Guide](https://appfungo.com/articles/best-free-open-source-sms-apps-android-no-ads) |
| **Deku SMS** | Android | Experimental E2EE & gateway SMS app | Open Source (GPL-3.0+, F-Droid / Play Store) | Zero ads, no data collected; optional Signal Double Ratchet E2EE over SMS (requires both parties on DekuSMS) and HTTP/SFTP/SMTP/RabbitMQ forwarding (proof-of-concept caveats). | [AppFungo Guide](https://appfungo.com/articles/best-free-open-source-sms-apps-android-no-ads) |
| **SimpleX Chat** | Android, iOS, Desktop | Zero-identifier E2EE private messenger | Open Source (AGPL-3.0, Trail of Bits audited) | No phone number, email, or user ID; Double Ratchet + sntrup761 post-quantum key exchange in 1-on-1 chats, local user-created backups, and direct Android background service. | [AppFungo Guide](https://appfungo.com/articles/session-vs-simplex-chat-vs-signal-no-phone-number) |
| **Session** | Android, iOS, Windows, Mac, Linux | Onion-routed messenger without phone number | Open Source (Optional $2.99/mo Session Pro) | No phone number or email (randomized Account ID); onion-routed decentralized nodes, zero trackers, 14-day recovery retention; Protocol V1 lacks Perfect Forward Secrecy as of Nov 2026. | [AppFungo Guide](https://appfungo.com/articles/session-vs-simplex-chat-vs-signal-no-phone-number) |
| **Signal** | Android, iOS, Desktop | Post-quantum E2EE messenger & group calls | Open Source (GPLv3 Signal Protocol; Nonprofit) | Zero ads or trackers; PQXDH + SPQR Triple Ratchet post-quantum E2EE and 1,000-member groups; standard accounts require a phone number ($2.99 Android beta v8.28+ numberless login). | [AppFungo Guide](https://appfungo.com/articles/session-vs-simplex-chat-vs-signal-no-phone-number) |

## Productivity & Everyday Utilities

| App | Platform | Category / Use Case | Open Source / Model | Offline & Ad Notes | Deep-Dive Guide |
| --- | --- | --- | --- | --- | --- |
| **Obsidian** | Android, iOS, iPadOS | Local-first Markdown note-taking | Free for personal & work (Optional paid Sync) | Works completely offline with plain local Markdown files and zero account lock-in; all core features free. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-note-taking-apps-android-ios) |
| **Simplenote** | Android, iOS, iPadOS | Lightweight plain-text notes | Open Source | Free unlimited plain-text notes with zero ads; caches notes for offline access after initial account sign-in. | [AppFungo Guide](https://appfungo.com/articles/best-free-offline-note-taking-apps-android-ios) |
| **Loop Habit Tracker** | Android | Offline habit tracker & widgets | Open Source (GPLv3) | 100% free, zero ads, zero IAPs, works completely offline with no account or tracking; CSV/SQLite export. | [AppFungo Guide](https://appfungo.com/articles/best-habit-tracking-apps-iphone-android) |
| **Streaks** | iOS, iPadOS, macOS | Apple-native habit tracker | One-Time Paid ($5.99 USD) | One-time $5.99 purchase with no recurring subscription or ads; HealthKit integration and native widgets. | [AppFungo Guide](https://appfungo.com/articles/best-habit-tracking-apps-iphone-android) |
| **Snapseed** | Android, iOS, iPadOS | Offline RAW & mobile photo editor | Freeware (Zero ads, zero IAPs) | 100% free standalone editor with 29+ tools, RAW support, zero ads, and zero subscription paywalls; works offline. | [AppFungo Guide](https://appfungo.com/articles/best-photo-editing-apps-iphone-android) |
| **Apple Notes / Files** | iOS, iPadOS | Native iOS document scanner & local PDFs | Built-in OS Utility (Free) | Pre-installed on iOS with zero ads or watermarks; saves scanned PDFs directly to local On My iPhone storage. | [AppFungo Guide](https://appfungo.com/articles/free-microsoft-lens-alternatives-local-pdf) |
| **Apple Voice Memos** | iOS, iPadOS | On-device audio recording & transcripts | Built-in OS Utility (Free) | Pre-installed on iPhone with zero subscription cost; on-device recording and transcription on supported iPhones. | [AppFungo Guide](https://appfungo.com/articles/best-ai-voice-recorder-meeting-transcription-apps) |
| **Google Recorder** | Android | Offline on-device AI voice transcription | Built-in Pixel Utility (Free) | Exclusive to Google Pixel phones; offline on-device speech-to-text transcription with zero subscription or ads. | [AppFungo Guide](https://appfungo.com/articles/best-ai-voice-recorder-meeting-transcription-apps) |
| **[Sidefill: Full Screen Safari](https://apps.apple.com/app/id6830004679)** | iOS | Safari extension for iPhone Duo outer display | One-Time Paid ($2.99 USD, Closed Source) | One-time $2.99 US App Store purchase with no subscription, IAP, or ads; no account, analytics, or network requests—adjusts phone-width Safari layouts locally on-device. | Pending editorial review |

---

## How to Contribute / Report Enshittification

Mobile apps change ownership and monetization models quickly. Help keep this list honest:

- **Suggest a clean app**: Read [`CONTRIBUTING.md`](CONTRIBUTING.md) and open a PR updating both `data/apps.json` and `README.md`, or use the [Suggest a Clean App](.github/ISSUE_TEMPLATE/suggest-app.md) issue template.
- **Report enshittification**: If a listed app starts injecting ads, requiring forced logins, adding trackers, or locking previously free offline features behind a paywall, open an [Enshittification Report](.github/ISSUE_TEMPLATE/report-enshittification.md).
- **Methodology**: See [`METHODOLOGY.md`](METHODOLOGY.md) or [appfungo.com/about#methodology](https://appfungo.com/about#methodology) for how we verify Airplane Mode behavior, Android `INTERNET` permissions, and free-tier honesty.

## License

Dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
