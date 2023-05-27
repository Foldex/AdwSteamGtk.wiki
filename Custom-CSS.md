This allows you to extend the theme with your own Custom CSS.

## Important Notes

### :warning: Potential Breakage :warning:

- It's entirely possible to break the UI by using this feature. Use with care.
- Keep in mind that the upstream variables have no guarantees, they may change in the future. 
- Make sure to disable Custom CSS when troubleshooting issues.

### Non-Beta Client

- There are many elements written in VGUI that you will not be able to theme with this.
- As a result this feature is more useful for the Beta, as its client is entirely Web Based.

### Beta Client

- The Beta Client can no longer inject CSS into pages like the Steam Store. The Libary/Chat/Overlay are fair game however.

## Overriding Theme Colors

A number of color theme presets are provided already, but you may still wish to override specific colors.

Here is an example of overriding accent colors:

- Keep in mind the format is `#RRGGBBAA`, you will likely want to leave the alpha channel `AA` alone if it exists.

```css
:root
{
	--accent: #FF0000;
	--accent_bg: #FF0000;
	--accent_disabled: #FF000080;
	--accent_hover_bg: #FF000012;
	--accent_active_bg: #FF000029;
	--focusring: #FF000080;
}
```

## Full List of CSS Variables

- [Non-Beta](https://github.com/tkashkin/Adwaita-for-Steam/blob/master/extras/web/base/_root.css)
- [Beta](https://github.com/Foldex/Adwaita-for-Steam/blob/beta/web/base/_root.css)

## More Advanced Editing

To do anything more advanced than editing the predefined variables, you are going to need to find out CSS Classes that Steam Uses for its UI.
 
See [Inspecting Steam Classes](https://github.com/Foldex/Adwaita-for-Steam/tree/beta/web#inspecting-steam)