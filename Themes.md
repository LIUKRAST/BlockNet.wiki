A theme is the look of the screen: its sprites, its colors and its sizes. It is loaded from resources, so a resource pack can change it, and `F3 + T` reloads it.

| `blocknet:default` | A custom theme |
|---|---|
| ![Default theme](images/garage-door-visual-red.png) | ![A custom theme](images/bullwheel.png) |

*Default theme may vary.*

# Choosing a theme
```java
@Override
public ResourceLocation getTheme() {
    return ResourceLocation.fromNamespaceAndPath("my_mod", "brass");
}
```
It is read on the client while the screen is open, so it can change with the state of the block. An unknown theme falls back to the default one, with a warning in the log.

# Files
The theme `my_mod:brass` is made of:
```
assets/my_mod/
├── blocknet_themes/brass.json
└── textures/gui/sprites/blocknet_themes/brass/
    ├── panel.png
    ├── panel.png.mcmeta
    ├── button.png
    └── ...
```
Everything is optional: what a theme doesn't have comes from its `parent`, which is `blocknet:default` if not given. The smallest theme is `{}`, and you can add one sprite at a time.

# Example
This is the whole file of the custom theme in the picture above:
```json
{
  "colors": {
    "title": "#444444",
    "backdrop": "#40000000"
  },
  "layout": {
    "width": 192,
    "max_height": 240,
    "header": 16,
    "padding": { "left": 6, "top": 4, "right": 6, "bottom": 4 },
    "title": { "y": 4, "align": "center", "shadow": false },
    "footer": { "height": 30, "margin": 7, "margin_right": 6, "inner_margin": 5, "spacing": 2, "button_y": 6, "overhang": 9, "button_size": 18, "icon_margin": 1 },
    "block": { "size": 64, "x": 3, "y": -15 },
    "icons": { "button_size": 18, "icon_margin": 1 }
  }
}
```
What it does, compared to the default:
- `width` makes a narrow panel, because the blocks have few settings and `hasSidebar()` returns `false`;
- `title` is centered, without shadow;
- `footer` has the space for the confirm button, and `overhang` lets its sprite stick out like an arrow;
- `block` draws the block at the end of that arrow, like the menus of Create.

It has its own sprites only for the panel and the buttons. The switch, the slider and the scroll bar come from the default theme.

# Colors
`#RRGGBB` or `#AARRGGBB`.

| Name | Use |
|---|---|
| `title` | title of the panel |
| `text` | normal text |
| `text_selected` | selected tabs and buttons |
| `text_secondary` | less important text |
| `text_disabled` | text that can't be changed |
| `hold` | progress of the hold buttons, without the sprite `hold_progress` |
| `backdrop` | drawn over the world, behind the panel |

# Layout
All the sizes are in GUI pixels.

| Object | Fields |
|---|---|
| (main) | `width`, `min_height`, `max_height`, `header` (height of the title area), `padding` (one number, or `left`, `top`, `right`, `bottom`) |
| `title` | `x`, `y`, `align` (`left`, `center`, `right`), `shadow`, `plate` (space around the text in the sprite `panel_title`) |
| `footer` | `height` (0 hides it when there are no buttons), `margin`, `margin_right`, `inner_margin`, `spacing`, `button_y` (-1 centers), `overhang`, `button_size`, `icon_margin` |
| `tabs` | `width_percent`, `min_width`, `max_width`, `gap`, `spacing`, `height`, `height_with_mod`, `icon_x`, `text_x`, `text_right`, `title_y`, `mod_y` |
| `sections` | the titles of the overview: `height`, `margin_top`, `icon_x`, `text_x` |
| `block` | the block drawn outside the panel: `size` (0 hides it, 16 is the size of an item), `x`, `y` |
| `icons` | the rows of icons: `button_size`, `icon_margin` |

The panel is as high as its settings need, between `min_height` and `max_height`. When they don't fit, the list scrolls. The javadoc of `BlockNetLayout` explains each field.

# Sprites
Sprites are normal GUI sprites: use a `.mcmeta` file with `nine_slice` scaling for those that stretch.

| Sprite | Variants |
|---|---|
| `panel` | |
| `row` | |
| `tab`, `tab_selected` | `_hover`, `_disabled` |
| `button`, `button_selected` | `_hover`, `_disabled` |
| `switch_on`, `switch_off` | `_hover`, `_disabled` |
| `slider_knob` | `_hover`, `_disabled` |
| `slider_track` | |
| `field` | `_hover`, `_disabled` |
| `swatch`, `swatch_selected`, `swatch_custom`, `swatch_custom_selected` | `_hover`, `_disabled` |
| `arrow_up`, `arrow_down`, `arrow_left`, `arrow_right` | |
| `scroll_track`, `scroll_thumb` | |
| `hold_progress` | |

These are drawn only if the theme or one of its parents has them: `panel_header`, `panel_body`, `panel_footer`, `panel_footer_left`, `panel_footer_right`, `panel_title` and `section`.

## Sprites for one type of setting
Inside a row, a sprite is searched first in the folder of the setting type. The theme of the example has `enum/button.png`, used only by the enum settings. The folders of the included types are `boolean`, `number`, `enum` and `color`; those of other mods are `<namespace>/<path>`, like `my_mod/key/button.png`. The buttons of the footer use the folder `footer`.

## Moving the content
If a button looks raised or pressed, its text and icon should follow it. `content` moves what is drawn on a sprite:
```json
"sprites": {
  "button": { "content": { "y": 1 } },
  "button_selected": { "content": { "y": -1 } }
}
```
