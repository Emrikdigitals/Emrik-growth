# Emrik Growth — PWA

This folder is an installable Progressive Web App.

Files:
- index.html — the app
- manifest.json — app identity/install settings
- sw.js — offline caching
- icon.svg — app icon

To install it on a phone, the files need to be served from an HTTPS website.
A free static host such as GitHub Pages or Cloudflare Pages can do this.
Once hosted, open the site in your phone browser and choose "Add to Home Screen"
(or "Install app", depending on the browser).

The app stores habit data locally on the device using localStorage.
