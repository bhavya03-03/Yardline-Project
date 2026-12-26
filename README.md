# Yardline Project

Yardline connects workers in the container yard with the people managing it from a desk. The Flutter app records what happens on the ground; the website turns those shared records into yard visibility, inventory, occupancy, and movement history.

**Two interfaces. One existing backend. One shared source of truth.**

- **[Open the website](https://yardline-bhavya0303.netlify.app)**
- **[Download the Android APK](https://github.com/bhavya03-03/Yardline-App/releases/download/mobile-debug-v1.0.0/Yardline.apk)**
- [Website repository](https://github.com/bhavya03-03/Yardline) and [mobile repository](https://github.com/bhavya03-03/Yardline-App)

## Team & Contributors

| Original co-creator | Area of responsibility |
| --- | --- |
| [Daksh Dagar](https://github.com/saitachi5198) | Technical Development & System Architecture |
| [Bhavya Gupta](https://github.com/bhavya03-03) | Frontend Development & UI/UX Design |
| [Aanchal](https://github.com/zelenskyyy) | Business Model & Product Strategy |

## Why a website and an app?

| | Flutter worker app | Web dashboard |
|---|---|---|
| Main purpose | Register and update containers while working in the yard | Understand yard activity, capacity, and recorded positions |
| Typical user | A worker standing beside a container | An administrator, operator, or viewer at a desk |
| Container intake | Take a photo, run OCR, correct the number, validate ISO 6346, and register | See arrivals and their saved details; no registration tab or shortcuts |
| Locations | Confirm the physical slot, assign positions, relocate, and verify | Explore the yard map, storage blocks, tiers, and position inspector |
| Operational records | Record arrivals, placements, relocations, verification, and dispatches | Review inventory, movement history, timestamps, workers, and from/to positions |
| Analysis | Quick occupancy and location checks | Overview metrics, status filters, search, movement-history review, and CSV exports |
| Connectivity | Encrypted local snapshots and registration drafts; review before retrying | Reads current state from the existing backend |

The website is primarily the management and analysis surface. Existing web Move, Dispatch, Verify, position-status, and administrator configuration controls are still available. Only web registration has been removed; this is not a fully read-only website.

## An example workflow

1. A worker opens the app beside an arriving container and photographs its identification number.
2. On-device ML Kit OCR suggests a number. The worker corrects it if necessary and confirms the ISO 6346 identity, including the check digit.
3. The worker enters metadata and either confirms an actual yard position or records the container as unassigned.
4. The app sends the confirmed operation to the existing Yardline API. The backend validates it and saves the container, optional photograph, placement, and movement records in one transaction.
5. The website reads the same saved state. Its inventory, occupancy metrics, map, and movement history reflect the arrival without anyone entering the data again.
6. Later mobile relocations, verification, and dispatches use the same API and are reflected in the same dashboard.

OCR identifies a container; it does not determine its physical location. A worker confirms the actual position.

## Repository layout

```text
Yardline-Project/
├── README.md                         # Shared product and development overview
├── website/                          # Next.js web interface AND existing backend
│   ├── src/app/                       # Web pages, styles, and API routes
│   ├── src/components/                # Dashboard, maps, inventory, and workflows
│   ├── src/server/                    # Authentication, database access, business rules
│   ├── migrations/                    # Existing relational schema and demo migration
│   ├── tests/                         # Backend and browser tests
│   ├── netlify.toml                   # Existing website deployment configuration
│   └── MOBILE_*.md                    # Shared API and integration references
└── mobile/                           # Flutter Android/iOS client
    ├── lib/                          # OCR, registration, API client, and worker screens
    ├── android/                      # Android platform project
    ├── ios/                          # iOS scaffolding
    ├── test/                         # Flutter unit and widget tests
    ├── integration_test/             # Native integration tests
    └── pubspec.yaml
```

Both folders contain complete source files, not Git submodules. Build outputs, APKs, local database files, credentials, SDK paths, and installed dependencies are excluded.

## Shared architecture

```mermaid
flowchart LR
    Worker[Worker in the yard] --> App[Flutter mobile app]
    Manager[Desktop management team] --> Web[Next.js web dashboard]
    App -->|Confirmed operations and reads| API[Existing Yardline HTTP API]
    Web -->|State reads and authorized actions| API
    API --> Rules[Authentication, validation, transactions]
    Rules --> DB[(One existing shared database)]
    DB --> API
    API -->|Saved containers, positions, movements| Web
```

The backend lives in `website/src/app/api/` and `website/src/server/`. The mobile app calls it over HTTP; it has no backend server and performs no direct database table writes.

The current hosted demo uses PostgreSQL through `pg` and switchable demo sessions. Local web development defaults to SQLite. Supabase worker authentication is supported separately but is not configured or verified in the default demo APK. Do not create a second backend, database, or Supabase project for mobile.

The main API entry points are:

| Endpoint | Purpose |
|---|---|
| `GET /api/state?yard=<YARD_ID>` | Accessible yards, layout, inventory, occupancy, and movement snapshot |
| `POST /api/session` | Select a persona in the existing demo authentication mode |
| `POST /api/actions/register` | Register a container, optional photograph, and optional initial placement |
| `POST /api/actions/move` | Assign or relocate an existing container |
| `POST /api/actions/verify` | Confirm its recorded physical position |
| `POST /api/actions/dispatch` | Record gate-out and release its position |
| `GET /api/containers/<CONTAINER_ID>/photo` | Retrieve its stored identification photograph |

See the [API contract](website/MOBILE_API_CONTRACT.md) for exact request fields, authorization, response structures, and error handling. Additional administrator actions are documented there.

### Synchronization

Both clients must address the same deployed API to share records. The default mobile API origin is `https://yardline-bhavya0303.netlify.app`, which also serves the live website.

The website refreshes state every 30 seconds while visible, and when it regains focus, becomes visible, or reconnects. The mobile app refreshes while active and supports manual refresh. Synchronization uses API polling, not a WebSocket or Supabase Realtime subscription.

Running `website/` locally creates or uses its local SQLite database. It will not automatically contain changes made through the hosted mobile API. Use the live website with the default APK, or explicitly configure both development clients to use the same test backend.

## Run the website locally

Requires Node.js 24.12 or newer.

```sh
cd website
npm ci
npm run dev
```

Open `http://localhost:3000`. The local demonstration automatically seeds an empty local database and needs no cloud account. On Windows, use `npm.cmd` if PowerShell blocks `npm.ps1`.

```sh
npm test
npm run typecheck
npm run lint
npm run test:e2e
npm run build
```

Browser tests use their own SQLite database and development server. See [website/README.md](website/README.md) for persistence, deployment, access modes, and operational details.

The existing Netlify site remains the deployed backend. If deploying from this combined repository later, select `website` as the Netlify base directory so its existing `netlify.toml`, build command, and migration paths resolve correctly. Do not provision a separate mobile backend.

## Run or install the mobile app

To install, open the [APK download link](https://github.com/bhavya03-03/Yardline-App/releases/download/mobile-debug-v1.0.0/Yardline.apk) on an Android 7.0+ phone, download it, and tap it. Allow installation from the browser or file manager if Android requests it. This is the existing approximately 200 MB debug build.

To develop, use Flutter 3.47.7 or a compatible SDK with Dart 3.13.5+, the Android SDK, and a connected Android device or emulator:

```sh
cd mobile
flutter doctor -v
flutter pub get
flutter run -d <ANDROID_DEVICE_ID>
```

Tap **Enter demo yard** to select the existing operator persona and connect to the shared deployed demo. The demo role is not an individually authenticated worker account.

```sh
flutter analyze
flutter test
flutter test integration_test/native_test.dart -d <ANDROID_DEVICE_ID>
flutter build apk --debug
```

The APK output is `mobile/build/app/outputs/flutter-apk/app-debug.apk` relative to this repository. See [mobile/README.md](mobile/README.md) for optional authentication configuration, installation, and verification limits. iOS builds require a Mac and have not been verified on the Windows development host.

## Data integrity and access

The shared backend enforces normalized duplicate identities, occupied-position prevention, valid yard coordinates, stack support, matching lengths, block capacity, role checks, stale-location checks, and transactional movement history. The mobile app previews these rules, and the server checks them again when saving.

Offline mobile snapshots are cached views, not a second authoritative database. Drafts are retained for review; failed writes are not automatically replayed. After reconnecting, refresh and inspect the current container/location before confirming a retry.

Keep database credentials, Netlify tokens, worker passwords, signing keys, and Supabase service-role keys out of this repository and the APK. Public client configuration can use the existing API origin and, when individually authenticated workers are enabled, the existing Supabase project URL and public key. Server secrets belong in the existing deployment's secret environment settings.

## Verification and source versions

The website version copied here passed 30 backend tests, seven browser tests, type checking, lint, and a production build. The updated Netlify website was checked in a browser: no registration buttons, a working shared PostgreSQL state API, and no browser console errors.

The mobile implementation previously passed analysis, 23 unit/widget tests, three native emulator integration tests, a debug APK build/install, photo-picker OCR, and live API reads. Physical-yard camera testing, live operational acceptance, individual Supabase worker memberships, and iOS builds still require verification. Copying the source into this repository is not a new device test.

This initial combined snapshot contains website commit `135a681` (`hogya`) and app commit `523bdac` (`done`). The website, app, and combined repositories are independent Git repositories: changes in one do not automatically update the others. Keep shared API changes compatible and update the source copies in each repository you choose to maintain.

Detailed references: [backend integration audit](website/MOBILE_INTEGRATION.md), [API contract](website/MOBILE_API_CONTRACT.md), and [mobile implementation guide](website/MOBILE_IMPLEMENTATION_GUIDE.md).
