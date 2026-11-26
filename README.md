# Kharcha

A salary-to-salary budget app. It runs in the browser, installs to the phone's home screen,
and keeps each user's data in a Google Sheet in their own Google Drive. There is no server.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | Your Google OAuth client ID (the only thing you edit) |
| `privacy.html` | Privacy policy, linked from the app and the Google sign-in screen |
| `terms.html` | Terms of service, linked from the app and the Google sign-in screen |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Lets the app install and open offline |

## One-time setup (about 20 minutes)

### 1. Put the app online
1. Create a new **public** GitHub repository called `kharcha` and upload all the files.
2. In the repository, go to **Settings > Pages**, set **Source** to "Deploy from a branch", pick `main` and `/ (root)`, and save.
3. The app is at `https://<your-username>.github.io/kharcha/`.

### 2. Create the Google project
1. Go to [console.cloud.google.com](https://console.cloud.google.com), sign in, and create a project called **Kharcha**.
2. **APIs & Services > Library**: enable **Google Sheets API** and **Google Drive API**.
3. **Google Auth Platform** (or **OAuth consent screen**):
   - App name: **Kharcha**. User support email: your email.
   - Audience: **External**.
   - App home page: `https://<your-username>.github.io/kharcha/`
   - Privacy policy: `https://<your-username>.github.io/kharcha/privacy.html`
   - Terms of service: `https://<your-username>.github.io/kharcha/terms.html`
   - Authorized domain: `<your-username>.github.io`
   - Data access (scopes): add only `.../auth/drive.file`.
   - While testing, add the Google accounts of you and your friends under **Test users** (up to 100).
4. **Clients** (or **Credentials > Create credentials > OAuth client ID**):
   - Application type: **Web application**, name **Kharcha web**.
   - Authorized JavaScript origins: `https://<your-username>.github.io`
   - No redirect URIs are needed.
5. Copy the **Client ID** and paste it into `config.js`, then upload `config.js` again.

### 3. Privacy and terms pages
Replace `CONTACT_EMAIL` in `privacy.html` and `terms.html` with the email you want people to contact.

### 4. Opening it to everyone
While the project is in **Testing**, only test users can sign in. When you are ready, press
**Publish app** on the Audience page. Because Kharcha only uses `drive.file`, which is not a
sensitive scope, users should not see an "unverified app" warning and there is no 100-user limit.
Google may still ask you to verify the app name and logo (brand verification) before it shows
the Kharcha name and icon on the sign-in screen.

## How it works
- Sign in uses Google Identity Services. The sign-in token lasts about an hour. After that the app
  shows **Sign in to sync**; entries added in the meantime wait on the phone and are sent after signing in.
- The app finds its own sheet in the user's Drive by a hidden tag (`appProperties.kharcha = 1`),
  so a user can sign in on a new phone and get their data back.
- Sheet tabs: `Entries`, `Categories`, `Accounts`, `Subscriptions`, `Goals`, `GoalCosts`, `Settings`.
  The app does all calculations; the sheet only stores data. Users can open it from Settings.
