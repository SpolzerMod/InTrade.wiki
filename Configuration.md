Everything is in `plugins/InTrade/config.yml`. Every option has a comment in the file itself. Apply changes with `/trade reload`, except the `storage` section, which needs a restart.

## Requests

```yaml
requests:
  expire-seconds: 60
  cooldown-seconds: 5
  sneak-click: true
  max-distance: 0
  same-world: false
```

* `max-distance` - how close players must be, in blocks. `0` means no limit.
* `same-world: true` - players in different worlds can't trade.
* `sneak-click: false` - only the command sends requests.

Staff with `intrade.bypass.distance` and `intrade.bypass.cooldown` ignore these limits.

## Safety timings

```yaml
safety:
  change-lock-seconds: 3
  highlight-seconds: 6
  confirm-seconds: 3
```

`confirm-seconds: 0` completes the trade right when the second player presses Ready. We don't recommend it on public servers: the countdown is what gives players a moment to notice a last-second swap.

## Blocking items and worlds

```yaml
blocked-items:
  - BEDROCK
  - SPAWNER
disabled-worlds:
  - event_world
```

Material names are the same as in `/give`. Blocked items can't be put into the window, unless the player has `intrade.bypass.blocked`.

## Turning currencies off

```yaml
currencies:
  money:
    enabled: false
```

See [Currencies](Currencies).

## Sounds

Each sound is a sound id and a pitch. Set a sound to `""` to turn it off, or lower `volume` for all of them.

```yaml
sounds:
  volume: 0.6
  completed: entity.player.levelup 1.2
  countdown: ""
```

## History

```yaml
history:
  enabled: true
  keep-days: 90
```

Old trades are deleted on startup. `keep-days: 0` keeps them forever. Trade counts and the top are never deleted.

For `storage` and MySQL see [History and storage](History-and-storage).
