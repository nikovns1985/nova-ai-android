# NOVA AI — Android MVP 0.1 (cloud build)

## Build in GitHub Actions from a phone
1. Create a new GitHub repository named `nova-ai-android`.
2. Upload the contents of this folder to the repository root, including the hidden `.github` folder.
3. Open the repository's Actions tab.
4. Select `Build NOVA AI APK` and press `Run workflow`, or push a commit to `main`.
5. Open the completed workflow run, find Artifacts, and download `NOVA-AI-debug-APK`.
6. Extract the downloaded artifact ZIP and install `app-debug.apk` on Android.

## First prototype commands
- «назад»
- «домой»
- «открой настройки»
- «открой камеру»

The app asks for confirmation before running a recognized command.
The project is not yet connected to an AI model or arbitrary natural-language app automation.
