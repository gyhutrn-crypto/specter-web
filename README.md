# SPECTER Web

A responsive, installable web-based browsing workspace for iPhone and desktop.

## Included in this version

- Multi-tab interface with address/search field.
- Back, forward, reload, and home controls.
- Quick links for common sites.
- Responsive layout for narrow and wide screens.
- Appearance scale and tab-position controls.
- Local image/video background library using IndexedDB.
- Image slideshow intervals of 15, 30, or 60 seconds.
- Tap a video background to stop it and return to the normal background.
- PWA manifest and a small offline app-shell service worker.
- Settings are stored locally on each device.

## Important limitations

This is a website, not a standalone browser engine. Websites may block iframe embedding through their security headers; those sites must be opened in the device's browser. Browser history/navigation controls apply to navigation initiated in the current tab and cannot inspect cross-origin page internals.

Backgrounds and preferences are local to each device. Cloud sync and end-to-end encrypted sync are not implemented. The website cannot provide a system-wide VPN or control traffic from other apps.

## Cost and safety

- No paid APIs, subscriptions, backend, or external service is used by this code.
- No Actions workflow is required to develop or host the static files.
- Never commit passwords, access tokens, API keys, or personal data to this public repository.
- GitHub Pages hosting is a separate setting and should only be enabled after checking the current account/repository billing and Pages terms.

## Current status

Initial implementation committed. Manual device/browser verification and hosting configuration are still required.