# Trove privacy

Trove keeps your saves on your phone. There is no Trove server and no account with the developer.

## What stays on the phone

- Your saves: links, notes, titles, AI text, collections and the grocery list.
- Photos and videos you save into Trove, in the app's own storage.
- Your Gemini API key, in the app's private settings.

## What leaves the phone

- **Gemini analysis.** When Trove analyses a save, the content it needs (page text, a caption, a photo or a video, your notes) is sent to Google's Gemini API using your own key. On the free tier, Google may use that content to improve its products.
- **Reading saved links.** To analyse a saved link, Trove fetches that page or post directly.
- **Backup file (only if you export one).** The file is written where you choose, for example a folder in your own Drive.
- **Auto-backup and sync (only if you turn on Google sign-in).** Trove keeps a backup and sync file in the hidden app area of your own Google Drive (the `drive.appdata` scope). That area does not appear in your Drive file list. Trove can read and write it, and you can remove access at any time from your Google account permissions. Photos, videos, the grocery list and the Gemini key are not included.

## What Trove does not do

- No analytics, crash reporting or advertising SDKs.
- No servers other than Google's Gemini, Google sign-in and Google Drive APIs, and the pages you save.
- Nothing is sold or shared with anyone else.

## Removing your data

Uninstalling Trove removes its saves, media and key from the phone. A backup file you exported, and the Drive app-data copy, stay until you delete them. To remove the Drive copy, revoke Trove's access in your Google account permissions.

Questions about privacy: open an issue in this repository.
