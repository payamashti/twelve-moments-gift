# Twelve Moments — interactive gift preview

This repository contains a complete, standalone static preview of a 12-month surprise date-night gift. The December glass workshop and January piano concert artwork is embedded directly into **index.html**, so no third-party image hosting is needed.

## Website

Once GitHub Pages is configured, open:

https://payamashti.github.io/twelve-moments-gift/

## How it works

Tap a month to open its page. For December and January, swipe to wipe the frosted-glass overlay or use the reveal button. Later months show placeholders.

## Enable GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, change **Source** to **GitHub Actions**.
3. Open the **Actions** tab and check **Publish Twelve Moments**. If the initial run failed because Pages was disabled, choose **Run workflow** on the main branch.

The `.github/workflows/publish-pages.yml` file automatically republishes when files on the `main` branch change.

## Backup and privacy

The public repository backs up the full source of **this visual preview**. Download it any time with **Code → Download ZIP**. This is not the separate backend app with password-protected editing, persistent storage, or scheduled release rules. GitHub Pages only serves static files.

**Important:** The repository is public and December/January artwork and experience details are accessible. Do not share the link with the gift recipient before you intend to disclose those activities.
