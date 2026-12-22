# Tabata Pulse

A browser-based Tabata interval timer that can be installed on iPhone as a
Progressive Web App (PWA).

## Deploy with GitHub Pages

1. Push this repository to GitHub on the `main` branch.
2. In the repository, open **Settings → Pages** and select **GitHub Actions**
   as the build and deployment source.
3. The workflow deploys the app after each push. Its public URL appears in the
   **Actions** tab after the first successful deployment.

The app uses relative asset paths, so it works both at a GitHub Pages project
URL and when served from the repository root.

## Install on iPhone

1. Open the deployed URL in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Launch **Tabata Pulse** from the Home Screen.

The app is cached for offline use after its first successful load.
