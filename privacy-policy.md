# Expenses Tracker by Anvob — Privacy Policy

Effective: December 25, 2026

Expenses Tracker by Anvob ("the app") is a personal expense tracker for Android, iOS and desktop, developed by an individual
developer ("we"). This policy explains what the app does with your data. In short: your finances stay on your device,
we have no servers and no accounts, and we never see your transactions.

## Data stored on your device

Accounts, categories, transactions, budgets, notes, settings and exchange rates are stored only in the app's local
database on your device. We do not receive a copy.

- **Android system backup.** If backup is turned on in your phone's settings, Android may include the app's database in
  your Google device backup and restore it to a new phone. The backup is managed by Google under your Google account and
  is encrypted with your screen lock.
- **Backups and exports you make.** When you export a backup or a CSV file, the file is created on your device and goes
  only where you send it.
- **Sign-in code.** If you turn on the sign-in code, only a salted hash of it is kept, in the system's secure storage.
  Fingerprint or face checks are done by the operating system; the app never receives biometric data.

## Bank notifications (Android, optional)

If you allow notification access and choose apps (for example your bank), the app reads the notifications of **only
those apps** to find the amount, card and merchant and to offer the operation in the app's inbox. Nothing is added
without your confirmation. The text of notifications is not stored and never leaves your device. You can turn this off
at any time in the app or in Android's notification access settings.

## Data that leaves your device

- **Exchange rates.** The app downloads public currency rates (the open-source "currency-api" dataset) from the jsDelivr
  CDN or, if it does not answer, from a fallback address on Cloudflare Pages (`currency-api.pages.dev`). The request
  contains only the currency and date; like any web request, it reveals your IP address to the server.
- **Sync (optional).** If you connect sync, the app stores your budget in **your own Dropbox account**, in the app's
  folder. The data is encrypted on your device with the budget password you choose (AES-256 with HMAC-SHA256) before it
  is uploaded; Dropbox and we cannot read it. Dropbox's own privacy policy applies to your Dropbox account. You can
  disconnect at any time; deleting the budget from Dropbox is available in the app's sync settings.
- **Crash reports (on by default, can be turned off).** When the app fails, a crash report is sent to Firebase
  Crashlytics (Google) on Android and iOS, or to Sentry on desktop: the error type and code location, app version,
  device model and OS version, and an installation identifier. Reports never contain amounts, names, notes or
  notification texts. Turn them off in Settings → Help improve the app.
- **Usage statistics (off unless you turn them on).** If you allow it in Settings → Help improve the app, Firebase
  Analytics (Google) receives which screens and features are used, as kinds and flags only (for example "an expense was
  saved"), never amounts, names or notes. The advertising ID is not collected and ad personalization is off.

In the app's demo mode only exchange rates are downloaded; no reports or statistics are sent and sync is off.

## What we do not do

We do not sell or share your data, show ads, track you across apps or websites, or ask you to create an account.

## Keeping and deleting data

Your data stays on your device until you delete it. To delete everything, uninstall the app or clear its data in the
system settings; delete synced data from your Dropbox in the app's sync settings (or in Dropbox itself). Crash reports
and statistics are kept by Google or Sentry for a limited period under their retention rules and are not linked to your
identity; to stop sending them, turn them off in the app.

## Children

The app is not directed at children under 13 and does not knowingly collect data from them.

## Changes

If this policy changes, the new version will be published at this address with a new effective date.

## Contact

Questions or requests: [anvob.apps@gmail.com](mailto:anvob.apps@gmail.com)
