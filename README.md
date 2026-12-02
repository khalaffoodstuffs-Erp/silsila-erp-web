# Silsila ERP Web Deployment

This repository contains the GitHub Pages deployment workflow only. The actual application source remains in the private repository:

- Source: https://github.com/khalaffoodstuffs-Erp/silsila-erp
- Branch: `mobile/flutter-app`
- Web app is built from `mobile/` and published to GitHub Pages.

## One-time setup

1. Create a GitHub fine-grained personal access token for the private source repository `silsila-erp`.
2. Grant it **Contents: Read-only** access (plus repository metadata, which GitHub requires).
3. In this repository, open **Settings → Secrets and variables → Actions → New repository secret**.
4. Set the secret name to `SOURCE_REPO_TOKEN` and paste the token value. Never put the token in a commit or chat.
5. Open **Actions → Deploy Silsila ERP Web → Run workflow**.

The workflow checks out the private source, builds Flutter Web with the correct Pages base path, and deploys the compiled site. The private source repository is not copied into this public repository.

## Latest interface update

The dashboard now uses a responsive Arabic RTL ERP shell with a persistent desktop sidebar, mobile navigation drawer, activity switcher, structured module cards, and explicit labels for modules still under development.

Dashboard update: executive overview with right-side main navigation and left-side notifications and quick access panels.


Official application shell: responsive Arabic RTL dashboard with the original Silsila logo, right-side navigation, central executive overview, and left-side alerts and quick actions.


## Latest application source validation

The private Flutter source now includes the Arabic employee directory route and the web platform entrypoint. The source workflow validates Flutter analysis, widget tests, and a production web build before the Pages workflow publishes the app.

Web app URL: https://khalaffoodstuffs-erp.github.io/silsila-erp-web/

The deployment workflow checks out the current `mobile/flutter-app` branch at build time. A successful Pages workflow confirms deployment; it does not by itself certify that every ERP module is production-ready.


## Latest official sign-in and brand release

- Guest/demo preview entry has been removed; the application opens the official sign-in screen.
- The original Silsila mark is included in the sign-in and registration branding, the authenticated app header, and the browser/PWA icon.
- This release is built from the private source branch `mobile/flutter-app` and published only after Flutter analysis and a production web build succeed.
