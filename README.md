# DMSApp — Document Management System (React Native Frontend)

**Project:** Document Management System Interface (Frontend)

**Description**
A React Native mobile application that allows users to upload, tag, search, preview, and download documents. The backend is implemented with .NET and MySQL (provided by the assignment), while this repository contains the frontend built in React Native.

> **Repo URL:** `REPLACE_WITH_YOUR_GITHUB_REPO_URL`

---

## Table of Contents

* [Features](#features)
* [Tech Stack](#tech-stack)
* [Project Structure](#project-structure)
* [Prerequisites](#prerequisites)
* [Setup & Run](#setup--run)
* [Environment Variables](#environment-variables)
* [App Flow / How to Use](#app-flow--how-to-use)

  * [Login (OTP)](#login-otp)
  * [File Upload](#file-upload)
  * [File Search](#file-search)
  * [Preview & Download](#preview--download)
* [State Management](#state-management)
* [Testing](#testing)
* [API / Postman Collection](#api--postman-collection)
* [Responsive Design & Accessibility](#responsive-design--accessibility)
* [Commit & Submission Guidelines](#commit--submission-guidelines)
* [Contact](#contact)

---

## Features

* OTP-based login and token storage
* Upload images and PDFs (camera or file picker)
* Date picker, category dropdowns (major/minor heads)
* Dynamic dependent dropdown (Personal -> names, Professional -> departments)
* Tag input (fetch existing tags, allow creating new tags)
* Search by category, tags, and date range
* Preview images and PDFs in-app
* Download individual files and download multiple as ZIP

---

## Tech Stack

* Frontend: React Native (CLI) using `npx react-native init DMSApp`
* Navigation: `@react-navigation/native` and related packages
* State: React Context API (default) — optional Redux if preferred
* Components: Functional components + Hooks
* Networking: `axios` or `fetch` (configured in `services/api.js`)
* File handling: `react-native-document-picker`, `react-native-image-picker`, `react-native-fs` (for downloads), `react-native-zip-archive` (for zipping)
* Date picker: `@react-native-community/datetimepicker` or `react-native-date-picker`

---

## Project Structure (recommended)

```
DMSApp/
├─ android/
├─ ios/
├─ src/
│  ├─ components/        # Reusable UI components (Button, Input, TagInput, FileCard)
│  ├─ screens/           # Screens (Login, Upload, Search, Results, Preview)
│  ├─ navigation/        # Navigation containers & stacks
│  ├─ services/          # API services, auth service, file service
│  ├─ context/           # React Context providers (Auth, Tags, Files)
│  ├─ utils/             # Helpers (date, validators)
│  ├─ assets/            # Images, icons
│  └─ constants/         # App constants (endpoints, enums)
├─ App.js
├─ README.md
└─ package.json
```

---


## Setup & Run



1. Install dependencies:

```bash
npm install
# or
yarn install
```

2. Run on Android emulator / device:

```bash
npx react-native run-android
```



## Environment Variables

Create a `.env` file in project root (do not commit secrets).

```
API_BASE_URL=https://your-backend.example.com/api
API_KEY=optional_if_any
```

Use a library like `react-native-dotenv` or `react-native-config` to access these.

---

## App Flow / How to Use

**High-level user flow:**

1. Open the app → OTP login with mobile number → store token on success.
2. Upload or capture documents with metadata (date, major\_head, minor\_head, tags, remarks).
3. Use Search screen to filter and list documents.
4. Preview documents in-app (images/PDFs) and download individually or multiple as ZIP.

### Login (OTP)

* Screen: `LoginScreen`
* Steps:

  * Enter mobile number → `POST /auth/send-otp` → server sends OTP
  * Enter OTP → `POST /auth/verify-otp` → server returns token
  * On success: store token (SecureStore/AsyncStorage) and navigate to `Home`.

### File Upload

* Screen: `UploadScreen`
* Fields:

  * Document Date (DatePicker)
  * Major Head (Dropdown: Personal / Professional)
  * Minor Head (Dynamic Dropdown)

    * If `Personal` → show names (John, Tom, Emily, ...)
    * If `Professional` → show departments (Accounts, HR, IT, Finance, ...)
  * Tags (TagInput component): prefetch tags via `GET /tags`, allow creation via `POST /tags`
  * Remarks (text)
  * File picker: choose image/pdf or open camera
* Validation:

  * File type must be image (jpeg/png) or PDF
  * Required fields: date, major\_head, minor\_head, file
* On submit: `multipart/form-data` upload to `POST /documents` with token

### File Search

* Screen: `SearchScreen`
* Filters:

  * Major Head / Minor Head dropdowns
  * Tags input
  * FromDate & ToDate pickers
* On Submit: `GET /documents?major=...&minor=...&tags=...&from=YYYY-MM-DD&to=YYYY-MM-DD`
* Show results in `ResultsScreen` with pagination or infinite scroll.

### Preview & Download

* Each document item shows:

  * Preview button: opens `PreviewScreen`

    * Images: show in an image viewer
    * PDFs: render using `react-native-pdf` or open in a native viewer
    * Unsupported: show "Preview not available"
  * Download button: uses `react-native-fs` to save file locally
* Download All: option to zip selected files on device (or request backend zip) and download single ZIP archive.

---

## State Management

* Use React Context for Auth (token), Tags, and Search Results.
* Example providers:

  * `AuthProvider` — signIn, signOut, token
  * `TagProvider` — cached tags, addTag function
  * `FileProvider` — search results, selected files for download

If project scale increases, replace Context with Redux (recommended for complex states).

---

## Testing

* Unit test components using `@testing-library/react-native` and `jest`.
* Example commands:

```bash
npm test
```



## API / Postman Collection

* Import the provided Postman JSON (attached with assignment) into Postman.
* Ensure `API_BASE_URL` in `.env` points to the backend used by the Postman collection.
* Key endpoints (example names — adjust to actual collection):

  * `POST /auth/send-otp`
  * `POST /auth/verify-otp`
  * `GET /tags`
  * `POST /tags`
  * `POST /documents` (multipart)
  * `GET /documents`
  * `GET /documents/:id/download`

---

## Responsive Design & Accessibility

* Use flexbox and percentage-based widths for responsiveness.
* Make buttons and touch targets at least 44x44 points.
* Use accessible labels for inputs and buttons for screen readers.

---


---

