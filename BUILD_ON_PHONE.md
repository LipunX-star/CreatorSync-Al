# Build CreatorSync AI (.apk) Directly From Your Android Phone

1. Open **GitHub.com** in **Chrome** (turn on **Desktop site**).
2. Create a new repository (for example `creatorsync-apk`), then unzip and upload the files from this folder (including `.github/workflows/build-apk.yml`).
3. Open the **Actions** tab in your repository — GitHub will automatically build the APK in ~2 minutes (or tap **Run workflow**).
4. Open the completed workflow run, scroll to **Artifacts**, download **CreatorSync-AI-APK**, unzip it, and tap `app-debug.apk` to install on your phone.

## Included Android Features
- Native Android gallery/file picker support for uploading long videos and custom YouTube thumbnails (`WebChromeClient.onShowFileChooser`).
- Persistent local storage for your linked YouTube channels, Facebook Pages, Gemini API key, and daily schedule.
- Native Android Back-button navigation with double-tap exit confirmation.
