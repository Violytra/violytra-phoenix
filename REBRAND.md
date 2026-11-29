# Violytra Phoenix Rebrand / Bootstrap Inventory

This document tracks the mechanical rebrand and migration bootstrap from Sunbird to Violytra Phoenix.

## Status

Bootstrap started. This is **not** a complete rebrand. The fork currently preserves upstream Sunbird code/identifiers in many places to avoid breaking builds while the migration is planned.

## Completed in bootstrap

- [x] Forked `sunbird-tools/sunbird` to `Violytra/violytra-phoenix`.
- [x] Added `NOTICE` with Violytra + upstream Sunbird attribution and EUPL-1.2 note.
- [x] Added this `REBRAND.md` inventory.
- [x] Updated `README.md` with Violytra Phoenix bootstrap identity and upstream attribution.
- [x] Added bootstrap note to `AGENTS.md`.
- [x] Changed default update/feed endpoint constants in `crates/runtime/src/update.rs` to Violytra placeholders (TODO: real endpoints).
- [x] Renamed mobile settings row title/comment from Sunbird to Violytra (`crates/runtime-mobile/src/settings/mod.rs`).
- [ ] Mechanical rename of remaining user-facing "Sunbird" branding across UI/docs/scripts.
- [ ] Update all update/feed endpoints (`assets.sunbird.tools`, `sunbird.tools`) across scripts/docs/workflows.
- [ ] Rename package/app identifiers, env vars, and artifact names where safe.
- [ ] Audit signing keys/trust model for Violytra distribution.
- [ ] Remove/replace Sunbird bundled plugin catalog defaults with Violytra catalog.
- [ ] Establish Violytra Phoenix plugin manifest/API compatibility layer and migration docs.

## Known files containing "sunbird" (initial `git grep -il sunbird`)

- .gitattributes
- .github/assets/sunbird-dark.svg
- .github/assets/sunbird-light.svg
- .github/workflows/site.yml
- AGENTS.md
- Cargo.lock
- Cargo.toml
- README.md
- crates/inject/build.rs
- crates/inject/src/http.rs
- crates/inject/src/main.rs
- crates/inject/src/shortcuts.rs
- crates/loader/build.rs
- crates/loader/src/lib.rs
- crates/loader/winres.rs
- crates/runtime-desktop/src/accessories.rs
- crates/runtime-desktop/src/commands.rs
- crates/runtime-desktop/src/composer.rs
- crates/runtime-desktop/src/config.rs
- crates/runtime-desktop/src/context_menu.rs
- crates/runtime-desktop/src/discord.rs
- crates/runtime-desktop/src/discord_version.rs
- crates/runtime-desktop/src/fetch/curl.rs
- crates/runtime-desktop/src/fetch/winhttp.rs
- crates/runtime-desktop/src/gpui.rs
- crates/runtime-desktop/src/headers.rs
- crates/runtime-desktop/src/health.rs
- crates/runtime-desktop/src/icons.rs
- crates/runtime-desktop/src/js/ui.rs
- crates/runtime-desktop/src/lib.rs
- crates/runtime-desktop/src/located.rs
- crates/runtime-desktop/src/mana_theme.rs
- crates/runtime-desktop/src/members.rs
- crates/runtime-desktop/src/modal.rs
- crates/runtime-desktop/src/notices.rs
- crates/runtime-desktop/src/onboarding.rs
- crates/runtime-desktop/src/os.rs
- crates/runtime-desktop/src/recovery.rs
- crates/runtime-desktop/src/restart.rs
- crates/runtime-desktop/src/server_tooltip.rs
- crates/runtime-desktop/src/settings.rs
- crates/runtime-desktop/src/shortcuts.rs
- crates/runtime-desktop/src/toolbar.rs
- crates/runtime-mobile/src/discord_update.rs
- crates/runtime-mobile/src/lib.rs
- crates/runtime-mobile/src/loader.rs
- crates/runtime-mobile/src/settings/mod.rs
- crates/runtime-mobile/src/settings/pages.rs
- crates/runtime-mobile/src/settings/theme.rs
- crates/runtime-mobile/src/settings/updater.rs
- crates/runtime/phoenix.d.ts
- crates/runtime/src/installer.rs
- crates/runtime/src/js/mod.rs
- crates/runtime/src/lib.rs
- crates/runtime/src/platform.rs
- crates/runtime/src/remote.rs
- crates/runtime/src/update.rs
- crates/sigs/src/locate/settings.rs
- crates/themes/src/lib.rs
- crates/themes/src/manifest.rs
- crates/themes/src/store.rs
- crates/ui-desktop/src/dashboard.html
- crates/ui-desktop/src/lib.rs
- crates/ui-desktop/src/linux.rs
- crates/ui-desktop/src/macos.rs
- crates/ui-desktop/src/webview.rs
- crates/ui-desktop/src/windows.rs
- plugins/member-count/src/index.ts
- plugins/platform-indicators/src/index.ts
- scripts/dev-linux.sh
- scripts/dev-macos.sh
- scripts/dev.ps1
- scripts/site.nu
- scripts/sunbird-linux.sh
- scripts/sunbird-macos.sh
- web/tools/bundle-plugins.ts

## Rename guardrails

- Do **not** blindly replace `sunbird` in code identifiers, env vars, protocol fields, or binary formats without checking runtime/build compatibility.
- Preserve EUPL-1.2 license text and upstream attribution.
- Treat update endpoints, signing keys, package IDs, and plugin catalogs as security-sensitive changes.
- Keep Phoenix/Discord host assumptions explicit; this fork is a Violytra Phoenix bootstrap, not a finished Violytra product.