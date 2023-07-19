# Common problems and possible solutions

### Signature mismatch
- This means your server doesn't have the *signature key* for Overthrow. You can get this key from the ``Overthrow\keys`` folder. You need to place this in ``<server-root>\keys``. Alternatively you can disable signature verification **(not recommended unless you know the risks!)**

### Gendarmerie / soldiers don't spawn / come after I've killed them
- Overthrow uses logic in determining which areas reinforcements will be sent, and it might be that the town you are holding out in isn't currently being prioritized by this logic. You can force enemies to respawn by going outside of the spawn range and coming back. It is also possible that a bug has occurred but please test things out before submitting a bug report!

### The game won't start no matter how long I wait
- Reduce the amount of mods you have loaded. Overthrow has a breaking point when a lot of mods are loaded and might get stuck during loading with too many mods. If the game doesn't start even with the minimum possible amount of mods, please submit a bug report with the ``.rpt`` file included.