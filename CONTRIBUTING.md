# Contributing to `awesome-offline-adfree-apps`

Thanks for helping keep mobile software recommendations clean, verifiable, and free of adware.

## Inclusion Criteria

Before opening a pull request or filing an issue, make sure the app meets **all** of the following:

1. **Ad-Free Core Experience**: No banner ads, interstitials, splash ads, or rewarded-ad gates in the recommended build.
2. **Offline-First or Verifiable Local Utility**: Core tasks work in Airplane Mode without a mandatory account or cloud upload. (Self-hosted clients like Navidrome/Subsonic players are accepted when they support offline caching.)
3. **Honest Pricing**: Open-source, genuine freeware, transparent one-time purchase, or an uncrippled ad-free free tier (no watermarks, no page caps, no forced subscription traps).
4. **Verifiable Source**: Link to the official GitHub/GitLab repository, F-Droid listing, Google Play Store, or Apple App Store page.

## How to Submit a New App (PR)

1. Fork this repository and create a new branch.
2. Add the app to `data/apps.json` matching the existing schema:
   - `name`: Official app name
   - `platforms`: Array of supported platforms (e.g., `["Android"]`, `["iOS", "iPadOS"]`)
   - `category`: One of the 5 core categories
   - `openSource`: `true`, `false`, or `"Partial"` / `"Verify on store"`
   - `offlineNotes`: Concise, factual notes on offline capability, permissions (`INTERNET` omission where applicable), and ad/pricing model
   - `appfungoGuideUrl`: Link to an AppFungo deep-dive guide if available, or `null` for community-submitted entries pending editorial review
   - `lastReviewed`: ISO date (`YYYY-MM-DD`) of verification
3. Update the corresponding category table in `README.md` so it stays in sync with `data/apps.json`.
4. Validate `data/apps.json` is valid JSON (`jq . data/apps.json > /dev/null` or `node -e 'JSON.parse(require("fs").readFileSync("data/apps.json"))'`).
5. Open a Pull Request explaining what you tested (Airplane Mode check, permissions, pricing/ad status).

## Reporting Enshittification (Ads, Forced Accounts, New Paywalls)

Apps get acquired, pivot to subscriptions, or add ad SDKs. If a listed app degrades:

- Open an issue using the [Report Enshittification template](.github/ISSUE_TEMPLATE/report-enshittification.md).
- Include the store/source (Google Play, App Store, F-Droid, GitHub), what changed (e.g., new interstitial ads, newly added `INTERNET` permission, or free-tier export lock), and a screenshot or release note link if possible.
- For dual-track apps (such as open-source F-Droid builds vs. ad-supported Play Store builds), we explicitly document the clean build channel or remove the listing if the upstream project itself turned hostile.
