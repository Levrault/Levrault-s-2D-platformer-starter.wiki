Player abilities are contained inside his `abilities` variable. It's simple dictionary with bool data ( e.g.`double_jump = false`). To unlock a new ability, the player must collect a `UnlockAbility` (see `UnlockAbility.tscn`) item (I keep it to his simplest form so It can be customized to your need easily) to update his `abilities` dictionary and enable him to do the new action.

When the player collect a new ability, a check is made inside his state machine to check if the action can be done.

```python
if owner.abilities["double_jump"]:
	max_jump_count = 2
```

Since in almost all metroidvania game, when an ability is acquire, you cannot acquired it again (logic), that why the `UnlockAbility.tscn` are linked to the save file. If the player already has the ability, the scene free itself at loading.

