# tigr_settings

Parse and validate typed application settings from `KEY=VALUE` text, layered sources and environment variables. Pure Tigr with no dependencies. Tested on Windows x64 and Linux x64.

## Install

```
daomai install tigr_settings
```

## Quick start

```tigr
from settings import parse_settings

def main() -> None:
    config = parse_settings("server.host=localhost\nserver.port=8080\n")
    server = config.section("server")
    host: str = server.text("host", "127.0.0.1")
    port: int = server.integer("port", 80, 1, 65535)
    print(host, port)    # localhost 8080

main()
```

## Imports

| Import | Gives | Pages |
|---|---|---|
| `settings` | parsing, typed reads, sections, lists, merging, environment overlay, validation | [Parsing and reading](settings/docs/parsing.md), [Layers and environment](settings/docs/layers.md), [Validation](settings/docs/validation.md) |

Full index: [settings/docs/README.md](settings/docs/README.md). Licence: [MIT](settings/LICENSE-MIT) or [Apache-2.0](settings/LICENSE-APACHE).
