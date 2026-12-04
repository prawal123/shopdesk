# ShopDesk Offline

A simple Android employee app built with HTML, CSS, JavaScript and Capacitor. It has no Supabase, cloud database, admin panel, employee login, or internet requirement for its core features.

## Included
- Employee name screen; each name has a separate local profile on that phone.
- Duty Start, Start Break / Resume Duty, and Duty Off.
- Net duty time automatically subtracts all breaks.
- Separate Shop Opening and Shop Closing camera actions.
- Opening/closing shares employee name, date, time and photo through Android's share sheet; choose the WhatsApp group and tap Send.
- Daily sales entry and editable daily target.
- Monthly totals and daily history: days worked, net duty, breaks, sales and target progress.
- Export monthly history as CSV to compare manually with other employees.
- Local storage only; no network requests or credentials.

## Important behavior
- Each employee should install/use the app on their own phone. Local profiles are separated by employee name, but this is not password security. Anyone with access to that phone can open its profiles.
- WhatsApp group delivery cannot be automated by a normal app share action. Android opens the share sheet; the employee chooses the group and presses Send.
- Photos are captured for immediate sharing and are not stored in the app's records.
- Records remain on the device. Clearing app storage or uninstalling may erase them. Export monthly CSV backups regularly.
- Duty records and shop opening/closing are separate. They do not automatically start or end one another.

## Build locally
Requires Node.js 20+, Java 21 and Android SDK.

```bash
npm install
npm run build
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`

## Build using GitHub
1. Upload the complete folder contents to a GitHub repository (the workflow is in `.github/workflows/build-apk.yml`).
2. Open **Actions** → **Build ShopDesk Android APK** → **Run workflow**.
3. When complete, open the workflow run and download **shopdesk-offline-debug-apk** under Artifacts.

No GitHub secrets or Supabase credentials are needed.
