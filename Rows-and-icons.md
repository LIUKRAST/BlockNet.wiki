Everything in this page is registered on the client.

**NeoForge**: the event `RegisterBlockNetVisualsEvent`, on the mod bus.
```java
bus.addListener((RegisterBlockNetVisualsEvent event) -> {
    event.registerIcon(MyCategories.SECURITY, BlockNetIcons.LOCK);
});
```
**Fabric**: the callback `RegisterBlockNetVisualsCallback.EVENT`, in your client initializer.
```java
RegisterBlockNetVisualsCallback.EVENT.register(registry -> {
    registry.registerIcon(MyCategories.SECURITY, BlockNetIcons.LOCK);
});
```

# Tab icons
```java
event.registerIcon(MyCategories.BEHAVIOUR, BlockNetIcons.WRENCH);
event.registerIcon(MyCategories.SECURITY, BlockNetIcons.LOCK);
event.registerIcon(MyCategories.VISUAL, BlockNetIcons.EYE);
```
A `BlockNetIcon` can come from:

| Method | Icon |
|---|---|
| `BlockNetIcons.WRENCH`, `LOCK`, `EYE`, `HOME`, `DEFAULT` | included in BlockNet |
| `BlockNetIcon.item(() -> item)` | an item |
| `BlockNetIcon.stack(() -> stack)` | an item stack, asked again on each frame |
| `BlockNetIcon.block(() -> state)` | a block in 3D, which turns while hovered or selected |
| `BlockNetIcon.sprite(id)` | a sprite in `textures/gui/sprites` |
| `BlockNetIcon.sheet(texture, textureSize, column, row)` | a 16x16 cell of a square texture |
| `(graphics, context) -> ...` | anything you draw |

If you draw it yourself, fill the square given by `context.x()`, `context.y()` and `context.size()`: a theme can change the size. The context also says if the icon is hovered, selected or disabled.

# A row of icons for an enum
Enums are shown as a menu. Give an icon to each value and they become a row of buttons, with the name of the value as tooltip:
```java
event.registerEnumIcons(DoorAnimation.class, animation -> switch (animation) {
    case NORMAL -> BlockNetIcon.block(Blocks.STONE::defaultBlockState);
    case VANILLA -> BlockNetIcon.block(Blocks.GRASS_BLOCK::defaultBlockState);
    case SLAM -> BlockNetIcon.block(Blocks.ANVIL::defaultBlockState);
});
```
An icon can also be a model you draw, like these cable grips:

![The three styles of a cable grip](images/cable-grip-hover.png)

If the icons don't fit, two arrows let the player move through them.

# Your own row
A row edits one setting. Extend one of these classes:

| Class | Use |
|---|---|
| `LabeledRow<T>` | the title on the left and your control on the right |
| `ExpandableRow<T>` | the same, with a content that opens below |
| `SwitchRow`, `SliderRow`, `ChoiceRow`, `IconChoiceRow`, `ColorRow` | the included rows, to add something to them |
| `SettingRow<T>` | an empty row: you decide everything |

The row works on a `SettingContext`:

| Method | Use |
|---|---|
| `value()` | the value to show |
| `setValue(value)` | shows the new value and sends it to the server |
| `editable()` | if the player can change it |
| `valueOf("key")` | the value of another setting of the block, or `null` if the player can't see it |

This is the row of the key from [Settings](Settings#your-own-type): a button to hold, visible only if there is a key.
```java
public class KeyRow extends LabeledRow<UUID> {
    private final HoldButton unbind;

    public KeyRow(SettingContext<UUID> context) {
        super(context);
        unbind = add(new HoldButton(Component.translatable("gui.my_mod.key.unbind"), () -> context.setValue(KeySetting.NONE)));
        refresh();
    }

    // Called when any setting of the block changes
    @Override
    public void refresh() {
        unbind.visible = !context.value().equals(KeySetting.NONE);
    }

    // Returns the height needed below the first line
    @Override
    protected int layoutControl(int x, int y, int controlWidth) {
        unbind.setRectangle(controlWidth, 16, x, y + 2);
        return 0;
    }
}
```
Register it for the type of the setting:
```java
event.registerRow(KeySetting.TYPE, (setting, context) -> new KeyRow(context));
```

Ready widgets with the look of the theme are in `net.liukrast.blocknet.api.client.widget`: `BlockNetButton`, `BlockNetIconButton`, `BlockNetSwitch`, `BlockNetSlider`, `BlockNetTextField`, `ColorPicker`, `ColorSwatch`, `HoldButton` and `PlayerLabel` (the face and the name of a player).

## A row that changes height
Call `requestLayout()` when the height may have changed, and return the new height from `layoutControl`. The "Redstone" row of the doors extends `SwitchRow` and adds a warning when the door also has a key:

![A warning below the redstone switch](images/garage-door-overview-key.png)

```java
public class RedstoneRow extends SwitchRow {
    private static final Component WARNING = Component.translatable("gui.my_mod.redstone.warning");
    private List<FormattedCharSequence> warning = List.of();

    public RedstoneRow(SettingContext<Boolean> context) {
        super(context);
    }

    @Override
    public void refresh() {
        super.refresh();
        requestLayout();
    }

    private boolean isUnsafe() {
        Object key = context.valueOf("key");
        return context.value() && key != null && !key.equals(KeySetting.NONE);
    }

    @Override
    protected int layoutControl(int x, int y, int controlWidth) {
        super.layoutControl(x, y, controlWidth);
        warning = isUnsafe() ? Minecraft.getInstance().font.split(WARNING, getWidth() - PADDING * 2) : List.of();
        return warning.isEmpty() ? 0 : warning.size() * 10 + PADDING;
    }

    @Override
    protected void renderWidget(GuiGraphics graphics, int mouseX, int mouseY, float partialTick) {
        super.renderWidget(graphics, mouseX, mouseY, partialTick);
        for (int i = 0; i < warning.size(); i++) {
            graphics.drawString(Minecraft.getInstance().font, warning.get(i), getX() + PADDING, getY() + LINE_HEIGHT + i * 10, 0xFFFFC83D);
        }
    }
}
```
Use `BlockNetTheme.current().text()` and the other colors of the theme for normal text, so the row fits every theme.
