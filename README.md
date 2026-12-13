# CoopConnect Mobile App Config Pointer

This read-only public repository holds the single `app-config.json` pointer read by the CoopConnect mobile app on startup.

- **Only the repository owner (`Walesadel`) can edit this file.**
- To migrate all installed mobile apps to a new WordPress domain without rebuilding the APK, edit `apiBase` and `siteUrl` in `app-config.json` and commit to `main`.
- Contains no secrets, tokens, or member data.
