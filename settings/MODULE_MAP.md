# Module map

## Capabilities

Install `tigr_settings` with `daomai install tigr_settings` and import `settings`. There are no external module dependencies. Release verification covers Windows x64 and Linux x64.

| Task | Public API | Source |
| --- | --- | --- |
| Parse a local settings file and report the first invalid or duplicate assignment | `parse_settings`, `Settings.error_line` | `__init__.tg` |
| Read strings, booleans or bounded decimal integers with caller-selected defaults | `Settings.text`, `Settings.boolean`, `Settings.integer` | `__init__.tg` |
| Access nested dot-separated keys and extract a named section | `Settings.text("a.b")`, `Settings.section("a")` | `__init__.tg` |
| Read list values declared with KEY[]=VALUE syntax | `Settings.get_list` | `__init__.tg` |
| Merge defaults and overrides in deterministic precedence order | `merge_settings`, `parse_settings_layers` | `__init__.tg` |
| Overlay environment variables with a prefix onto settings | `parse_settings_env` | `__init__.tg` |
| Check required settings and validate typed scalar values | `validate_required`, `validate_text`, `validate_boolean`, `validate_integer` | `__init__.tg` |
| Declare a typed schema and validate a Settings object against it | `SettingsSchema`, `SettingsSchemaField` | `__init__.tg` |

The caller supplies text in `KEY=VALUE` or `KEY[]=VALUE` format. Booleans use lowercase `true` and `false`. Dot-separated keys (`database.host`) are stored verbatim; `section("database")` extracts a subset. Environment variables with a given prefix are mapped via `parse_settings_env`. `SettingsSchema` enforces required keys, integer bounds and boolean format.

See the [documentation](docs/README.md).

Generated from the current .tg source tree for **tigr_settings**.

- Distribution/import identifiers: `settings`

## Source ownership

- `__init__.tg`

## Public API

- `__init__.tg` — `boolean(self, key: str, fallback: bool)`
- `__init__.tg` — `get_list(self, key: str)`
- `__init__.tg` — `integer(self, key: str, fallback: int, minimum: int, maximum: int)`
- `__init__.tg` — `merge_settings(base: Settings, overlay: Settings)`
- `__init__.tg` — `parse_settings_env(prefix: str, env: dict[str, str])`
- `__init__.tg` — `parse_settings_layers(sources: list[str])`
- `__init__.tg` — `parse_settings(source: str)`
- `__init__.tg` — `required(self, key: str)`
- `__init__.tg` — `section(self, prefix: str)`
- `__init__.tg` — `SettingsSchema.optional(self, key: str, field_type: str, default: str, min_value: int, max_value: int)`
- `__init__.tg` — `SettingsSchema.require(self, key: str, field_type: str, min_value: int, max_value: int)`
- `__init__.tg` — `SettingsSchema.validate(self, settings: Settings)`
- `__init__.tg` — `text(self, key: str, fallback: str)`
- `__init__.tg` — `validate_boolean(settings: Settings, key: str)`
- `__init__.tg` — `validate_integer(settings: Settings, key: str, minimum: int, maximum: int)`
- `__init__.tg` — `validate_required(settings: Settings, keys: list[str])`
- `__init__.tg` — `validate_text(settings: Settings, key: str, allow_empty: bool = False)`

## Dependencies

- No import edges found.
