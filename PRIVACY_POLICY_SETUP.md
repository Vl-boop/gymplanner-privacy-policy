# Gym Planner — Privacy Policy Hosting & Maintenance

This repository hosts the public **Privacy Policy** and **Account & Data Deletion**
pages for the **Gym Planner** Android app (`com.gymplannerhq.app`), developer
**Gym Planner HQ**. They are served via GitHub Pages so the URLs can be used in the
Google Play Console.

## Links

- **Repository:** https://github.com/Vl-boop/gymplanner-privacy-policy
- **Live Privacy Policy (GitHub Pages):** https://vl-boop.github.io/gymplanner-privacy-policy/
- **Live Account & Data Deletion (GitHub Pages):** https://vl-boop.github.io/gymplanner-privacy-policy/account-deletion.html
- **Contact:** gymplannerhq@gmail.com

Paste the URLs above into Google Play Console:
- Privacy Policy URL → **Policy → App content → Privacy policy**
- Account deletion URL ("URL strony z informacjami o usunięciu konta") →
  **Policy → App content → Data deletion / Data safety**

## Files

| File | Purpose |
|------|---------|
| `index.html` | The styled, mobile-friendly Privacy Policy page served by GitHub Pages. |
| `account-deletion.html` | The Account & Data Deletion instructions page served by GitHub Pages. |
| `privacy-policy.md` | The Privacy Policy in Markdown (readable on GitHub / for diffs). |
| `account-deletion.md` | The Account & Data Deletion page in Markdown. |
| `PRIVACY_POLICY_SETUP.md` | This document. |
| `README.md` | Short pointer to the live URLs. |

The policy text is kept **identical to the copy shown inside the app**
(`legalPrivacySheetBody` in the Flutter app's `lib/l10n/app_en.arb`), with two
extra sections added for the public page: *Information We Do Not Collect* and
*Google Play Billing and Subscriptions*.

## How to update the policy later

1. Edit **both** `index.html` and `privacy-policy.md` so they stay in sync.
   - Section headings live in `<h2>…</h2>` (HTML) and `## …` (Markdown).
2. When the meaning changes materially, bump the date line:
   - HTML: the `Effective date … · Last updated …` line in the `<header>`.
   - Markdown: the corresponding line near the top.
3. If you also change the in-app policy, update `legalPrivacySheetBody` in the
   Flutter app and re-run `flutter gen-l10n` so the app and this page match.

> Tip: the page is regenerated from the app text by
> `scratchpad/build_privacy.py` (kept with the build tooling, not in this repo).
> You can edit the HTML/MD directly — the script is only a convenience.

## How to republish changes

GitHub Pages rebuilds automatically on every push to `main`:

```bash
git add -A
git commit -m "Update privacy policy"
git push origin main
```

Wait ~30–90 seconds, then hard-refresh the live URL. To check the latest
Pages build status:

```bash
gh api repos/Vl-boop/gymplanner-privacy-policy/pages/builds/latest
```

## One-time setup that was already done

- Repository created (public — required for free GitHub Pages).
- GitHub Pages enabled from branch `main`, folder `/` (root).
- Verified the live URL returns HTTP 200.

## Remaining Google Play Console actions (manual)

1. **Privacy policy URL** → paste the GitHub Pages URL (see above).
2. **Data safety form** — declare what the app collects:
   - Personal info: email address, user/account ID (Google Sign-In, Firebase Auth).
   - App activity: workout/training data and in-app progress.
   - App info & performance: crash logs and diagnostics.
   - Purchases: subscription status (when Play Billing ships).
   - Mark data **encrypted in transit**, and that **users can request deletion**.
3. **Data deletion** — provide the deletion-request path: email
   `gymplannerhq@gmail.com` (described in the policy). A dedicated in-app
   "Delete account" flow or deletion web form is a recommended follow-up.
4. Confirm the **OAuth consent screen / Google Sign-In** branding is configured
   (already working in the released build).
