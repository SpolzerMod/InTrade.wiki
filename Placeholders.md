Requires [PlaceholderAPI](https://www.spigotmc.org/resources/6245/). No expansion download needed, InTrade registers the placeholders itself.

| Placeholder | Shows |
| --- | --- |
| `%intrade_trades%` | Number of trades of an online player. Trades with the same partner count once per `stats.pair-cooldown-minutes` |
| `%intrade_trading%` | `true` while the player has a trade open |
| `%intrade_accepting%` | `false` if the player turned requests off with `/trade toggle` |
| `%intrade_top_<n>_name%` | Name of the player in place `n` of the top |
| `%intrade_top_<n>_trades%` | Their number of trades |

`n` is from 1 to 10. An empty place shows `-` and `0`.

The top is updated every minute and after each trade.

Example for a hologram or a scoreboard:

```
1. %intrade_top_1_name% - %intrade_top_1_trades%
2. %intrade_top_2_name% - %intrade_top_2_trades%
3. %intrade_top_3_name% - %intrade_top_3_trades%
```
