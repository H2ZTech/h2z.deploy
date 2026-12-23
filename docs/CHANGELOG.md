# Changelog

Machines installed with `install.sh` look for new commits on `main` of this repo; an update then pulls the
current `:latest` images. When only an image changed, add a line here so those machines see the update.

## 2026-12-23
- Frontend: a browser tab in the background releases its event streams, so approvals and other clicks no longer
  get stuck when several tabs of the same site are open.
- AI: OpenRouter (Muse Ember 1.1) can be chosen on the AI model page; OpenCode 2.6.7.
