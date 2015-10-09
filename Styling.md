### Styling a single message view

One can style a given view by using its `glyptodon.style` property. The styles are set before the view is shown.

```Swift
view.glyptodon.style.view.backgroundColor = UIColor.whiteColor()
```

### Default styles for all message views

One can change default styles for all message views in the app:

```Swift
GlyptodonButtonDefaultStyles.color = GlyptodonColor.fromHexString("#7CB06F")
GlyptodonViewDefaultStyles.backgroundColor = UIColor.whiteColor()
GlyptodonTitleDefaultStyles.color = UIColor.blackColor()
```

**Note**: The corresponding property of the view style must be `nil` in order for default styles to be applied.


## View styles

View styles describe the appearance and behaviour of the whole message view. One can use `style.view` property for styling the message view. For example:

```
view.glyptodon.style.view.backgroundColor = UIColor.whiteColor()
```

List of available bar styles:

* **animationDurationSeconds**: Duration of the fade animation that is used to show or hide the message view. Setting it to 0 will result in no animation. Default: `0.3`.
* **backgroundColor**: Background color of the message view. Default: `#EEEEEE`.


## Title styles

Use `style.title` property for styling the title label. For example:

```
view.glyptodon.style.title.color = GlyptodonColor.fromHexString("#455840")
```

List of available bar styles:

* **color**: Color of the title text. Default: `#666666`.