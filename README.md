# BiteLog: standalone calorie tracker

App files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png

## 1. Host the app free on GitHub Pages (public repository)
1. On github.com, create a new **public** repository, for example `bitelog`.
2. Choose "Add file" > "Upload files", upload the five app files, then commit.
3. Go to Settings > Pages. Under "Branch", choose `main` and `/ (root)`, then Save.
4. About a minute later, the app is live at https://<your-username>.github.io/bitelog/

## 2. Create a private data repository for sync
1. Create a second repository, for example `bitelog-data`, and set it to **Private**. Leave it empty: no README needed.
2. Create a token: GitHub > your profile picture > Settings > Developer settings > Personal access tokens > **Fine-grained tokens** > Generate new token.
   - Name: BiteLog sync. Expiration: up to 1 year (put a reminder in your calendar to renew it).
   - Repository access: **Only select repositories**, then choose `bitelog-data`.
   - Permissions: Repository permissions > **Contents: Read and write**. Leave everything else as is.
   - Generate it and copy the token (it starts with `github_pat_`).
3. In BiteLog, go to Settings > Sync with GitHub. Enter `your-username/bitelog-data` and the token, then tap **Connect and sync**.
4. Do the same on your other device, using the same repository and token.

BiteLog refuses to connect to a public repository, so your log can't be exposed by mistake.

## 3. Phone setup
1. Open the app link in Chrome (Android) or Safari (iPhone).
2. Add it to your home screen: Chrome menu > "Add to Home screen" / "Install app", or Safari Share > "Add to Home Screen".
3. In Settings, add your OpenAI API key and tap "Save and test". Set a monthly spending limit at platform.openai.com.

## How sync works
- Each device keeps a full local copy, so the app works offline.
- Changes are pushed to the data repository a couple of seconds after you save. New data is pulled when you open the app, switch back to it, or tap the sync status in the header.
- If both devices change the same entry, the most recent change wins. Deletions sync too.
- Data is stored as JSON: `meals/YYYY-MM.json`, `weights.json`, `bouts.json`, `settings.json`. Every save is a commit, so the repository history is your backup.
- Your OpenAI key and GitHub token stay on each device and are never written to the repository.
- If the token expires, sync shows an error in the header. Create a new token and reconnect; no data is lost.

## Updating the app
Upload the new files to the `bitelog` app repository, replacing the old ones. Your data isn't affected. Reopen the app once or twice so it picks up the new version.
