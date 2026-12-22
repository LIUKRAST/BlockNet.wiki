In this page we make the settings of a garage door.

# Depending on BlockNet
Add our maven:
```gradle
repositories {
    maven { url = "https://maven.liukrast.net" }
}
```

BlockNet is small, so the easiest way is to bundle it: players don't have to download it.

**1.21.1, NeoForge**
```gradle
dependencies {
    implementation(jarJar("net.liukrast:blocknet-1.21.1:0.3.0") {
        version { strictly "[0.3.0,0.4.0)"; prefer "0.3.0" }
    })
}
```

**26.3, NeoForge**
```gradle
dependencies {
    implementation(jarJar("net.liukrast:blocknet-neoforge-26.3:0.3.0") {
        version { strictly "[0.3.0,0.4.0)"; prefer "0.3.0" }
    })
}
```

**26.3, Fabric** (it also needs Fabric API)
```gradle
dependencies {
    implementation "net.liukrast:blocknet-fabric-26.3:0.3.0"
    include "net.liukrast:blocknet-fabric-26.3:0.3.0"
}
```

In a multiloader project, the common module compiles against `net.liukrast:blocknet-common-26.3`.

Versions are listed at https://maven.liukrast.net/net/liukrast/

Then declare the dependency, in `neoforge.mods.toml`:
```toml
[[dependencies.my_mod]]
    modId = "blocknet"
    type = "required"
    versionRange = "[0.3.0,0.4.0)"
    ordering = "NONE"
    side = "BOTH"
```

or in `fabric.mod.json`:
```json
"depends": {
  "blocknet": ">=0.3.0 <0.4.0"
}
```

# 1. Choose the tabs
Each setting belongs to a category, and each category is a tab of the screen. Keep them in one class, so more blocks can share them:
```java
public final class MyCategories {
    public static final SettingCategory BEHAVIOUR = new SettingCategory(ResourceLocation.fromNamespaceAndPath("my_mod", "behaviour"));
    public static final SettingCategory SECURITY = new SettingCategory(ResourceLocation.fromNamespaceAndPath("my_mod", "security"));
    public static final SettingCategory VISUAL = new SettingCategory(ResourceLocation.fromNamespaceAndPath("my_mod", "visual"));

    private MyCategories() {}
}
```

# 2. Add the settings to the block entity
Implement `BlockNetConfigurable` and create the settings in the constructor or in the fields:
```java
public class GarageDoorBlockEntity extends BlockEntity implements BlockNetConfigurable {
    private final BlockNetSettings settings = new BlockNetSettings();

    private final BooleanSetting manual = settings.add("manual", new BooleanSetting(MyCategories.BEHAVIOUR, false));
    private final BooleanSetting redstone = settings.add("redstone", new BooleanSetting(MyCategories.BEHAVIOUR, true));
    private final FloatSetting duration = settings.add("animation_duration", new FloatSetting(MyCategories.VISUAL, 1, 0, 10, 0.25f));
    private final ColorSetting color = settings.add("color", new ColorSetting(MyCategories.VISUAL, 0xFFFFFF));

    public GarageDoorBlockEntity(BlockPos pos, BlockState state) {
        super(MyBlockEntityTypes.GARAGE_DOOR.get(), pos, state);
    }

    @Override
    public BlockNetSettings getSettings() {
        return settings;
    }

    // Called on the server after a player changes something
    @Override
    public void onSettingsChanged() {
        setChanged();
        level.sendBlockUpdated(worldPosition, getBlockState(), getBlockState(), Block.UPDATE_CLIENTS);
    }

    @Override
    protected void saveAdditional(CompoundTag tag, HolderLookup.Provider registries) {
        super.saveAdditional(tag, registries);
        settings.save(tag, registries);
    }

    @Override
    protected void loadAdditional(CompoundTag tag, HolderLookup.Provider registries) {
        super.loadAdditional(tag, registries);
        settings.load(tag, registries);
    }

    // Only what the client needs to draw the door
    @Override
    public CompoundTag getUpdateTag(HolderLookup.Provider registries) {
        CompoundTag tag = new CompoundTag();
        settings.save(tag, registries, List.of(duration, color));
        return tag;
    }

    @Override
    public ClientboundBlockEntityDataPacket getUpdatePacket() {
        return ClientboundBlockEntityDataPacket.create(this);
    }

    // Use the values like this in the rest of your code
    public boolean isManual() {
        return manual.get();
    }

    public int getColor() {
        return color.get();
    }
}
```

The settings must be the same, with the same keys, on client and server: don't add them only on one side.

Click the block with a wrench and the screen opens. There is nothing to register.

> **What is synced?** The screen receives its values from the server when it opens, so it works without `getUpdateTag`. Send in `getUpdateTag` only what the client needs outside the screen, like the color for the renderer. Private values (an owner, a key) should stay out of it: every player near the block receives it.

# 3. Translate it
Add the names to your language file. The namespace is the one of the category:
```json
{
  "blocknet.category.my_mod.behaviour": "Behaviour",
  "blocknet.category.my_mod.security": "Security",
  "blocknet.category.my_mod.visual": "Visual",
  "blocknet.setting.my_mod.manual": "Manual",
  "blocknet.setting.my_mod.manual.description": "Players can open it by hand",
  "blocknet.setting.my_mod.redstone": "Redstone",
  "blocknet.setting.my_mod.animation_duration": "Animation Duration",
  "blocknet.setting.my_mod.color": "Color"
}
```
The key ending in `.description` is optional: it is the tooltip of the setting.

![The tooltip of a setting](images/garage-door-behaviour.png)

# 4. Give the tabs an icon
On the client:
```java
@Mod(value = "my_mod", dist = Dist.CLIENT)
public class MyModClient {
    public MyModClient(IEventBus bus) {
        bus.addListener(MyModClient::registerVisuals);
    }

    private static void registerVisuals(RegisterBlockNetVisualsEvent event) {
        event.registerIcon(MyCategories.BEHAVIOUR, BlockNetIcons.WRENCH);
        event.registerIcon(MyCategories.SECURITY, BlockNetIcons.LOCK);
        event.registerIcon(MyCategories.VISUAL, BlockNetIcons.EYE);
    }
}
```

# Blocks made of more parts
If a multiblock has only one block entity, let the other parts lead to it by implementing `BlockNetBlock` in the block. For example, the structure around a big wheel:
```java
public class BullwheelStructuralBlock extends DirectionalBlock implements BlockNetBlock {
    @Override
    public BlockPos getSettingsPos(LevelReader level, BlockPos pos, BlockState state) {
        return getMaster(level, pos, state);
    }
}
```
A big structure usually needs more reach too. Override `canReach` in the block entity:
```java
@Override
public boolean canReach(Player player, BlockPos pos) {
    return player.canInteractWithBlock(pos, EXTRA_REACH + 1.5);
}
```

# Small options
| Method of `BlockNetConfigurable` | Use |
|---|---|
| `hasSidebar()` | Return `false` to show all the settings in one list without tabs. Good for blocks with few settings |
| `getTitle()` | The title of the screen, when the name of the block is not enough |
| `getTheme()` | The [theme](Themes) |
| `allowsConfigMenu(ItemStack)` | The items that open the screen. By default, everything in the tag `c:tools/wrench` |
| `canConfigure`, `canOpenScreen` | See [Permissions](Permissions) |

# Sneaking
Clicks while sneaking never open the screen, so dismantling a block with sneak + wrench keeps working.
