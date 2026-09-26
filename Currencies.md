Besides items, players can add up to three currencies to their offer. Each one appears in the window only when it's available.

| Currency | Needs | Notes |
| --- | --- | --- |
| Money | Vault and an economy plugin (EssentialsX, CMI and others) | Uses your economy's formatting, cents included |
| Experience | nothing | Whole levels only |
| Points | PlayerPoints | Whole points only |

If Vault is installed but no economy plugin registered with it, the console says so on startup and money is simply not shown.

## Entering an amount

Left click on a currency opens a field. Players can type:

* `1500`, `1 500`, `1500.50` or `1500,50`
* `2.5k`, `1m`, `1b` (Russian `к`, `м`, `б` work too)

<img src="images/amount.png" width="360" alt="Amount input">

The **All** button puts in the whole balance. Leaving the field empty or typing `0` clears the amount.

A player can't offer more than they have. The balance is checked again right before the exchange, so spending the money elsewhere during the trade won't work.

## If the economy refuses

Some economy plugins have a balance limit. If the receiver can't get the amount, the trade stops, all balances are put back and the window stays open.

## Turning a currency off

For everyone, in `config.yml`:

```yaml
currencies:
  playerpoints:
    enabled: false
```

For some players only, with permissions, see [Permissions](Permissions#money-only-for-higher-ranks).
