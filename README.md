# North End Costing app – setup (one time, about 20 minutes)

There are two parts:

* **apps-script/** – the recorder. It runs in *your* Google account, watches the live costing file's name,
  and saves a snapshot every time the name changes. It stores everything in your Drive
  (folder **North End Costing App**: `costing-history.json` + the sheet **Costing History (auto)**).
* **app/** – the phone app (Android APK, and optionally an iPhone home-screen app).

The recorder only **reads** Masud bhai's file. It never changes it, and editor or viewer access is enough.

---

## Part 1 – the recorder (Google Apps Script)

Use the Google account that can open the live costing file.

1. Go to **script.google.com** → **New project**. Rename it *North End Costing Recorder*.
2. Click the gear (**Project Settings**) → tick **Show "appsscript.json" manifest file in editor**.
3. Back in the editor:
   * Open **Code.gs** → delete what is there → paste everything from `apps-script/Code.gs`.
   * Click **+** → **Script** → name it `Seed` → paste everything from `apps-script/Seed.gs`.
   * Open **appsscript.json** → replace it with `apps-script/appsscript.json`.
   * Press **Save** (Ctrl+S).
4. In the function list at the top choose **setup** → **Run**.
   Google asks for permission → **Review permissions** → choose your account →
   **Advanced** → **Go to North End Costing Recorder** → **Allow**.
   Wait about a minute. The log should say `Setup done. Current version: …V03.12…`
   Check your Drive: folder **North End Costing App** is there with the history file and the sheet.
5. **Deploy** → **New deployment** → gear icon → **Web app**:
   * Execute as: **Me**
   * Who has access: **Anyone**
   * **Deploy** → copy the **Web app URL** (ends with `/exec`).
6. Test: open `<that URL>?key=northend` in a browser. You should see a page full of numbers.

The app password is `northend` (capitals and spaces don't matter, so "North End" works too).
To change it, edit `APP_PASSWORD` at the top of Code.gs, save, then
**Deploy → Manage deployments → edit (pencil) → Version: New version → Deploy**.

**Day to day you do nothing extra.** Update the costing file as usual. When you rename it to the next
version (V03.13 …), the recorder picks it up within 10 minutes. If you ever need to record without
renaming, run `recordNow` from the editor.

## Part 2 – the Android app (GitHub, same as your other apps)

1. On GitHub create a new **private** repository, e.g. `northend-costing-app`.
2. Upload **everything inside the `app` folder** (including the `.github` folder and `debug.keystore`).
3. In the repo open `www/config.js` → pencil icon → paste your Web app URL between the quotes → **Commit**.
4. Open the **Actions** tab: "Build Android app" runs by itself (about 5–8 minutes).
5. When it is green, open **Releases** (right side of the repo page) → download **NorthEnd-Costing.apk**
   → send it to the phone → install (allow "install unknown apps" once).
6. Open the app, type the password once. Done.

Every later change you commit rebuilds the APK, and it installs over the old one.
The numbers never live inside the APK, so a reinstall loses nothing.

## iPhone (optional)

iPhones can't install APKs. The same app can run from a web address and be added to the home screen:

1. Repo **Settings → Pages → Source: GitHub Actions**.
   (On a free GitHub plan Pages needs the repo to be **public**. The code holds no costing numbers,
   but then use a less guessable password than `northend`.)
2. **Actions → Publish iPhone web app → Run workflow**.
3. Open the address it shows in **Safari** on the iPhone → Share → **Add to Home Screen**.

## What the app shows

* **Home** – latest version, how many coffees cost more or less, biggest changes, the
  Espresso Roast 1kg line, bean price moves, and numbers to check.
* **Coffees** – every finished coffee (our coffees first, then client blends; new ones appear by
  themselves with a NEW tag). Tap for history, double-tap to jump to the recipe. Recipes go
  coffee → blend → roasted beans → green bean, always as they were in the version you picked.
* **Green beans** – price per kg with the full shipment history (date, LC) plus every recorded version.
* **Versions** – one entry per file name. Tap for the version report (what changed, new items,
  recipe changes, prices to check) with a **Share** button.

Months before V03.12 come from the two hand-made history files (finished goods Dec 2025 – Oct 2026,
all Brazil and Singapore shipments). Those months have costs but no recipes.
