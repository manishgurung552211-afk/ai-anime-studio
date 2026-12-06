AI Anime Studio — installable web app starter

WHAT THIS IS
- A mobile-friendly Progressive Web App (PWA) prototype.
- Includes image/video prompt creation, prompt saving in browser storage, and links to external generation services.
- It does NOT yet generate images or videos directly inside the app. Those require connecting a model/API and handling its usage limits securely.

HOW TO USE ON ANDROID
1. Upload the contents of this folder to a secure HTTPS host (GitHub Pages is one free option).
2. Open the published HTTPS address in Chrome on Android.
3. Tap Chrome's three-dot menu.
4. Choose "Install app" or "Add to Home screen".
5. Open AI Anime Studio from your home screen.

FREE HOSTING OPTION: GITHUB PAGES
1. Create/sign in to a GitHub account.
2. Create a new public repository named ai-anime-studio.
3. Upload all files and folders from this ZIP (index.html, manifest.webmanifest, sw.js, icons/).
4. In repository Settings > Pages, choose deploy from branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS URL on your phone.

IMPORTANT
- This is a PWA, not an APK or App Store package.
- To publish native Android/iOS store apps, further packaging, testing and developer accounts are needed.
- Keep any future API keys on a secure backend; never put private keys in browser JavaScript.
