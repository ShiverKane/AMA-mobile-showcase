# AMA Mobile

> A cross-platform mobile attendance management application built with React Native and TypeScript.

[Demo](https://www.youtube.com/watch?v=-GcZ5-22byc) · [Original Repository](https://github.com/projrabbit/AMA-mobile)

## Overview

**AMA (Attendance Management Application)** is a **group project** that provides a full-stack, 3D geo-fenced attendance system. While the overall AMA product (backend + GIS infrastructure + web dashboard) was built by the team, **AMA Mobile — the native mobile app — was my sole end-to-end responsibility**.

AMA Mobile lets employees check-in / check-out with **selfie face verification** and **GPS + Geofence validation** inside buildings/floors, while managers/HR/admins can monitor realtime locations, review fraud-detected records, run attendance reports, and view an integrated **ArcGIS 3D map**.

The app is fully written in **TypeScript**, uses **Expo Router** for file-system-based navigation, and follows a cleanly separated architecture: UI layer → State Management → Typed API Services → Centralized HTTP Client. It ships on **Android, iOS, and Web** thanks to `react-native-web`.

## Features

### Authentication
- Login with `username` + `password`; backend issues JWT `access_token` + `refresh_token`
- Automatic route-guarding: unauthenticated users are redirected to `/login`; authenticated users bypass the auth group
- Global session state via `SessionProvider` (React Context + `useSession()` hook)
- Change password (`/api/v1/auth/change-password`) and Logout (revokes refresh token on the server)
- Fetch current profile via `/api/v1/auth/me`

### Attendance
- **Check-in / Check-out** with realtime today status (current shift, latest check-in/check-out timestamps)
- **Selfie verification**: front-facing camera capture at check time
- **Face Detection**: `expo-face-detector` integration for realtime face bounding-box overlay and "face detected" feedback
- **GPS location**: captures latitude / longitude / altitude + GPS accuracy (meters)
- **Geofence validation**: server-side check that the punch was made inside an allowed building/floor/radius
- **ArcGIS Mini Map**: embedded WebView renders the current location on an ArcGIS `streets-vector` basemap
- **Attendance History**: per-user history over a date range (total hours, late count, early-leave count, rejected count)
- **Attendance Result Page**: dedicated screen that shows punch outcome (success / out of zone / unreliable / timeout)

### Employee
- Personal profile view (full name, department, position, email, phone)
- **Registered Device management** — lists device fingerprint, platform, OS version, app version, and trusted/untrusted status
- **Notifications**: list with tabs (all / unread / attendance), mark single or all as read
- Change password

### Management
Role-based UI sections visible only to `manager`, `hr`, and `admin`:
- **Dashboard Summary** — today overview: total employees, checked-in, on-time, late, absent, early-leave, fraud alerts, on-time rate, active employee locations list with coordinates
- **Attendance Report** — per-range aggregation rolled up by employee plus a day-by-day detail table
- **Realtime Locations** — live view of currently checked-in employees (building, floor, GPS coords)
- **Exceptions** — review problematic records (late, early-leave, rejected, fraud flags)
- **Employees / Departments / Shifts** — directory and CRUD-oriented list views
- **Buildings / Floors / Geofences** — manage locations, multi-story buildings, and per-fence check-in/out permissions
- **Fraud Records** — review suspected fraud (mock_location, gps_spoofing, buddy_punch, unknown_device, face_mismatch, liveness_failed) with confidence scores
- **Audit Logs** — immutable system action logs (account, action_type, target_entity, IP, timestamp)
- **Devices (admin-only)** — full device registry with trust-toggle capability

## Tech Stack

| Category         | Library / Tool                         | Version   |
|------------------|----------------------------------------|-----------|
| Framework        | React                                  | 19.1.0    |
| Mobile Framework | React Native                           | 0.81.5    |
| SDK              | Expo                                   | ~54.0.34  |
| Navigation       | Expo Router                            | ~6.0.23   |
| Language         | TypeScript                             | ~5.9.2    |
| Camera           | expo-camera                            | ~17.0.10  |
| Face Detection   | expo-face-detector                     | ^13.0.2   |
| Location         | expo-location                          | ~19.0.8   |
| Animations       | react-native-reanimated                | ~4.1.6    |
| WebView          | react-native-webview                   | 13.15.0   |
| Safe Area        | react-native-safe-area-context         | ~5.6.2    |
| Screens          | react-native-screens                   | ~4.16.0   |
| Web Support      | react-native-web                       | ~0.21.2  |
| Bundler          | metro-resolver                         | 0.83.3    |
| Fonts            | expo-font                              | ~14.0.10  |
| Splash Screen    | expo-splash-screen                     | ~31.0.13  |
| Map              | ArcGIS JS API 4.29 (via WebView)       | —         |

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                  UI Layer (Screens)                  │
│  app/(auth)/  app/(tabs)/  app/verify  app/result    │
│  (Expo Router – file-based routing)                  │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              State Management Layer                  │
│           SessionProvider (React Context)            │
│  useSession() → { login, logout, refreshMe, me, ... }│
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│                 API Service Layer                    │
│              api/ama.ts  (typed API calls)           │
│   login, submitAttendance, dashboard, reports, ...  │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              HTTP Client / Utilities                 │
│          api/client.ts  (apiRequest wrapper)         │
│   ApiError class · Base URL detection · JSON unwrap │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
              AMA Backend (REST API v1)
                /api/v1/*  (JWT Bearer)
```

**Design Principles:**
- **File-based routing** with Expo Router — `(auth)` group for unauthenticated flows, `(tabs)` group for the 5 post-login bottom tabs
- **Typed route parameters** through `useLocalSearchParams<{ type?: string }>()`
- **Route protection** via `SessionGate` + `useSegments()` to block unauthorized navigation
- **Context-based state** — a single `SessionProvider` wraps the whole app, eliminating prop-drilling
- **Centralized API client** with a custom `ApiError` class that auto-unwraps `{ success: true, data }` envelopes
- **Platform-aware base URL** — auto-selects `localhost`, `10.0.2.2` (Android Emulator), or the Expo dev host
- **Role-based UI** — `me.account.role` (`employee` / `manager` / `hr` / `admin`) decides which panels render

## Project Structure

```
mobile/
├── app/                          # Expo Router routes
│   ├── (auth)/                   # Auth group (headerShown: false)
│   │   ├── _layout.tsx           # Auth group layout
│   │   └── login.tsx             # Login screen
│   ├── (tabs)/                   # Tab group (Bottom Tabs)
│   │   ├── _layout.tsx           # Bottom tabs layout (pill-style active label)
│   │   ├── index.tsx             # Home: Check-in/Check-out / Dashboard
│   │   ├── history.tsx           # History / Report
│   │   ├── manage.tsx            # Management (dashboard, report, fraud, audit, ...)
│   │   ├── notifications.tsx     # Notifications
│   │   └── account.tsx           # Account & devices
│   ├── verify.tsx                # Selfie + Camera + Face detect
│   ├── result.tsx                # Punch result screen
│   ├── modal.tsx                 # Modal demo
│   ├── +not-found.tsx            # 404 screen
│   ├── +html.tsx                 # Web HTML template
│   └── _layout.tsx               # Root layout (fonts, SessionProvider, SessionGate)
│
├── api/                          # API Layer
│   ├── client.ts                 # HTTP client: apiRequest, ApiError, getApiBaseUrl
│   └── ama.ts                    # Typed endpoints + TS types for every API v1 call
│
├── components/                   # Reusable UI
│   ├── Wireframe.tsx             # Design system primitives: Screen, Box, Button, Field, Metric, Row, ...
│   ├── Themed.tsx                # Themed View/Text
│   ├── StyledText.tsx
│   ├── EditScreenInfo.tsx
│   ├── ExternalLink.tsx
│   ├── useColorScheme.ts         # Theme hook (native + web)
│   └── useClientOnlyValue.ts     # SSR/client value guard
│
├── constants/
│   └── Colors.ts                 # Light/dark theme palettes
│
├── state/
│   └── session.tsx               # SessionContext + useSession hook
│
├── assets/
│   ├── fonts/SpaceMono-Regular.ttf
│   └── images/                   # icon, splash, adaptive-icon, favicon
│
├── package.json
├── tsconfig.json
├── app.json                      # Expo config (router, splash, scheme, experiments.typedRoutes)
└── .gitignore
```

## Technical Highlights

### 1. Authentication

- **JWT Flow**: `login()` returns a short-lived `access_token` plus a long-lived `refresh_token`. The access token is injected as `Authorization: Bearer <token>` on every authenticated call.
- **Session Context**: All session state (tokens, `me` profile) and actions (`login`, `logout`, `refreshMe`) are consolidated in `SessionProvider` — defined in [session.tsx](file:///d:/gis/AMA-mobile/mobile/state/session.tsx). Any component simply calls `useSession()`.
- **Route Guarding**: The `SessionGate` component in [_layout.tsx](file:///d:/gis/AMA-mobile/mobile/app/_layout.tsx#L63-L83) watches `isAuthenticated` + `segments[0]` and auto-redirects:
  - Not authenticated → `/login`
  - Already authenticated but still inside `(auth)` → `/`
- **Error Handling**: The backend returns `{ success: false, error: { code, message, details } }` — the client auto-parses it into a typed `ApiError` (with `code`, `status`, `details`) so the UI can render user-facing messages consistently.

### 2. Location & Camera

- **GPS Location**: In the Home screen [index.tsx](file:///d:/gis/AMA-mobile/mobile/app/(tabs)/index.tsx#L60-L91) the app requests foreground location permission, then reads the current position with `Accuracy.Balanced` — displaying coordinates and accuracy in meters.
- **ArcGIS Mini Map**: A `react-native-webview` renders an inline HTML page that loads the ArcGIS JS API 4.29 and draws a marker for the current location on the `streets-vector` basemap at zoom 17 (see the `arcgisMiniMapHtml` helper).
- **Camera + Selfie**: The [verify.tsx](file:///d:/gis/AMA-mobile/mobile/app/verify.tsx) screen uses `expo-camera` (`CameraView`), requests camera permission, takes the photo with `takePictureAsync({ quality: 0.7, skipProcessing: true })`, and shows a preview before submission.
- **Realtime Face Detection**: When `expo-face-detector` is available, the `onFacesDetected` callback draws an accent-colored bounding box over the camera overlay and surfaces a "Face detected" indicator to help the user frame correctly.
- **Multipart Upload**: On punch submit, the app posts a `FormData` payload containing the `face_image` (auto-detected `image/png|heic|jpeg`), GPS coordinates, device fingerprint, platform + OS version, app version, and liveness signals — through `submitAttendance()` → `/api/v1/attendance/check-in|check-out`.

### 3. API Layer

- **Centralized Client**: The generic `apiRequest<T>()` function in [client.ts](file:///d:/gis/AMA-mobile/mobile/api/client.ts#L103-L151) handles every endpoint uniformly:
  - Builds the URL (auto-detected base + joined path, query string encoded)
  - Attaches the bearer token when one is provided
  - Supports `query` params, `json` body, and `formData`
  - Safely reads JSON bodies, parses error payloads, and throws structured `ApiError`
  - Unwraps common response envelopes: `{ success: true, data }`, `{ data, meta }`
- **Typed Endpoints**: Every API call in [ama.ts](file:///d:/gis/AMA-mobile/mobile/api/ama.ts) has complete TypeScript types — `LoginData`, `TodayStatusData`, `DashboardSummaryData`, `AttendanceReportData`, `FraudRecordItem`, etc. — so the UI layer can consume responses with total type safety.
- **Platform-aware Base URL** (`getApiBaseUrl()`):
  - Web dev → `http://localhost:8010`
  - Android Emulator → `http://10.0.2.2:8010`
  - Expo Go / physical device → reads host from `expoConfig.hostUri` / `debuggerHost`
  - Overridable via environment variable `EXPO_PUBLIC_API_BASE_URL`

### 4. State Management

- **React Context + Hooks**: Session state lives in `createContext` / `useContext` — lightweight enough for this app's scale (no Redux / Zustand needed).
- **Aggressive Memoization**: `useCallback` wraps `login/logout/refreshMe`; `useMemo` wraps the context value to prevent unnecessary re-renders.
- **Typed Routes**: `experiments.typedRoutes: true` is enabled in `app.json`; combined with `useLocalSearchParams<T>()` this gives type-safe route parameters.
- **Per-Screen Local State**: Screens like Home, Verify, and Manage use `useState` + `useEffect` for their data-fetching lifecycle, with an `alive` flag to prevent setting state after unmount (memory-safe).

## Main screens

| Screen | Description |
|--------|-------------|
| **Login** | Username / password login form |
| **Home (Employee)** | Today's shift, Check-in/Check-out actions, ArcGIS map, live GPS coordinates |
| **Home (Manager/HR)** | Dashboard metrics: headcount, late count, absent count, on-time rate |
| **Verify** | Selfie camera + face-detection guide frame |
| **Result** | Punch outcome (success / out of zone / error) |
| **History** | Personal attendance history or per-range reports |
| **Manage** | Sections: Realtime locations, Exceptions, Fraud, Audit, Geofences, ... |
| **Notifications** | Notification list with tabbed filters |
| **Account** | Profile, registered devices, sign-out |

## My Contribution

AMA itself is a **team project** (backend + ArcGIS GIS infrastructure + web admin dashboard were implemented by the group). **AMA Mobile — the entire React Native/Expo client — was designed and implemented by me independently**:

1. **Project bootstrap**: Set up Expo SDK 54 + TypeScript + Expo Router 6, enabled `typedRoutes`, configured splash screen, icons, and adaptive icons for Android/iOS/Web.
2. **Architecture design**: Split the codebase into 4 clean layers (UI / State / API service / HTTP client) and established type conventions for every API response.
3. **Authentication flow**: Built the `SessionProvider`, the `SessionGate` route-guard, custom `ApiError` parsing, and the platform-aware base-URL resolver.
4. **UI/UX design system**:
   - Five Bottom Tabs with a pill-style active label
   - Wireframe design system (`Screen`, `Box`, `Button`, `Field`, `Metric`, `Row`, `StatusBox`) so all screens share a consistent, fast-to-build language
5. **Core attendance features**:
   - Integrated `expo-location` + WebView ArcGIS JS API for the 3D live-location mini-map
   - Combined `expo-camera` + `expo-face-detector` for realtime selfie-based verification
   - Implemented the `multipart/form-data` punch submission (photo + coordinates + device fingerprint) to the backend
6. **Management module**: Coded 13 distinct role-based panels for `manager` / `hr` / `admin`: dashboard, attendance report, realtime locations, exceptions list, employees/departments/shifts directories, buildings/floors/geofences, fraud records, audit logs, and devices.
7. **Responsive & Cross-platform**: Verified behavior on Android, iOS, and Web (`react-native-web`), and added the `useClientOnlyValue` SSR-guard for safe web prerendering.

## What I Learned

- **Expo Router file-based routing** — organizing routes by directory (`(tabs)`, `(auth)` groups) and configuring `initialRouteName` / `headerShown` cleanly, compared to classic React Navigation's imperative setup.
- **Native module permission flow** — the correct sequence for requesting `CAMERA` and `ACCESS_FINE_LOCATION` permissions, with robust handling for the denial path.
- **On-device Face Detection** — the speed/accuracy trade-off between `FaceDetectorMode.fast` vs accurate modes, and how enabling `tracking` + a tuned `minDetectionInterval` eliminates jitter.
- **WebView + ArcGIS JS API bridge** — passing payloads from React Native into the WebView's inline JS via `JSON.stringify`, and stripping ArcGIS MapView UI chrome to build a compact mini-map.
- **JWT + Refresh Token pattern on mobile** — keeping `refreshToken` isolated and exposing `refreshAccessToken` as a dedicated step to make future silent-refresh integration trivial.
- **Platform-specific base URLs** — why Android Emulator needs `10.0.2.2` instead of localhost, and how Expo Go exposes `debuggerHost` / `hostUri` through `Constants`.
- **Role-based UI (RBAC at render layer)** — instead of maintaining separate routes per role, a single `visibleSections` filter renders the exact panels each role should see; much easier to extend.
- **Type-first API design** — defining the TypeScript shapes (`LoginData`, `DashboardSummaryData`, `FraudRecordItem`, …) first means UI consumers never access the wrong field, which eliminates an entire class of runtime bugs.
- **Structured error-handling pattern** — a dedicated `ApiError` class (code/status/details) plus a smart response-envelope unwrapper lets the UI handle failures in exactly one place.

## Original Repository

- GitHub: `https://github.com/projrabbit/AMA-mobile`
- AMA Backend API (FastAPI + Supabase): `https://github.com/projrabbit/AMA-server`


