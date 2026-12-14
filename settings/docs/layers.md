# Layers and environment

## Layered sources

`parse_settings_layers(sources: list[str]) -> Settings` parses each source and merges them from low to high precedence: a later source wins. If a source has a parse error, the result holds only `error_line`, which is the line number inside that source.

```tigr
from settings import parse_settings_layers

def main() -> None:
    defaults: str = "rows=10\nname=base\n"
    local: str = "rows=20\n"
    sources: list[str] = [defaults, local]
    config = parse_settings_layers(sources)
    name: str = config.text("name", "")
    print(config.integer("rows", 0, 1, 100), name)    # 20 base

main()
```

## Merging two objects

`merge_settings(base: Settings, overlay: Settings) -> Settings` returns a new object:

- a scalar key in `overlay` replaces the same key in `base`;
- a list in `overlay` replaces the whole list of the same name in `base`;
- everything else from `base` is kept;
- if either input has a parse error, the result holds only that `error_line` (`base` is checked first).

Scalars and lists are merged separately. If `base` has `x=1` and `overlay` has `x[]=2`, the result has both, although one file containing both lines is an error.

## Environment variables

`parse_settings_env(prefix: str, env: dict[str, str]) -> Settings` builds settings from a dictionary that you supply. It takes the names starting with `prefix` and `_` (case-sensitive), removes that part, turns every `_` into `.` and lowercases ASCII letters. With prefix `APP`, `APP_DATABASE_HOST` becomes `database.host`.

```tigr
from settings import parse_settings, parse_settings_env, merge_settings

def main() -> None:
    file_config = parse_settings("database.host=filehost\nserver.timeout=30\n")
    env: dict[str, str] = {"APP_DATABASE_HOST": "envhost", "OTHER_VAR": "ignored"}
    env_config = parse_settings_env("APP", env)
    config = merge_settings(file_config, env_config)
    host: str = config.text("database.host", "")
    timeout: str = config.text("server.timeout", "")
    print(host, timeout)    # envhost 30

main()
```

Limits:

- A key that itself contains `_` cannot be set this way.
- Names that give an empty or invalid key are skipped without an error.
- Values are taken as they are, without stripping whitespace.
- Lists cannot be set from the environment.

See also: [parsing and reading](parsing.md), [validation](validation.md).
