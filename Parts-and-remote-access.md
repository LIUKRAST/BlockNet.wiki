A `BlockNetTarget` says which settings to open: a position and the name of a part. The part with an empty name is the block entity itself. You need this page only if a block has more groups of settings, if you configure a block of another mod, or if you open settings from far away.

# More groups in one block
Think of a panel with four gauges in one block, each with its own settings. Each gauge is a `BlockNetConfigurable`:
```java
public class GaugePanelBlockEntity extends BlockEntity {
    private final Map<String, Gauge> gauges = new LinkedHashMap<>();

    public GaugePanelBlockEntity(BlockPos pos, BlockState state) {
        super(MyBlockEntityTypes.GAUGE_PANEL.get(), pos, state);
        for (String slot : List.of("top_left", "top_right", "bottom_left", "bottom_right")) gauges.put(slot, new Gauge());
    }

    public @Nullable Gauge getGauge(String slot) {
        return gauges.get(slot);
    }

    @Override
    protected void saveAdditional(CompoundTag tag, HolderLookup.Provider registries) {
        super.saveAdditional(tag, registries);
        gauges.forEach((slot, gauge) -> {
            CompoundTag gaugeTag = new CompoundTag();
            gauge.settings.save(gaugeTag, registries);
            tag.put(slot, gaugeTag);
        });
    }

    @Override
    protected void loadAdditional(CompoundTag tag, HolderLookup.Provider registries) {
        super.loadAdditional(tag, registries);
        gauges.forEach((slot, gauge) -> gauge.settings.load(tag.getCompound(slot), registries));
    }

    public class Gauge implements BlockNetConfigurable {
        private final BlockNetSettings settings = new BlockNetSettings();
        private final IntSetting threshold = settings.add("threshold", new IntSetting(MyCategories.BEHAVIOUR, 50, 0, 100));

        @Override
        public BlockNetSettings getSettings() {
            return settings;
        }

        @Override
        public Component getTitle() {
            return Component.translatable("gui.my_mod.gauge");
        }

        @Override
        public void onSettingsChanged() {
            setChanged();
        }
    }
}
```
Tell BlockNet how to find them, on both sides.

**NeoForge**: a capability, whose context is the name of the part.
```java
private static void registerCapabilities(RegisterCapabilitiesEvent event) {
    event.registerBlockEntity(BlockNetCapabilities.CONFIGURABLE, MyBlockEntityTypes.GAUGE_PANEL.get(), (panel, part) -> panel.getGauge(part));
}
```
**Fabric**: an API lookup.
```java
BlockNetLookups.CONFIGURABLE.registerForBlockEntity((panel, part) -> panel.getGauge(part), MyBlockEntityTypes.GAUGE_PANEL);
```
Always return the same instance for the same part: when it changes, BlockNet thinks that the block was replaced and closes the screen.

A click with a wrench opens only the part with an empty name. For the others, find the clicked part in your block and open it on the server:
```java
BlockNetScreens.open(serverPlayer, BlockNetTarget.of(pos, "top_left"));
```
This doesn't check that the player holds a wrench, only that they are close enough and have the [permission](Permissions). To check it too, and close the screen when they put the wrench away, pass the access:
```java
BlockNetTarget target = BlockNetTarget.of(pos, "top_left");
BlockNetScreens.open(serverPlayer, target, BlockNetAccess.wrench(target));
```
A [menu](Menus) registered for the block entity type is used for its parts too: the factory receives the part that was opened.

# Blocks of other mods
The same capability or lookup gives settings to a block entity you didn't write. Return them for the part with an empty name, and a click with a wrench opens them:
```java
event.registerBlockEntity(BlockNetCapabilities.CONFIGURABLE, BlockEntityType.BELL,
        (bell, part) -> part.isEmpty() ? bell.getData(MyAttachments.BELL_SETTINGS) : null);
```
You must save the values yourself, for example in a data attachment.

# Opening from far away
A control desk that changes the settings of the doors linked to it:
```java
public boolean openDoor(ServerPlayer player, BlockPos door) {
    return BlockNetScreens.open(player, BlockNetTarget.of(door), (p, settings) ->
            !isRemoved() && p.canInteractWithBlock(worldPosition, 4) && linkedDoors.contains(door));
}
```
The `BlockNetAccess` replaces the check of the distance from the door. It runs when the screen opens and then each tick: when it returns `false`, the screen closes. The permissions of the door are still checked, so a desk can't open a door that belongs to someone else.

The block must be loaded on the server **and** on the client of the player, so it works inside their render distance. `open` returns `false` if the server can't open the screen.

`BlockNetScreens.close(player)` closes the screen of a player, and `BlockNetScreens.getOpen(player)` says which one is open. Each player can have only one.
