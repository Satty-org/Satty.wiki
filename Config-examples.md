# Config

# CSS (overrides.css)

Satty ships with [minimal builtin CSS](https://github.com/Satty-org/Satty/tree/main/assets/default.css) which can be overridden by `$XDG_CONFIG_HOME/satty/overrides.css`. Adwaita defaults for headerbar (`@headerbar_fg_color` and `@headerbar_bg_color`) which Satty uses may lack transparency.

💡 **Tip:** Use the GTK Inspector (**Object > CSS Nodes**) to find customizable elements and test styles live in the **CSS tab**. 

If the inspector is not blocked by your system, open it by <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>I</kbd>. Otherwise, launch Satty like this:

```shell
GTK_DEBUG=interactive satty
```

## Transparent window <sup>0.21.0</sup>

Everything transparent except the screenshot:

```css
window, .inner_box, .outer_box, .toolbar {
    background-color: transparent;
}
```

Toolbar without transparency:

```css
window, .inner_box, .outer_box {
    background-color: transparent;
}
.toolbar {
    color: @headerbar_fg_color;
    background-color: #ddddddaa;
}
```

Define a minimum window size:
```css
.root {
    min-width: 800px;
    min-height: 600px;
}
```
