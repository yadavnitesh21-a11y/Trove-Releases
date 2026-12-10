# Trove

Trove is an Android app for saving the things you want to come back to (links, notes, photos and videos) and having Google Gemini read them for you: a short description, tags, and for cooking videos the ingredients, the steps and a rough calorie estimate.

This repository is Trove's release page. It holds the signed APK releases only. The app's source code is not published here.

<img src="icon-512.png" alt="Trove icon" width="96">

## Install

1. Open [Releases](../../releases) and download the latest `trove-<version>.apk`.
2. Open the file on the phone and allow installs from this source when Android asks.
3. Android 7.0 or newer.

## Add your own free Gemini key

Trove does not ship with an API key. On first launch it asks for one. It uses Google's free Gemini tier, so each person uses their own key, and the key is saved only on the phone.

1. Tap **Get a free key** and sign in with a Google account.
2. Tap **Create API key** and copy it.
3. Paste it in Trove and tap **Save**.

You can change or replace the key later in Settings. On the free tier, analysis can be slow at busy times, and Google applies per-minute and per-day limits. Google may use free-tier content to improve its products.

## What it does

- Save from any app's share sheet: a link, a note, a photo or a video.
- Automatic AI analysis on save: title, description, tags, and for food the ingredients, the cooking steps and a rough calories and carbs estimate. The numbers are estimates, not medical or dietary advice.
- Collections, favourites, search and sort.
- Grocery list built from a recipe, with copy or share, and buttons to open it in Blinkit, Zepto, BigBasket or Swiggy Instamart. Those apps do not accept an automatic cart fill.
- Cook mode for recipes.
- "Read in..." translation of an analysed save, in English, Hindi, Marathi, Gujarati, Bengali, Tamil, Telugu, Kannada, Malayalam or Punjabi.
- Backup and restore to a file: links, notes, AI text and collections. Photos and videos are not in the backup.
- Optional Google sign-in to sync across phones and reinstalls, through a hidden app folder in your own Google Drive.
- A weekly reminder about saved items.

## Screenshots

Screenshots are on the way and will be added in [`screenshots/`](screenshots/).

## Privacy

See [PRIVACY.md](PRIVACY.md).

## If Trove will not install over an older copy

Versions up to 0.16 were signed with a key that is no longer available, so Android refuses to install 0.17 over them ("App not installed"). To keep your saves, open the old Trove and export a backup file (main screen, the down-arrow button, "Save a backup file"), uninstall the old app, install the new APK, then restore from that file. Photos and videos are not in the backup, so save anything you want to keep first.

Version 0.17 and later are signed with the same key. 0.18 also moves to a new app id, `com.yadavnitesh.trove`, so it installs as a separate app instead of updating 0.17: export a backup from 0.17 first, then uninstall it. Releases after 0.18 keep that app id, so they update each other.

## Version

Latest release: 0.18 (package `com.yadavnitesh.trove`).

