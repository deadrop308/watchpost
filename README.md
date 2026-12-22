# Watchpost

Field technician management for service companies: managers dispatch service calls, technicians handle them from their phones, and everything is tracked in real time.

Watchpost is in daily use at the company I work for, on the web and as an Android app. The full interface is available in Hebrew (RTL) and English.

**Live web app:** [watchpost-il.web.app](https://watchpost-il.web.app) (login required)

<!-- Screenshots: add images to docs/screenshots/ and uncomment.
| Manager dashboard | Technician view | Closing a call |
|---|---|---|
| ![Manager dashboard](docs/screenshots/manager-dashboard.png) | ![Technician view](docs/screenshots/worker-dashboard.png) | ![Close call](docs/screenshots/close-call.png) |
-->

## Features

**Roles and access**
- Three roles: admin, manager and technician, each with its own dashboard and routes
- Data is scoped by branch; managers see and manage only their own branch
- Accounts are created by managers or admins through Cloud Functions, with a generated password sent by email and a self-service password reset
- Accounts can be deactivated without deleting their history

**Service calls**
- Managers open calls with a client, location and operation type, and assign them to a technician
- The technician gets a push notification on assignment
- Call lifecycle: open, arrived, paused, closed, with live status on the manager dashboard
- Closing a call uses a form defined per operation type: notes, a configurable checklist and a mandatory digital signature

**Clients and locations**
- Client and location management with Google Places address autocomplete
- Notes per location, visible to the team

**Field diary**
- Technicians leave notes per machine (business, machine, notes), shared with everyone in the branch
- Notes are kept for a configurable number of days per branch (7 by default)

**Reports**
- Monthly report of all calls with filters
- CSV export with full checklist results, encoded so Hebrew opens correctly in Excel

**General**
- Hebrew and English with a language picker, plus light and dark themes
- Responsive layout for phones, tablets and desktop browsers

## Tech stack

| Layer | Technology |
|---|---|
| App | Flutter (Android and web), Riverpod, go_router |
| Auth | Firebase Authentication |
| Database | Cloud Firestore, protected by role-based and branch-scoped security rules |
| Files | Firebase Storage (signatures) |
| Backend | Cloud Functions for Firebase (Node.js) |
| Notifications | Firebase Cloud Messaging |
| Hosting | Firebase Hosting |
| Security | Firebase App Check, API keys in Secret Manager, server-side rate limiting |
| Localization | Flutter ARB files (English, Hebrew) |

## Architecture

```
worker_management_app/         Flutter app (Android + web)
  lib/app/                     Theme and routing (role-based redirects)
  lib/core/models/             Data models (calls, users, branches, clients, locations, ...)
  lib/core/services/           Auth, Firestore, Cloud Functions, messaging, Places
  lib/features/                Screens by role: admin, manager, worker, diary, shared
  lib/localization/            Generated localization (en, he)

worker_management_functions/   Firebase backend
  functions/index.js           Callable Cloud Functions
  firestore.rules              Security rules
  storage.rules                Storage rules
```

Anything that needs elevated privileges runs in Cloud Functions, never on the client:

| Function | Purpose |
|---|---|
| `createWorkerAccount`, `createManagerAccount` | Create users with the right role and branch, and email their credentials |
| `setUserActive` | Activate or deactivate an account |
| `placesAutocomplete`, `placesDetails` | Proxy to Google Places so the API key never reaches the client |
| `sendCallAssignmentNotification` | Push notification to the assigned technician |

Every function checks that the caller is authenticated, active and has the required role. The Firestore rules enforce the same role and branch boundaries for direct reads and writes.

## Running locally

Requirements: Flutter SDK, Node.js, and the Firebase CLI.

```bash
# App
cd worker_management_app
flutter pub get
flutter run -d chrome        # or an Android device

# Backend
cd worker_management_functions/functions
npm install
firebase deploy --only functions,firestore:rules,storage
```

The app needs your own Firebase project. Generate `firebase_options.dart` with `flutterfire configure`, and set the required secrets (for example `firebase functions:secrets:set PLACES_API_KEY`) before deploying the functions.

## How it was built

I designed and built Watchpost end to end: requirements with the people who use it, architecture, security rules, testing with real technicians, and deployment. Development was AI-assisted (Claude Code), with me owning the design decisions and reviewing all code.

## Author

**Vladislav (Vlad) Furman**, B.Sc. Computer Science, Holon Institute of Technology
GitHub: [deadrop308](https://github.com/deadrop308)
