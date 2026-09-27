1. Download `InTrade-<version>.jar` from [Releases](https://github.com/SpolzerMod/InTrade/releases).
2. Put it into the `plugins` folder.
3. Restart the server.

On the first start InTrade creates `plugins/InTrade/` with `config.yml`, `lang/en.yml`, `lang/ru.yml` and the `trades.db` database. Paper also downloads two small libraries (HikariCP and the MySQL driver), so the server needs internet access once.

That's it, players can already trade items and experience levels. For money and points see [Currencies](Currencies).

## Requirements

| | |
| --- | --- |
| Server | Paper 1.21.1 - 26.3 (or a fork of Paper) |
| Java | whatever your Paper version needs, 21 or newer |

## Optional plugins

| Plugin | What it adds |
| --- | --- |
| Vault + an economy plugin | Money in trades |
| PlayerPoints | Points in trades |
| PlaceholderAPI | [Placeholders](Placeholders) |
| Floodgate | Bedrock players type amounts in a native form |

## Updating

Replace the jar and restart. Your config and language files are kept; new options take their default values until you add them.
