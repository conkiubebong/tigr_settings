# settings documentation

`settings` turns `KEY=VALUE` text into a `Settings` object with typed reads. It works on strings you supply: it does not open files or read the process environment itself.

| Page | Covers |
|---|---|
| [Parsing and reading](parsing.md) | the input format, parse errors, typed reads, sections, lists |
| [Layers and environment](layers.md) | defaults with overrides, merging, environment variable overlay |
| [Validation](validation.md) | required keys, type checks, schemas |

## Public names

| Name | Page |
|---|---|
| `parse_settings`, `Settings` | [Parsing and reading](parsing.md) |
| `parse_settings_layers`, `merge_settings`, `parse_settings_env` | [Layers and environment](layers.md) |
| `validate_required`, `validate_text`, `validate_boolean`, `validate_integer`, `SettingsSchema`, `SettingsSchemaField` | [Validation](validation.md) |

## Platforms

The module is pure Tigr with no imports. Its tests pass on Windows x64 and Linux x64.
