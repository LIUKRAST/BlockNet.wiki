A setting is a value with a tab, a default and an editor. Add it to `BlockNetSettings` with a key made of lowercase letters, digits and `_`:
```java
private final BooleanSetting sensor = settings.add("sensor", new BooleanSetting(MyCategories.BEHAVIOUR, false));
```
Read it with `sensor.get()`. The settings are shown in the order you add them.

# Included types
| Class | Value | Editor |
|---|---|---|
| `BooleanSetting(category, default)` | `Boolean` | switch |
| `IntSetting(category, default, min, max)` | `Integer` | slider |
| `FloatSetting(category, default, min, max, step)` | `Float` | slider; the decimals shown depend on the step |
| `EnumSetting<E>(category, default)` | an enum | menu, or a [row of icons](Rows-and-icons#a-row-of-icons-for-an-enum) |
| `ColorSetting(category, default)` | RGB `Integer`, without alpha | preset colors and a picker |

The "Visual" tab of the garage door has almost all of them:

![A slider, two rows of icons, two menus and a color](images/garage-door-visual-red.png)

```java
new FloatSetting(MyCategories.VISUAL, 1, 0, 10, 0.25f);                 // Animation Duration
new EnumSetting<>(MyCategories.VISUAL, DoorAnimation.NORMAL);           // Opening Animation, Closing Animation
new EnumSetting<>(MyCategories.VISUAL, DoorPosition.FRONT);             // Position
new ColorSetting(MyCategories.VISUAL, 0xFFFFFF);                        // Color
```

## Enums
The enum implements `LabeledEnum`, which gives each value a name to save and a name to show:
```java
public enum DoorPosition implements LabeledEnum {
    FRONT("front"),
    MIDDLE("middle"),
    BACK("back");

    private final String name;

    DoorPosition(String name) {
        this.name = name;
    }

    @Override
    public String getSerializedName() {
        return name;
    }

    @Override
    public Component getLabel() {
        return Component.translatable("gui.my_mod.position." + name);
    }
}
```

![A menu open on the size of a bullwheel](images/bullwheel-dropdown.png)

## Colors
The presets are the 16 dyes. The last button opens a picker for any other color, with a field for the hex code:

![The color picker](images/garage-door-color.png)

Give your own presets as the third argument. The list can be empty, to have only the picker:
```java
new ColorSetting(MyCategories.VISUAL, 0xCC6633, List.of(0xCC6633, 0x33CC66, 0x3366CC));
```

# Checking values
`sanitize` runs on the server for each value sent by a player. Return the value to store, a corrected one, or `null` to refuse it. Numbers are already kept inside their range.

The speed of a bullwheel depends on the rest of its cable line, so the wheel can refuse it. The same setting also changes how the number is written:
```java
settings.add("station_speed", new IntSetting(SETTINGS, 30, 10, 100) {
    @Override
    public @Nullable Integer sanitize(Player player, Integer value) {
        return lineAccepts(value) ? value : null;
    }

    @Override
    public String format(Integer value) {
        return value + "%";
    }
});
```

An `EnumSetting` can also show only some of the values, by overriding `values()`. The bullwheel does it for the side of the cable, which depends on the axis of the wheel. Check the value in `sanitize` too: `values()` only changes what the screen shows.

![The settings of a bullwheel](images/bullwheel.png)

# Values stored elsewhere
Sometimes the value already is in another place, like a block state. `bind` replaces the storage of the setting with a getter and a setter:
```java
EnumSetting<BullwheelSize> size = settings.add("bullwheel_size", new EnumSetting<>(SETTINGS, BullwheelSize.SMALL));
size.bind(this::getSize, this::setSize);
```
Remember that `settings.load` calls the setter too: it runs while the block entity loads, when `level` can still be `null`.

# Saving
| Method | Use |
|---|---|
| `save(tag, registries)` | All the settings, in `saveAdditional` |
| `save(tag, registries, List.of(a, b))` | Only some of them, in `getUpdateTag` |
| `load(tag, registries)` | In `loadAdditional`. Missing values don't change |

Each setting is saved with its key in upper camel case: `animation_duration` becomes `AnimationDuration`. Avoid that name for your other data.

You can add settings in an update of your mod: old worlds use the default. If you rename a key, the old value is lost.

# Your own type
Extend `BlockNetSetting<T>` with a `SettingType` and a codec. This is the key of a door. Players can only remove it, and they never receive the real one:
```java
public class KeySetting extends BlockNetSetting<UUID> {
    public static final SettingType<KeySetting> TYPE = new SettingType<>(ResourceLocation.fromNamespaceAndPath("my_mod", "key"));
    public static final UUID NONE = Util.NIL_UUID;
    public static final UUID HIDDEN = new UUID(0, 1);

    public KeySetting(SettingCategory category) {
        super(category, NONE);
    }

    public boolean isPresent() {
        return !get().equals(NONE);
    }

    @Override
    public SettingType<?> type() {
        return TYPE;
    }

    @Override
    public Codec<UUID> codec() {
        return UUIDUtil.CODEC;
    }

    // What the player receives instead of the real value
    @Override
    public UUID valueFor(Player player) {
        return isPresent() ? HIDDEN : NONE;
    }

    // The only change allowed is removing it
    @Override
    public @Nullable UUID sanitize(Player player, UUID value) {
        return value.equals(NONE) ? NONE : null;
    }
}
```
A new type needs a row to edit it: see [Rows and icons](Rows-and-icons#your-own-row). Setting classes are loaded on the server too, so don't use client classes in them.

If you only want another editor for an existing kind of value, extend that class and give it another type. The "Redstone" switch of the doors is a `BooleanSetting` with its own `TYPE`, whose row also shows a warning.
