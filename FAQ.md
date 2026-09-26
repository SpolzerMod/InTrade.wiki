### Can players duplicate items with InTrade?

No known way. Items are moved out of the inventory the moment they are offered and are saved while the trade is open. Any change resets both confirmations and restarts the lock, so a last-second swap is always visible. If you find a way, please open an issue.

### Money doesn't show up in the trade window

Check the startup log. `Currencies: experience` without `money` means Vault found no economy plugin. Install one that supports Vault (EssentialsX, CMI and others) and restart. Also check that the player has `intrade.currency.money`.

### The request says the player is not allowed to trade

The target has no `intrade.use`. This happens with `open-to-everyone: false` when the player's rank has no `intrade.player`, see [Permissions](Permissions).

### A player says their items disappeared after a trade was cancelled

They are kept for them. Ask them to free some inventory space and type `/trade claim`.

### Can Bedrock players trade?

Yes, through Geyser and Floodgate. The window is the same, amounts are typed in a native Bedrock form. Requests also come as a form with Accept and Deny.

### Does it work on Spigot?

No, InTrade needs Paper 1.21.7 or newer, or a fork of Paper such as Purpur.

### Can I disable sneak + right-click?

Set `requests.sneak-click: false` for everyone, or remove `intrade.sneak` from certain players.

### Where do I report a bug?

In [Issues](https://github.com/SpolzerMod/InTrade/issues). Please include your Paper and InTrade versions and the error from the console, if there is one.
