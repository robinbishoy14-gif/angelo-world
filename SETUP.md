# Angelo's Word — one-time Firebase setup

The website is a single `index.html` file. Published stories, private drafts, settings, and version snapshots are stored in Firebase Realtime Database. A realtime listener updates connected visitors automatically. You only upload the HTML file again when you change the website's design or code — not when Angelo publishes stories.

## 1. Create a Firebase project

1. Open https://console.firebase.google.com/ and create a project.
2. Add a **Web app** to the project (the `</>` icon).
3. Copy the Firebase web configuration shown after registering the app.
4. In the Firebase console, open **Build → Authentication → Sign-in method** and enable **Email/Password**.
5. Open **Authentication → Users → Add user**. Create Angelo's account with his email and use the password `angelo14#14` (or a new password you choose). The website asks only for the password, but uses the configured email behind the scenes.
6. Open the new user in Authentication and copy the user's **UID**. This UID is the actual administrator identity used by the database rules. Do not use the email as a substitute for the UID.

## 2. Create the Realtime Database

1. Open **Build → Realtime Database → Create Database**.
2. Choose a database region. Choose a region reasonably close to most visitors.
3. Create the database. Copy its full **Database URL**. It may end in `firebaseio.com` or `firebasedatabase.app` depending on region.
4. Open the **Rules** tab.
5. Open the included `database.rules.json` file. Replace every occurrence of `REPLACE_WITH_ANGELO_FIREBASE_UID` with Angelo's exact Authentication UID. Paste the finished JSON into the Rules editor and click **Publish**.

These rules make `publicStories` and public site settings readable by visitors, while only Angelo's authenticated UID can write. Drafts and version history are private. Do not use Firebase test-mode rules in a public website.

## 3. Add the Firebase settings to index.html

Open `index.html` in a code editor. Find `const FIREBASE_CONFIG` near the start of the JavaScript module and replace the placeholder values with the exact values from your Firebase Web app and Realtime Database.

Example shape (these are example placeholders, not real credentials):

```js
const FIREBASE_CONFIG = {
  apiKey: "YOUR_WEB_API_KEY",
  authDomain: "your-project-id.firebaseapp.com",
  databaseURL: "https://your-database-url.firebasedatabase.app",
  projectId: "your-project-id",
  appId: "YOUR_WEB_APP_ID"
};
const ADMIN_EMAIL = "angelo@example.com";
const ADMIN_UID = "THE_UID_COPIED_FROM_AUTHENTICATION";
```

Use the real `databaseURL` shown in the Realtime Database console. Do not guess its hostname. Use Angelo's exact account email and UID. The web API key is expected to be present in a Firebase web app; access is protected by Authentication and the database rules, not by hiding the web config. **Never put a service-account JSON file or service-account private key in HTML.**

## 4. Upload the site once

Upload the configured `index.html` to your current website host, replacing the old file. Keep the same public URL. The page must be served over HTTPS for Firebase Authentication to work correctly.

Open the website and check that the status at the bottom-left says **Live story cloud connected**. If it says Firebase setup required, revisit the configuration constants and make sure no placeholders remain.

## 5. Open the Creator Studio

- Desktop: press **Ctrl + Shift** together.
- Mobile: tap the Angelo's Word logo five times quickly.
- Enter Angelo's account password.

The password itself is never stored in the HTML. Firebase Authentication checks it. The UID and Firebase rules enforce administrator permissions on the database.

## 6. Verify live publishing

1. Open the public website in one browser window.
2. Open the Creator Studio in another browser or device and sign in as Angelo.
3. Create a story, write some text, and click **Publish story**.
4. The public browser should show the new story automatically without refreshing.
5. Edit that story and click **Update live story**. The public version should update automatically.
6. Save a draft and confirm it is not visible to public visitors.
7. Unpublish the story and confirm it disappears from the public listing.

If a publish fails, the dashboard displays an error instead of pretending that the story was saved.

## 7. Import stories from your old version

The earlier Angelo's Word website stored drafts and stories in an IndexedDB database named `angelos-word` on the browser that created them. To migrate them:

1. Open the new website in the **same browser and device** that has the old saved stories.
2. Sign into Creator Studio.
3. Open **Import old stories**.
4. Click **Scan this browser**, review the list, then click **Import**.

The migration tool leaves the old local data in place. It skips IDs that already exist in Firebase. If old story images were saved as browser data URLs, they are carried into the new database records.

## Important image and free-plan notes

- This build compresses uploaded images to JPEG data URLs before storing them in Realtime Database. It does not use Supabase, Firebase Storage, Firestore, or a custom server.
- Realtime Database is a JSON database, not a dedicated image CDN. Keep images modest; each image is compressed to a target of about 320 KB. Many image-heavy stories can consume the database quota quickly and use more visitor bandwidth than a proper image-storage service.
- Firebase's current no-cost Spark Realtime Database allowance is 1 GB of stored data and 10 GB of monthly downloads. Monitor the Firebase Usage page. See https://firebase.google.com/docs/database/usage/billing.
- If the site becomes popular or contains many large images, move image files to a dedicated image host/storage service later. That would be a separate architecture change.
- A Firebase web config is not an admin secret. The secure boundary is Firebase Authentication plus the server-enforced Realtime Database rules. Keep the UID in the rules and client config consistent.

## Troubleshooting

**“Permission denied”** — check that the database rules contain the exact administrator UID, and that `ADMIN_UID` in `index.html` matches the UID of Angelo's Firebase Authentication user.

**Login doesn't work** — confirm Email/Password sign-in is enabled, the account exists, and `ADMIN_EMAIL` exactly matches the email used to create the account.

**Stories don't update live** — confirm the public page is connected to the same Firebase project/database and that the browser's network is online. Keep the public page open while testing; Realtime Database listeners update connected browsers.

**The Creator Studio says setup is required** — one or more Firebase placeholders are still present in the configuration constants.

**Old stories are not found** — migration can only read the old browser's local IndexedDB. Open the new website on the same device/browser profile where the old site saved them.
