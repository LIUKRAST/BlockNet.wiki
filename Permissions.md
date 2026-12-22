All the checks run on the server, when the screen opens and at each change. Players can't skip them with a modified client.

# The whole block
| Method of `BlockNetConfigurable` | Question |
|---|---|
| `canOpenScreen(player)` | Can they open the screen? By default, the same as `canConfigure` |
| `canConfigure(player)` | Can they change anything? |
| `canReach(player, pos)` | Are they close enough? |

This door can be changed by everyone until it has an owner, then only by the owner and the co-owners:
```java
@Override
public boolean canConfigure(Player player) {
    return !owner.isPresent() || owner.isOwner(player) || coOwners.get().contains(player.getUUID());
}
```

![The owner, the co-owners and the key of a door](images/garage-door-security.png)

To let everyone look without changing, return `true` from `canOpenScreen`: the rows are shown disabled.

The open screen is checked each tick. If the player walks away, puts the wrench away or loses the permission, it closes by itself. It also closes if the block is broken or replaced.

# One setting
| Method of `BlockNetSetting` | Question |
|---|---|
| `canView(player)` | Does the player see it? If not, there is no row and the value is never sent |
| `canEdit(player)` | Can they change it? If not, the row is disabled |
| `valueFor(player)` | Which value do they receive? Use it to hide a part of the real one |
| `sanitize(player, value)` | Is the new value valid? See [Settings](Settings#checking-values) |

For example, a setting that only operators see:
```java
settings.add("unbreakable", new BooleanSetting(MyCategories.SECURITY, false) {
    @Override
    public boolean canView(Player player) {
        return player.hasPermissions(2);
    }
});
```

`canView` is checked again after each change, so settings can appear and disappear while the screen is open. For the door, "Co-Owners" appears after someone claims the door.

# Don't leak values
BlockNet hides the values only on its own screen. If you also write them in `getUpdateTag`, every player near the block receives them. Give `save` the list of the settings that are safe to send:
```java
settings.save(tag, registries, List.of(duration, color));
```
