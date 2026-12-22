BlockNet has the same features on 1.21.1 and on 26.3. Most differences come from Minecraft itself.

| 1.21.1 | 26.3 |
|---|---|
| NeoForge | NeoForge and Fabric |
| `ResourceLocation` | `Identifier` |
| `GuiGraphics` | `GuiGraphicsExtractor` |
| `renderWidget(...)` in the rows | `extractWidgetRenderState(...)` |
| `graphics.drawString(...)` | `graphics.text(...)` |
| `player.canInteractWithBlock(...)` | `player.isWithinBlockInteractionRange(...)` |
| `RegisterBlockNetVisualsEvent` | `RegisterBlockNetVisualsEvent` on NeoForge, `RegisterBlockNetVisualsCallback.EVENT` on Fabric |
| `BlockNetCapabilities.CONFIGURABLE` | the same on NeoForge, `BlockNetLookups.CONFIGURABLE` on Fabric |

# Saving on 26.3
Block entities save with `ValueOutput` and `ValueInput`:
```java
@Override
protected void saveAdditional(ValueOutput output) {
    super.saveAdditional(output);
    settings.save(output);
}

@Override
protected void loadAdditional(ValueInput input) {
    super.loadAdditional(input);
    settings.load(input);
}
```
For the [parts](Parts-and-remote-access) of a block, use `output.child("top_left")` and `input.childOrEmpty("top_left")`. The methods with `CompoundTag` are still there, for `getUpdateTag`.

# Multiloader projects
Settings, rows, icons and menus can stay in the common module. Only the registration is different, and both loaders give a `BlockNetVisualsRegistry`:
```java
// Common
public static void registerVisuals(BlockNetVisualsRegistry registry) {
    registry.registerIcon(MyCategories.BEHAVIOUR, BlockNetIcons.WRENCH);
}

// NeoForge, in the constructor of the client mod class
bus.addListener((RegisterBlockNetVisualsEvent event) -> MyVisuals.registerVisuals(event));

// Fabric, in the client initializer
RegisterBlockNetVisualsCallback.EVENT.register(MyVisuals::registerVisuals);
```
