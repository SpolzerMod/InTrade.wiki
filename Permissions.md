By default every player can trade and staff permissions belong to operators. You don't have to set anything up.

## Players

Given to everyone by default. `intrade.player` includes all of them.

| Permission | Allows |
| --- | --- |
| `intrade.use` | Sending and accepting requests, `/trade claim` |
| `intrade.sneak` | Sending a request by sneak + right-click |
| `intrade.toggle` | `/trade toggle` |
| `intrade.history` | Own history |
| `intrade.currency.money` | Trading money |
| `intrade.currency.experience` | Trading experience levels |
| `intrade.currency.playerpoints` | Trading points |

A player without `intrade.use` also can't receive requests. A currency without permission is shown greyed out in the window.

## Staff

Operators only by default. `intrade.admin` includes all of them.

| Permission | Allows |
| --- | --- |
| `intrade.history.others` | `/trade history <player>` |
| `intrade.reload` | `/trade reload` |
| `intrade.bypass.distance` | Trading across any distance and worlds |
| `intrade.bypass.cooldown` | No delay between requests |
| `intrade.bypass.blocked` | Trading items from `blocked-items` |

`intrade.*` gives everything.

## Trading only from a certain rank

1. In `config.yml` set:

   ```yaml
   permissions:
     open-to-everyone: false
   ```

2. Run `/trade reload`. Now nobody can trade until they get permission.
3. Give it to the rank, for example with LuckPerms:

   ```
   /lp group vip permission set intrade.player true
   ```

Ranks that inherit from `vip` get it too.

## Money only for higher ranks

Trading stays open for everyone, only money is taken away:

```
/lp group default permission set intrade.currency.money false
/lp group vip permission set intrade.currency.money true
```
