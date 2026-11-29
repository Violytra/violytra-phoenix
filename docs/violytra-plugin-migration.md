# Violytra Phoenix Plugin Migration (Draft)

Violytra Phoenix uses the Sunbird/Discord Phoenix runtime base (QuickJS, typed `phoenix.*` API, permissioned plugins). This is a **clean break** from legacy Violytra RN/Xposed plugins.

## Legacy -> Phoenix mapping

| Legacy Violytra | Violytra Phoenix |
|---|---|
| JS bundle loaded into Hermes/RN | QuickJS plugin bundle (`.js`) with `// @` metadata header |
| `violytra.*` bridge / RN patching | `phoenix.*` API (gateway, discord, ui, commands, settings, storage, etc.) |
| Native DEX/JAR plugins | Not supported in MVP; evaluate WASM/native extension path later |
| Theme plugins (colors/fonts/icons/emoji via Android hooks) | Phoenix theme/font APIs where available; Android asset-hook parity is MVP gap |
| Repo index v1 / `violytra.reseam` ecosystem | New Violytra Phoenix plugin catalog/feed (TBD), signed/checksummed artifacts |

## Manifest/header

Bundled plugins use `manifest.ts` + `// @` banner. Supported keys include:

- `description`, `version`, `author`
- `enabled false` (default off)
- `warning`, `unlisted`
- `min-violytra <version>` (preferred; `min-sunbird` accepted for legacy)
- `permissions gateway discord http messages hooks`

## Migration checklist

1. Identify legacy plugin feature: patch, command, UI, theme, storage, network.
2. Map to `phoenix.*` capabilities; drop unsupported RN/Xposed internals.
3. Declare minimal permissions.
4. Repackage as Phoenix plugin bundle.
5. Test on Violytra Phoenix Android build with no-plugin/fallback recovery.

## Open decisions

- Final Violytra plugin manifest format for external repos (JSON/TS).
- Plugin signing/trust model for third-party repos.
- Compat shim for common legacy APIs (only if cheap).
- Theme/font/icon/emoji asset pipeline for Android Phoenix.
