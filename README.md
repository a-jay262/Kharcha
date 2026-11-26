<p align="center">
  <img src="icon-192.png" width="72" alt="Kharcha icon">
</p>

<h1 align="center">Kharcha</h1>

<p align="center">
  A salary-to-salary budget app that keeps your data in your own Google Drive.<br>
  <a href="https://a-jay262.github.io/kharcha/"><b>Open Kharcha</b></a> ·
  <a href="https://github.com/a-jay262/kharcha/issues/new?template=access-request.yml"><b>Request access</b></a> ·
  <a href="https://a-jay262.github.io/kharcha/privacy.html">Privacy</a> ·
  <a href="https://a-jay262.github.io/kharcha/terms.html">Terms</a>
</p>

<p align="center">
  <img src="docs/2-home.png" width="200" alt="Home screen">
  <img src="docs/3-add.png" width="200" alt="Adding a spend">
  <img src="docs/4-savings.png" width="200" alt="Savings">
  <img src="docs/5-goal.png" width="200" alt="A goal with its savings projection">
</p>

## What it does

Most budget apps count from the 1st of the month. Kharcha counts from **one salary to the next**, so your budget lines up with when you actually get paid, whatever date that is.

- **Budget by category.** Set a monthly budget per category and see what is left as you spend.
- **Accounts and wallets.** Banks, cash on hand, and JazzCash, Easypaisa, SadaPay or NayaPay, each with its own balance.
- **ATM withdrawals and transfers.** Move money between your own accounts without it counting as spending.
- **Savings that add up on their own.** Whatever is left of a salary is added to your savings when the next one comes in. Amounts stay hidden until you tap the eye.
- **Subscriptions and packages.** Netflix, phone packages and the like, with when they renew and a one-tap "log a payment".
- **Goals.** Plan big costs like a degree, a car or a wedding month by month, and see your savings with and without them.
- **History and trends.** Every past salary period, what you spent per category, and where you went over.
- **Works offline.** Add a spend without internet; it syncs when you are back online.

## Your data stays yours

Kharcha has no server and no database. When you sign in, it creates a Google Sheet called **Kharcha** in your own Google Drive and saves everything there.

- Kharcha asks for one Google permission, `drive.file`. It can only see files it created, not the rest of your Drive, email or contacts.
- Nobody else can see your numbers, including the person who made the app.
- You can open the sheet any time from Settings, and delete it whenever you like.

Read the full [privacy policy](https://a-jay262.github.io/kharcha/privacy.html).

## Getting access

Kharcha is in testing, so Google only lets approved accounts sign in for now.

1. [Open an access request](https://github.com/a-jay262/kharcha/issues/new?template=access-request.yml) with the Google account you want to use.
2. You will get a reply on the issue once your account is added.
3. Open **[a-jay262.github.io/kharcha](https://a-jay262.github.io/kharcha/)** and tap **Continue with Google**.

Issues are public, so the Gmail address in your request is visible to anyone. Use an address you are comfortable sharing.

## Using it on your phone

- **Android (Chrome):** open the link, tap the menu (⋮), then **Add to Home screen**.
- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.

It opens like a normal app, full screen, with its own icon.

### First-time setup
Setup takes about two minutes:
1. Your usual salary and currency.
2. Your accounts and wallets, with today's balance in each.
3. A budget for each category. Rename, remove or add your own.
4. Any savings you already have, and where you keep what is left of your salary.
5. Your latest salary, so tracking starts from the right day.

You can change all of it later in Settings.

### Good to know
- Google sign-in lasts about an hour. After that, tap **Sign in to sync**. Anything you added in the meantime is kept on the phone and sent then.
- On a new phone, sign in with the same Google account and your data comes back.
- To leave, sign out in Settings, delete the Kharcha sheet from your Drive, and remove Kharcha at [myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Something not working?
[Report a problem](https://github.com/a-jay262/kharcha/issues/new?template=bug-report.yml). Please hide amounts before attaching screenshots.

## Running your own copy
Kharcha is plain HTML and JavaScript with no build step. To host it under your own Google Cloud project, follow [SETUP.md](SETUP.md).

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `config.js` | The Google OAuth client ID |
| `privacy.html`, `terms.html` | Privacy policy and terms of service |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Installing to the home screen and opening offline |

---

Made by [@a-jay262](https://github.com/a-jay262).
