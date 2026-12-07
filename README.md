# WhereDidMyMoneyGo

A browser-based spending tracker and subscription detector. Import a bank or
e-wallet statement to review subscriptions, purchases, and a spending breakdown.

## Run the app

The app is a standalone HTML file with no build step or package installation:

1. Open `index.html` in a browser, or serve this folder with a static web server.
2. Add a PDF, CSV, TSV, or plain-text statement from the **Add** tab.
3. Review detected subscriptions, set how often you use each one, and visit
   **Spending** to see the breakdown.

PDF reading uses PDF.js loaded from a CDN, so an internet connection is needed
to load the PDF reader. Text-based PDFs are supported; scanned/image-only PDFs
cannot be read. CSV and text files are parsed in the browser.

## Features

- Detects repeating charges from transaction dates and amounts across imported
  statements. TryHackMe is also recognized from a single matching transaction.
- Keeps imported transaction history between uploads and skips duplicate rows.
- Filters spending by month and paginates purchase history (12 rows per page).
- Shows subscriptions, purchases, upcoming payments, and spending insights.
- Lets you add or remove subscriptions and purchases manually.
- Supports sample data for trying out the app.

Detection is heuristic, so review the results and adjust or delete any
misclassified entries. Choose **Clear everything** in **Add → Tools** to remove
subscriptions, purchases, and imported history.

## Privacy and storage

Statement files are read in your browser and are not uploaded. Signed-out data
is saved in browser `localStorage` and stays in that browser profile on that
device. Clearing browser site data can remove it.

## Firebase cloud sync

Cloud sync is optional. When signed in with Google, the app syncs parsed
transactions, purchases, and subscriptions to a Firestore document scoped to
that Firebase user. It does not upload the original statement file.

1. Create a Firebase project at [Firebase Console](https://console.firebase.google.com/).
2. In **Project settings → General → Your apps**, add a Web app and copy its
   `apiKey`, `authDomain`, `projectId`, and `appId` into `FIREBASE_CONFIG` near
   the start of the script in `index.html`. These are public Web App settings;
   never use or share a service-account key in this app.
3. In **Authentication → Sign-in method**, enable Google.
4. Create a Firestore database.
5. Install and log in to the Firebase CLI, select your project, then deploy the
   included user-scoped rules:

   ```sh
   npm install -g firebase-tools
   firebase login
   firebase use --add
   firebase deploy --only firestore:rules
   ```

6. Serve the app from the repository folder:

   ```sh
   python -m http.server 8000
   ```

   Open `http://localhost:8000`, then choose **Add → Tools → Sign in with
   Google**. Check Firebase Authentication's authorized domains if sign-in is
   blocked.

The rules in `firestore.rules` allow each signed-in user to read and write only
their own `users/{uid}/data/state` document. Do not deploy the app with
unconfigured or permissive Firestore rules.

The browser treats `file://` and `http://localhost` as different storage
origins. Before switching from opening `index.html` directly to a local server,
use **Add → Tools → Download backup** in the old page, then **Restore backup**
in the local-server page. Restoring merges records with existing data.

