# BiteLog: standalone calorie tracker

Files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## Host free on GitHub Pages
1. Create a new public repository on github.com, for example `bitelog`.
2. Choose "Add file" > "Upload files", upload all five files, then commit.
3. Go to Settings > Pages. Under "Branch", choose `main` and `/ (root)`, then Save.
4. Wait about a minute. Your app is at https://<your-username>.github.io/bitelog/

## Set it up on your phone
1. Open the link in Chrome (Android) or Safari (iPhone).
2. Add it to your home screen: Chrome menu > "Add to Home screen" / "Install app", or Safari Share > "Add to Home Screen".
3. Open Settings in BiteLog, paste your OpenAI API key (platform.openai.com > API keys), then tap "Save and test".
4. Set a monthly usage limit at platform.openai.com > Settings > Limits.

## Notes
- Your log stays on each device (IndexedDB). Use Export backup and Import backup to move it between phone and desktop, and export regularly.
- Your API key is stored only in that browser and is sent only to api.openai.com. It is never part of the repository.
- To use a different model, enter its name in Settings (the default is gpt-6-luna).

## Updating
To update an existing install, upload the new files to the same GitHub repository and overwrite the old ones. Your data stays on your device. Reopen the app once or twice so it picks up the new version.
