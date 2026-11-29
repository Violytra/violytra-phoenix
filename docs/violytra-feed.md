# Violytra Phoenix Artifact Feed (Draft)

Draft schema for Violytra Manager beta/stable install/update support.

## Goals

- Support `stable` and `beta` channels for Violytra Phoenix builds.
- Provide checksums and signing metadata for manager verification.
- Allow rollback to last known good build.

## Feed shape (draft)

`version.json` (per channel or combined):

```json
{
  "format": 1,
  "product": "violytra-phoenix",
  "channels": {
    "stable": {
      "version": "1.4.0",
      "code": 10400,
      "notes": "https://github.com/Violytra/violytra-phoenix/releases/tag/v1.4.0",
      "artifacts": {
        "android-arm64": {
          "url": "https://assets.violytra.app/phoenix/stable/...",
          "sha256": "...",
          "size": 0
        }
      }
    },
    "beta": {
      "version": "1.4.0-beta.1",
      "code": 104001,
      "notes": "...",
      "artifacts": {}
    }
  }
}
```

## Manager requirements

- Channel preference: Stable/Beta (already added in Manager settings).
- Verify SHA-256 before install.
- Verify signature/trust metadata before install (TBD).
- Keep previous installed artifact for rollback.
- Expose "no-plugin/fallback" recovery when Phoenix boot fails.

## Open items

- Final artifact naming and hosting.
- Signing key/trust chain for Phoenix artifacts.
- Compatibility metadata (min Phoenix build, Discord version, ABI).
- Delta updates vs full artifacts.