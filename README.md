# Put My Wardrobe on your Android phone

## 1. Host it free (GitHub Pages)
1. Unzip wardrobe-pwa.zip on your computer.
2. Create a free account at github.com.
3. Click + (top right) > New repository. Name it `wardrobe`, choose Public, click Create repository.
4. Click "uploading an existing file", drag in all the unzipped files (not the zip or a folder), click Commit changes.
5. Open Settings > Pages. Under Build and deployment choose "Deploy from a branch", branch `main`, folder `/ (root)`, then Save.
6. Wait a few minutes and refresh. GitHub shows your address: https://YOURNAME.github.io/wardrobe/

The app's code is public. Your clothes and photos are not uploaded; they stay on your phone. Never upload a backup file to the repository.

## 2. Install on Android
1. Open the address in Chrome while online and wait a few seconds.
2. Tap the three dots > Add to Home screen (or Install app) > Install.
3. Open it from the new icon. Then turn on airplane mode and open it again to confirm it works offline.

## 3. Bring your data over
In your old app: Insights > Export. In the installed app: More > Import, and pick that file.

## Updating later
Upload the new files and raise the version number in sw.js (it is now `wardrobe-v3`). Close and reopen the app twice.

## Keep your data safe
Export a backup regularly. Clearing Chrome's site data can erase your wardrobe.
