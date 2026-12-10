# Hobby Quest

A gamified tracker for games, books, running and the gym. It syncs between your devices through your own free Firebase project and installs on your iPhone home screen.

Setup takes about 15 minutes, in four parts.

---

## 1. Create your Firebase project

1. Go to https://console.firebase.google.com and sign in with your Google account.
2. Click **Create a project** (or **Add project**). Name it `hobby-quest`. You can turn Google Analytics off. Finish creating it.

## 2. Turn on email sign-in

1. In the left menu, open **Build → Authentication** and click **Get started**.
2. On the **Sign-in method** tab, choose **Email/Password**, switch on the first toggle and click **Save**.

The app uses email and password rather than "Sign in with Google" because Google sign-in is unreliable inside iPhone home-screen apps.

## 3. Create the database and lock it down

1. In the left menu, open **Build → Firestore Database** and click **Create database**.
2. Pick a location. For New Zealand, `australia-southeast1 (Sydney)` is the closest. You can't change this later.
3. Start in **production mode** and click **Create**.
4. Open the **Rules** tab. Replace everything there with the contents of `firestore.rules` from this folder, then click **Publish**. With these rules, only your account can read or write your data.

## 4. Get your app keys

1. Click the gear icon next to **Project overview**, then open **Project settings**.
2. Under **Your apps**, click the web icon `</>`. Name the app `Hobby Quest`. Leave Firebase Hosting unticked. Click **Register app**.
3. Firebase shows a `firebaseConfig = { ... }` block. Copy the values into `firebase-config.js` in this folder, replacing each `PASTE...` value.

These keys are designed to be public, so it's fine that they're visible in your GitHub repo. Your data is protected by the rules from step 3.

---

## 5. Put it online with GitHub Pages

1. Sign in at https://github.com (create a free account if you need one) and go to https://github.com/new.
2. Name the repository `hobby-quest`, set it to **Public** and click **Create repository**.
3. On the next page, click **uploading an existing file**. Drag in **everything inside this folder**, including the `icons` folder. Click **Commit changes**.
4. Go to the repo's **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. After a minute or two, your app is live at `https://YOUR-USERNAME.github.io/hobby-quest/`.

## 6. Install it on your iPhone

1. Open that link in **Safari**. It has to be Safari for this to work.
2. Tap the **Share** button, then **Add to Home Screen**, then **Add**.
3. Open Hobby Quest from your home screen. Tap **Create an account** and sign up with your email and a password.
4. On your computer, open the same link and sign in with the same email and password. Both devices now stay in sync.

## Bring over what you logged in the Claude version

1. In the Claude version, scroll to **Backup and restore** and click **Copy backup**.
2. In the new app, open **Backup and restore**, paste the backup into the box and tap **Restore from pasted backup**.

---

## Good to know

- **Offline:** you can log without signing in again or having a connection. Entries sync the next time you're online.
- **Updates:** to change the app, replace the files in your GitHub repo (open a file → pencil icon, or upload new versions). Your phone picks up the new version the next time you open the app.
- **Backups:** use **Save backup file** now and then. It saves everything you've logged to a file you keep.
- **Cost:** a personal log stays far inside Firebase's free plan. You never need to add a payment method.
