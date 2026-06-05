# Peakwell — Privacy Policy

*Last updated: 5 June 2026*

This Privacy Policy explains what information Peakwell collects, how it is used, and the choices you have. If you have any questions, contact **sg@c4e.in**.

---

## Who we are

Peakwell ("we," "us," "our") is an iOS application that helps people on weekly GLP-1 medications navigate their dose cycle, log progress, and prepare for prescriber appointments. Peakwell is operated by Chandni Menda (developer), based in India.

Peakwell is **not** a medical device and does **not** provide medical advice. All information presented in the app is a conversation aid to use with your prescribing clinician.

---

## What information we collect

Peakwell collects only the information you choose to enter. We do not access HealthKit, your contacts, location, microphone, or any third-party accounts.

### Information you provide
- **Account**: email address and password (if you choose to create an account to enable cross-device sync).
- **Profile**: medication name and dose, start date, current weight, starting weight, target weight, diet type, comorbidities.
- **Logs**: weekly shot logs (date, dose, injection site, notes), weigh-ins, side-effect entries (symptom, severity, notes), daily mood check-ins, protein and hydration entries.
- **Saved habits**: side-effect responses you save to your Playbook and your daily completion ticks.
- **Progress photos**: photos you choose to capture or upload, stored under your account.
- **Prescriber-prep content**: free-text questions you type into the "Questions for my prescriber" editor and per-checkpoint reminder toggles for the Lab Roadmap.

### Information collected automatically
- **Anonymous diagnostic data**: crash reports and minimal usage events via the Expo Application Services platform, used solely to keep the app stable. No advertising identifiers are collected.

### Information we do **not** collect
- Location, contacts, calendar, microphone, HealthKit, or browsing history.
- Advertising identifiers (IDFA).
- Payment information (Peakwell currently has no in-app purchases).

---

## How your information is used

We use your information only to:

1. **Run the app for you** — display your dose cycle, charts, plateau detection, lab roadmap, milestones, notifications.
2. **Sync your data across your devices** — when you sign in, we save and restore your logs and photos through Google Firebase (Authentication, Firestore, Cloud Storage).
3. **Generate the appointment-prep PDF** — when you tap *Save PDF*, the document is generated on your device from data already stored locally. The PDF is not transmitted to any Peakwell server; it is handed to the iOS share sheet for you to share with your prescriber.
4. **Send notifications you have opted into** — shot reminders, dose-cycle phase shifts, plateau alerts, milestone celebrations, lab-checkpoint reminders. You can disable any or all notification types in **Profile → Notifications**.
5. **Keep the app stable** — anonymous crash reports help us fix bugs.

We do **not** sell, rent, or share your information with advertisers, data brokers, or any third party for marketing purposes.

---

## Where your data is stored

When you create an account and sign in, your data is stored using **Google Firebase** (Google Cloud Platform):
- **Authentication** — your email + password hash (Google manages the password — Peakwell never sees your plain-text password).
- **Firestore** — your profile and all logs as JSON documents under `users/{your-id}/...`.
- **Cloud Storage** — progress photos under `users/{your-id}/...`.

Firebase enforces TLS in transit and AES-256 at rest. Storage and Firestore rules are configured so only the signed-in account owner can read or write their own data. The Firebase data is hosted in Google's US data centres.

If you choose not to sign in, your data stays on your device only (encrypted by iOS at the OS level) and is never transmitted off your phone.

---

## Your choices and rights

You can:

- **View and edit your data** at any time from inside the app.
- **Turn notifications off** for any type via **Profile → Notifications** or system-level via iOS Settings.
- **Sign out** to stop syncing without deleting your data.
- **Reset all data** locally via **Profile → Reset all data** (clears the app on this device only).
- **Delete your entire account** via **Profile → Delete account**. This permanently removes all of your data — every log, weigh-in, photo, saved habit, prescriber question — from our servers and from this device. This action is irreversible.

If you cannot reach the in-app delete (for example, you have lost access to your account), email us at **sg@c4e.in** with the email address on your account and we will delete it within 30 days.

---

## Children

Peakwell is intended for adults 18 and over. We do not knowingly collect information from anyone under 18. If you believe a minor has used the app, please contact us and we will delete the account.

---

## Changes to this policy

We may update this policy from time to time. Material changes will be posted here with a new "Last updated" date. Continued use of the app after a change constitutes acceptance of the updated policy.

---

## Contact

Questions, requests, or feedback: **sg@c4e.in**.
