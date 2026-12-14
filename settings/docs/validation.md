# Validation

Typed reads fall back silently. Use these checks when a wrong or missing value should be reported.

## Single checks

| Function | Result |
|---|---|
| `validate_required(settings: Settings, keys: list[str]) -> int` | 0 when every key exists and is not empty; otherwise the 1-based position in `keys` of the first one that is missing or empty; -1 after a parse error |
| `validate_text(settings: Settings, key: str, allow_empty: bool = False) -> bool` | the key exists, and is not empty unless `allow_empty` |
| `validate_boolean(settings: Settings, key: str) -> bool` | the value is exactly `true` or `false` |
| `validate_integer(settings: Settings, key: str, minimum: int, maximum: int) -> bool` | the value is a signed decimal integer within the inclusive bounds |

The three boolean checks return `False` after a parse error.

`minimum` for `validate_integer` must be at least -9223372036854775807. Passing the lowest 64-bit integer (-9223372036854775808) for a key that exists stops the program with an integer overflow.

```tigr
from settings import parse_settings, validate_required, validate_integer

def main() -> None:
    config = parse_settings("name=app\nport=99999\n")
    keys: list[str] = ["name", "host"]
    print(validate_required(config, keys))                 # 2
    print(validate_integer(config, "port", 1, 65535))      # False

main()
```

## Schemas

Declare the fields once on a `SettingsSchema`, then call `validate(settings)`. It returns a `list[str]` of error messages, empty on success.

| Method | Meaning |
|---|---|
| `require(key: str, field_type: str, min_value: int = -9223372036854775807, max_value: int = 9223372036854775807)` | the key must exist |
| `optional(key: str, field_type: str, default: str = "", min_value: int = -9223372036854775807, max_value: int = 9223372036854775807)` | the key is checked only when present |

`field_type` is `"text"`, `"boolean"` or `"integer"`. The bounds apply to integers. A required `text` field must not be empty; an optional one may be. Any other type name checks presence only.

`default` is stored for information only. `validate` does not add it to the settings, so pass the same value as the fallback when you read.

```tigr
from settings import parse_settings, SettingsSchema

def main() -> None:
    schema = SettingsSchema()
    schema.require("database.host", "text")
    schema.require("database.port", "integer", 1, 65535)
    schema.optional("server.workers", "integer", "4", 1, 64)

    config = parse_settings("database.port=99999\n")
    errors: list[str] = schema.validate(config)
    for error in errors:
        print(error)
    print(config.integer("server.workers", 4, 1, 64))    # 4

main()
```

This prints:

```
missing required key: database.host
invalid integer for key: database.port
4
```

## Messages

| Message | Cause |
|---|---|
| `parse error on line N` | the settings did not parse; this is then the only message |
| `missing required key: K` | a required key is absent |
| `invalid integer for key: K` | not an integer, or out of bounds |
| `invalid boolean for key: K` | not `true` or `false` |
| `empty value for required text key: K` | a required text value is empty |

Keys that the schema does not mention are not reported. Schemas look at scalar values only, so a `key[]` list cannot satisfy a required field.

Each declared field is a `SettingsSchemaField` in `schema.fields`, with `key`, `field_type`, `required`, `default`, `min_value` and `max_value`.

See also: [parsing and reading](parsing.md).
