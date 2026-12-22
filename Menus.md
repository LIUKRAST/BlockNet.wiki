A `BlockNetMenu` changes the whole screen of a block: it adds buttons at the bottom, widgets anywhere, and custom drawing. You don't need one for a normal settings screen.

Register it for the block entity type, in the same place as [rows and icons](Rows-and-icons):
```java
event.registerMenu(MyBlockEntityTypes.CABLE_GRIP.get(), (grip, settings) -> new ConfirmMenu());
```
The factory runs each time a screen opens. It can return `null` for no menu.

# Footer buttons
This menu has a button to close it, like those of Create:

![A cable grip with a confirm button in the footer](images/cable-grip.png)

```java
public class ConfirmMenu implements BlockNetMenu {
    private static final BlockNetIcon CONFIRM = BlockNetIcon.sprite(ResourceLocation.fromNamespaceAndPath("my_mod", "confirm"));

    private MenuContext context;

    @Override
    public void addFooterButtons(MenuFooter footer) {
        footer.add(MenuFooter.Side.RIGHT, Component.translatable("gui.my_mod.confirm"), CONFIRM, () -> context.close());
    }

    @Override
    public void init(MenuContext context) {
        this.context = context;
    }
}
```
Buttons go on the `LEFT` or on the `RIGHT` side, from the border towards the middle. The panel gets a footer when there is at least one, even if the theme doesn't have it.

This button only closes the screen: changes are saved as soon as the player makes them.

# The other methods
| Method | Use |
|---|---|
| `init(context)` | Add widgets with `context.addWidget`. Called again when the window is resized or the theme changes |
| `showTitle()` | Return `false` to hide the title, for example to put a text field there |
| `renderBackground(...)` | Draw over the panel, below the widgets |
| `renderForeground(...)` | Draw over everything |
| `tick(context)` | Called each client tick |
| `onClose(context)` | Called when the screen closes, for any reason |

`MenuContext` gives the block entity, the settings shown, the title, the theme and the areas of the panel: `panel()`, `header()`, `body()`, `content()` (the body without its padding) and `footer()`. Use them for positions, because each theme has its own sizes.

# Actions that aren't settings
A menu exists only on the client. If a button must do something on the server, like starting a machine, send your own packet and check the player there.
