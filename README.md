# Achievehaus schemas

JSON Schemas for the files Achievehaus reads, so your editor gives you
autocomplete, validation and hover-docs.

These files are **generated** from Achievehaus's own types — don't edit them by
hand. Each config file the app writes already points at its schema with a
`$schema` key, so JetBrains and VS Code pick it up automatically.

## Config areas (`v1/`)

Served over `raw.githubusercontent.com`, for example:

```
https://raw.githubusercontent.com/achievehaus/schemas/main/v1/overlay.schema.json
```

| file | area |
|---|---|
| `recording.schema.json` | clip length and screenshots |
| `storage.schema.json` | the storage cap and keep rules |
| `overlay.schema.json` | the in-game overlay |
| `privacy.schema.json` | the telemetry level |
| `detectors.schema.json` | the detector sources and the console |
| `game-recognition.schema.json` | how a game is recognised |
| `machine.schema.json` | machine-local settings (OBS, capture, output folder) |

## Versioning

The path carries the schema version (`v1`). A new `v2` appears only on a
breaking schema change, so an editor never validates an old file against a
newer schema. Within a version the schemas only ever gain optional fields.
