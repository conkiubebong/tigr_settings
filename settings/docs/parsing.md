# Parsing and reading

## Input format

`parse_settings(source: str) -> Settings` reads one assignment per line.

| Line | Meaning |
|---|---|
| `key=value` | sets `key`; the line is split at the first `=` |
| `key[]=value` | appends `value` to the list named `key` |
| empty, or starting with `#` | ignored |

- Whitespace around the line, the key and the value is stripped, so CRLF input works.
- Keys may contain ASCII letters, digits, `_`, `.` and `-`.
- There is no quoting, no escaping and no trailing comment: in `a="x" # y` the value is `"x" # y`.
- A dot in a key has no special meaning to the parser. `database.host` is stored as written.

## Parse errors

Parsing stops at the first bad line and stores its 1-based number in `error_line` (0 means success). A line is bad when:

- it has no `=`, or nothing before it;
- the key contains a character that is not allowed;
- a key is assigned twice;
- the same name is used both as `key` and as `key[]`.

After an error, `text`, `boolean` and `integer` return the fallback, `required` returns `False` and `get_list` returns an empty list. Check `error_line` to report the problem.

```tigr
from settings import parse_settings

def main() -> None:
    config = parse_settings("rows=5\nrows=7\n")
    print(config.error_line)              # 2
    print(config.integer("rows", 1, 0, 10))    # 1, the fallback

main()
```

## Typed reads

| Method | Returns |
|---|---|
| `text(key: str, fallback: str) -> str` | the value, or `fallback` when the key is absent. An empty value is returned as `""` |
| `boolean(key: str, fallback: bool) -> bool` | `True` for `true`, `False` for `false` (lowercase only), otherwise `fallback` |
| `integer(key: str, fallback: int, minimum: int, maximum: int) -> int` | a signed decimal integer within the inclusive bounds, otherwise `fallback` |
| `required(key: str) -> bool` | `True` when the key exists and its value is not empty |

`integer` accepts digits with an optional leading `-` (no `+`, no decimal point). Values outside the signed 64-bit range give the fallback. The fallback itself is not checked against the bounds.

```tigr
from settings import parse_settings

def main() -> None:
    config = parse_settings("name=a=b\nrows=42\nenabled=true\nempty=\n")
    name: str = config.text("name", "")
    print(name)                                   # a=b
    print(config.integer("rows", 0, 1, 100))      # 42
    print(config.integer("rows", 7, 1, 10))       # 7, 42 is out of bounds
    print(config.boolean("enabled", False))       # True
    print(config.required("empty"))               # False

main()
```

## Sections

`section(prefix: str) -> Settings` returns a new object holding only the keys that start with `prefix` followed by a dot, with that part removed. Lists are included. A parse error carries over to the section.

```tigr
from settings import parse_settings

def main() -> None:
    config = parse_settings("database.host=localhost\ndatabase.port=5432\nserver.workers=4\n")
    database = config.section("database")
    host: str = database.text("host", "")
    workers: str = database.text("workers", "absent")
    print(host)       # localhost
    print(workers)    # absent

main()
```

## Lists

`get_list(key: str) -> list[str]` returns the values of all `key[]=` lines in order, or an empty list. Lists are separate from scalar values: `text` does not see them.

```tigr
from settings import parse_settings

def main() -> None:
    config = parse_settings("tags[]=alpha\ntags[]=beta\n")
    tags: list[str] = config.get_list("tags")
    for tag in tags:
        print(tag)

main()
```

## Fields

`Settings` exposes `values: dict[str, str]`, `list_keys: list[str]`, `list_items: list[str]` (parallel to `list_keys`) and `error_line: int`. After a parse error, `values` still holds the assignments read before the bad line.

See also: [layers and environment](layers.md), [validation](validation.md).
