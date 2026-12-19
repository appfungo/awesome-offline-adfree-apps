# Testing & Verification Methodology

This checklist defines how apps in `awesome-offline-adfree-apps` are evaluated, matching the editorial standards published at [AppFungo Methodology](https://appfungo.com/about#methodology).

Every entry is checked against observable behavior rather than app-store marketing copy.

## 1. Offline & Permission Verification

- **Airplane Mode Test**: Core functionality (reading local files, playing local audio/video, scanning documents, generating 2FA codes, or managing local notes/passwords) must work with Wi-Fi and cellular data turned off.
- **Android Manifest `INTERNET` Audit**: For security-sensitive and strictly local utilities (PDF viewers, 2FA authenticators, offline music players), we check whether the Android APK omits `android.permission.INTERNET` or clearly isolates optional sync/network features.
- **Local Export & Portability**: We verify whether users can save or export files (PDF, CSV, SQLite, Markdown, encrypted JSON, `otpauth://`) to local device storage without forced cloud accounts.

## 2. Ad-Free & Privacy Hygiene

- **Zero Ads in Core Free Experience**: No splash ads, interstitials, banner ads, or "watch an ad to unlock" gates in listed picks. (When a comparison guide mentions an ad-supported competitor for contrast, it is either excluded from this clean list or explicitly flagged.)
- **No Forced Login Walls**: Offline utilities should launch directly into usable workflows without requiring account registration.
- **Tracker & Store Label Checks**: We cross-check Google Play Data Safety declarations, Apple App Store Privacy Labels (`Data Not Collected` where applicable), and public repositories (GitHub, F-Droid) for open-source verification.

## 3. Free-Tier Honesty & Pricing Transparency

We distinguish clearly between:
- **Open Source (Free)**: Publicly auditable source code, no ads, no feature paywalls.
- **Freeware (No Ads / No IAP)**: Closed-source but genuinely free without ads or recurring subscriptions.
- **Freemium (Clean Free Tier)**: Core local functionality is ad-free and usable without paying; optional Pro upgrades or one-time licenses are explicitly documented (e.g., Chromecast, cloud sync, extra themes).
- **One-Time Paid**: Upfront purchase with no recurring subscription or ad SDKs (clearly labeled with verified US store price where documented).

We reject apps that cripple basic local output with watermarks, page caps, or surprise subscription paywalls.

## 4. Update & Enshittification Policy

Mobile software changes ownership and monetization models quickly. Every record tracks a `lastReviewed` date corresponding to the most recent verified AppFungo review.

When a listed app introduces ads, telemetry SDKs, forced accounts, or paywalls over previously free local features, maintainers:
1. Flag the regression via an [Enshittification Report](.github/ISSUE_TEMPLATE/report-enshittification.md).
2. Re-verify the current store / F-Droid / GitHub build.
3. Either add an explicit caveat (e.g., F-Droid build vs. Play Store build) or remove the entry from the curated list.

## 5. Editorial Independence

Neither this repository nor [AppFungo](https://appfungo.com) accepts payment for placement, rankings, or favorable reviews.
