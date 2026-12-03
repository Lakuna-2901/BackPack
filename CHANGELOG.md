# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([Skailys/BackPack](https://github.com/Skailys/BackPack)) and in this fork's git history.

## [0.4-lakuna.3] — 2026-12-03

Unofficial port of [Skailys/BackPack](https://github.com/Skailys/BackPack) to Paper 1.21.1 / Java 21. License: GPL-3.0 (unchanged from the original).

### Port changes
- Build updated to Paper API 1.21.1 (io.papermc.paper) and Java 21; Lombok updated; plugin.yml api-version set to 1.21.
- Shulker-box contents are saved reliably on close, quit and disconnect; if the shulker item itself is gone, the contents are dropped at the player's feet with a warning instead of vanishing.
- Config permission-name typo fixed (the bypass permission now works); watchdog interval adjusted.
- 0.4-lakuna.3: removed a duplicate `sleeping` key in config.yml.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
