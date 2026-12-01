# Twelve Moments — interactive gift preview

This repository contains a complete, standalone static preview of a 12-month surprise date-night gift. Only the currently released artwork is embedded into **index.html**, so no third-party image hosting is needed.

## Website

Once GitHub Pages is configured, open:

https://payamashti.github.io/twelve-moments-gift/

## How it works

Tap a month to open its page. December is available to open and wipe away the frosted-glass overlay. Unreleased months, including January, show lock symbols. The frost completes when 80% of the surface is cleared.

## Enable GitHub Pages

1. Open repository **Settings → Pages**.
2. Under **Build and deployment**, change **Source** to **GitHub Actions**.
3. Open the **Actions** tab and check **Publish Twelve Moments**. If the initial run failed because Pages was disabled, choose **Run workflow** on the main branch.

The `.github/workflows/publish-pages.yml` file automatically republishes when files on the `main` branch change.

## Backup and privacy

The public repository backs up the full source of **this visual preview**. Download it any time with **Code → Download ZIP**. This is not the separate backend app with password-protected editing, persistent storage, or scheduled release rules. GitHub Pages only serves static files.

**Important:** GitHub Pages and the repository are public. A visual lock does not protect content retained in previous commits; earlier public versions remain accessible through Git history. Only publish surprises after they are ready to be shared, and use a private editing system for genuine secrecy.
