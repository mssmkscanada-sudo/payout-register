# Putting the Payout Register online (Firebase + GitHub Pages)

The page is hosted on GitHub Pages: https://mssmkscanada-sudo.github.io/payout-register/
Your data is kept in Firebase (Firestore), under your Google account only.

## 1. Create the Firebase project
1. Open https://console.firebase.google.com and click **Create a project** (e.g. `payout-register`). Google Analytics is not needed.
2. On the project page click the **Web** icon (`</>`), name the app `Payout Register`, leave "Firebase Hosting" unticked, and click **Register app**.
3. Copy the `firebaseConfig = { ... }` block it shows and send it to Claude (or paste it into `index.html`, in place of
   `window.FIREBASE_CONFIG = null;`, as `window.FIREBASE_CONFIG = { ... };`). These values are meant to be inside the page; the rules below are what protect your data.

## 2. Turn on Google sign-in
1. **Build → Authentication → Get started → Sign-in method → Google → Enable**, pick your support email, **Save**.
2. **Authentication → Settings → Authorized domains → Add domain**: `mssmkscanada-sudo.github.io`

## 3. Create the database and lock it
1. **Build → Firestore Database → Create database**, pick a location near you (e.g. `asia-south1` Mumbai), start in **production mode**.
2. Open the **Rules** tab, replace everything with the contents of `firestore.rules` in this folder, and click **Publish**.

## How it works
- Open the page, click **Sign in with Google**. The first time, this browser's data is uploaded (you are asked first if the online copy already has different data; a backup file of this browser's data downloads before anything here is replaced).
- The ☁ chip at the top right shows **Synced**, **Saving…**, or **Offline – will sync**. Click it to sign out.
- Every change is saved on this browser and sent online about a second later; your other devices update by themselves.
- No internet: keep working; changes go online when it is back.
- If two devices change the same thing at the same moment, the later save wins.

## 4. Client access (view-only pages)
1. Publish the current `firestore.rules` again: **Firestore Database → Rules**, replace everything, **Publish**. Needed once, before the first access is given.
2. In the Register, **Settings → Client access**: type the Gmail, choose the client or vendor, the start and end dates, and click **Give access**. Send them the text from **Copy invite**.
3. They open `view.html` and sign in with that Gmail. The rules let them read one copy of their own statement, only between the two dates.
- The reminder before the end date shows at the top of the Register. Access ends by itself, even if the Register is closed.
- Stopping, removing or ending access also deletes their online copy (after the end date: the next time the Register is open).
