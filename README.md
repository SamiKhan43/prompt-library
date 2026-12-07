# Prompt Library

A lightweight prompt library that runs entirely in your browser. Save, search, tag, pin, and copy prompts; import and export JSON backups; or optionally sync across devices using a private GitHub Gist.

## Run locally

Open `index.html` in a browser. No build step or package installation is required.

## Publish with GitHub Pages

1. Upload `index.html` and this `README.md` to the root of a GitHub repository.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select your branch and the `/ (root)` folder, then save.
4. Open the published URL shown in the Pages settings.

## Data and privacy

Prompts and preferences are stored in the browser's local storage on the current device. Use **Export** regularly to download a JSON backup. Import that file on another device to restore your prompts.

Use the theme button in the top bar to switch between light and dark mode. The app follows your system preference until you choose a mode, then remembers your choice on that device.

Optional Gist sync requires a GitHub personal access token with the `gist` scope. The token and Gist ID are stored in this browser's local storage. Anyone who can access this browser profile may be able to access the token; disconnect sync and remove the token when it is no longer needed. Gist sync sends prompt data to GitHub.

## Browser support

Use a modern browser with JavaScript and local storage enabled. The interface uses the system color-scheme preference and adapts to narrow screens.
